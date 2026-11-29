# Diagnóstico e correção — 2026-11-29

**Ambiente:** Immich em Docker Compose / WSL2  
**Diretório Compose:** `/mnt/d/Immich_Config`  
**Arquivo Compose:** `docker-compose.yml`  
**Biblioteca:** `/mnt/e/Immich_Library`

## 1. Marcadores de integridade

Em 2026-11-28, o servidor registrou repetidamente erro de leitura em `/usr/src/app/upload/encoded-video/.immich` (ENOENT).

A coleta posterior confirmou que os seis marcadores existem no host e no container: `upload`, `library`, `thumbs`, `encoded-video`, `profile` e `backups`. Todos têm 13 bytes e timestamps entre 19:12:53 -03 de 2026-11-28. Os timestamps do host e container coincidem.

Os logs posteriores não mostraram novas falhas de marcador; o servidor executou tarefas agendadas, incluindo scan de bibliotecas e criação de memórias.

**Conclusão:** não criar, apagar, editar ou mover marcadores manualmente. A causa do desaparecimento temporário não foi comprovada.

## 2. Reinícios e workers

Os logs registraram duas desconexões temporárias do microservices worker, com reconexão após aproximadamente 29 segundos. Isso não comprova a causa dos 17 reinícios anteriores do container principal. A inspeção anterior indicou `OOMKilled=false`; os eventos Docker consultados não retornaram eventos, mas a retenção é limitada.

## 3. Machine Learning: correção CUDA aplicada

### Configuração efetiva

O serviço Compose chama-se `immich-machine-learning` (hífens); o nome do container é `immich_machine_learning` (sublinhados).

Arquivo: `/mnt/d/Immich_Config/docker-compose.yml`.

Imagem anterior:
```yaml
image: ghcr.io/immich-app/immich-machine-learning:${IMMICH_VERSION:-release}
```

Imagem corrigida:
```yaml
image: ghcr.io/immich-app/immich-machine-learning:${IMMICH_VERSION:-release}-cuda
```

A reserva de dispositivo NVIDIA existente foi preservada:
```yaml
deploy:
  resources:
    reservations:
      devices:
        - driver: nvidia
          count: 1
          capabilities: [gpu]
```

### Problema de credenciais Docker resolvido

O Docker no WSL estava configurado com `credsStore: desktop.exe`, mas o auxiliar `docker-credential-desktop.exe` falhava com `exec format error`. O `config.json` tinha zero entradas em `auths`. Foi feito backup de `~/.docker/config.json` e removida somente a chave incompatível `credsStore`. Depois disso, o pull da imagem CUDA foi concluído com sucesso.

### Aplicação isolada

Foi executado:
```bash
docker compose pull immich-machine-learning
docker compose up -d --no-deps immich-machine-learning
```

Apenas o container `immich_machine_learning` foi recriado. A listagem imediatamente após a operação mostrou:
- `immich_machine_learning`: imagem `ghcr.io/immich-app/immich-machine-learning:release-cuda`, estado `Up`, health `starting` (a consulta ocorreu cerca de 1 segundo após iniciar);
- `immich_server`: permaneceu `healthy`;
- `immich_postgres`: permaneceu `healthy`;
- `immich_redis`: permaneceu `healthy`.

### Verificação ONNX

Executado dentro do container:
```python
import onnxruntime as ort
print(ort.get_available_providers())
```

Resultado:
```text
['TensorrtExecutionProvider', 'CUDAExecutionProvider', 'CPUExecutionProvider']
```

**Conclusão parcial:** a imagem CUDA foi aplicada e o ONNX Runtime disponibiliza CUDA e TensorRT. Ainda falta confirmar que um job real do Immich executa com CUDA e que a saúde do container ML passa para `healthy`. Não afirmar uso efetivo da GPU até essa verificação.

Próxima verificação read-only:
```bash
cd /mnt/d/Immich_Config
docker compose ps
docker logs --tail 100 immich_machine_learning 2>&1
nvidia-smi
```

Após iniciar um job novo de ML no Immich, consultar novamente os logs e `nvidia-smi` para confirmar atividade. Não reprocessar jobs já concluídos apenas por causa da troca de provider.

Se o container não ficar saudável ou os logs indicarem falha, não alterar drivers, runtime ou WSL às cegas. Recolher os logs completos e diagnosticar.

## 4. Atualização geral do Immich

O servidor havia informado disponibilidade da versão v3.4.2 (release em 2026-11-18). **Nenhuma atualização geral foi executada.** O servidor continua usando a imagem `ghcr.io/immich-app/immich-server:release`.

Não atualizar servidor, banco, Redis ou stack inteira até validar backup restaurável do banco, cópia independente dos originais e plano de restauração.

## 5. Proteção dos dados

A biblioteca contém aproximadamente 362 GB, incluindo cerca de 326 GB em `upload`. Na coleta anterior, E: tinha aproximadamente 279 GB livres; não há espaço para uma cópia integral adicional nessa mesma unidade.

Não remover nem reorganizar arquivos da biblioteca. Não executar comandos globais de prune do Docker. A pasta `backups` por si só não comprova que um backup é restaurável.

## 6. Resumo

| Item | Resultado |
|---|---|
| Marcadores `.immich` | Presentes; erros ausentes nos logs posteriores |
| Servidor Immich | Permaneceu saudável durante a troca do ML |
| PostgreSQL e Redis | Permaneceram saudáveis |
| Causa dos 17 reinícios | Ainda não comprovada |
| Imagem ML | `release-cuda` aplicada |
| ONNX Runtime | CUDA e TensorRT disponíveis |
| Uso efetivo da GPU em job | Ainda precisa ser confirmado |
| Atualização geral para v3.4.2 | Não executada |
| Backup restaurável | Ainda não comprovado |
| Biblioteca original | Não alterada |
