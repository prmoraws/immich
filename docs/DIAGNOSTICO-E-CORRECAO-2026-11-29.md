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

## 3. Machine Learning: correção CUDA aplicada e saudável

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

Apenas o container `immich_machine_learning` foi recriado. Na verificação posterior, cerca de 21 minutos após a inicialização:
- `immich_machine_learning`: imagem `ghcr.io/immich-app/immich-machine-learning:release-cuda`, `Up 21 minutes (healthy)`;
- `immich_server`: `healthy`;
- `immich_postgres`: `healthy`;
- `immich_redis`: `healthy`.

Os logs do ML confirmaram inicialização normal do Immich ML v3.4.2, Gunicorn, worker Uvicorn e conclusão do startup da aplicação, sem erro visível nessa coleta.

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

**Conclusão:** a variante CUDA está aplicada, o container ML está saudável e ONNX Runtime disponibiliza TensorRT e CUDA.

### Uso real da GPU

A consulta `nvidia-smi` no WSL identificou a GeForce RTX 4050, mas mostrou 0% de utilização no instante da coleta e apenas processos gráficos Xwayland. Isso não é evidência de falha: não havia confirmação de um job de inferência em andamento naquele momento.

Para confirmar uso efetivo, iniciar um job novo de ML no Immich (por exemplo, uma tarefa de reconhecimento facial ou Smart Search ainda pendente) e, enquanto processa, executar:
```bash
nvidia-smi
docker logs --since 5m immich_machine_learning 2>&1
```

Não reprocessar tarefas já concluídas apenas por causa da troca de provider. Não alterar drivers, runtime ou WSL sem evidência de erro.

## 4. Atualização geral do Immich

O servidor havia informado disponibilidade da versão v3.4.2 (release em 2026-11-18). **Nenhuma atualização geral da stack foi executada.** A imagem do servidor continua declarada como `ghcr.io/immich-app/immich-server:release`. O container ML inicializou com v3.4.2.

Não atualizar servidor, banco, Redis ou stack inteira até validar backup restaurável do banco, cópia independente dos originais e plano de restauração.

## 5. Proteção dos dados

A biblioteca contém aproximadamente 362 GB, incluindo cerca de 326 GB em `upload`. Na coleta anterior, E: tinha aproximadamente 279 GB livres; não há espaço para uma cópia integral adicional nessa mesma unidade.

Não remover nem reorganizar arquivos da biblioteca. Não executar comandos globais de prune do Docker. A pasta `backups` por si só não comprova que um backup é restaurável.

## 6. Resumo

| Item | Resultado |
|---|---|
| Marcadores `.immich` | Presentes; erros ausentes nos logs posteriores |
| Servidor Immich | Saudável |
| PostgreSQL e Redis | Saudáveis |
| Machine Learning | `release-cuda`, saudável |
| ONNX Runtime | TensorRT, CUDA e CPU disponíveis |
| RTX 4050 | Reconhecida pelo WSL; uso em job ainda não observado |
| Causa dos 17 reinícios | Ainda não comprovada |
| Atualização geral da stack | Não executada |
| Backup restaurável | Ainda não comprovado |
| Biblioteca original | Não alterada |
