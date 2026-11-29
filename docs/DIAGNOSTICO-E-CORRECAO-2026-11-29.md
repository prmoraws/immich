# Diagnóstico e plano de correção — 2026-11-29

**Ambiente:** Immich em Docker Compose / WSL2  
**Diretório Compose:** `/mnt/d/Immich_Config`  
**Biblioteca:** `/mnt/e/Immich_Library`  
**Estado deste registro:** análise concluída; correção local de GPU ainda não aplicada.

## 1. Marcadores de integridade: erro antigo resolvido

Em 2026-11-28, o servidor registrou repetidamente:

```text
Failed to read (/usr/src/app/upload/encoded-video/.immich)
ENOENT: no such file or directory
```

A coleta posterior confirmou que os seis marcadores existem tanto no host quanto no container:

- upload
- library
- thumbs
- encoded-video
- profile
- backups

Todos têm 13 bytes e timestamps entre **19:12:53 -03 de 2026-11-28**. Os timestamps do host e do container coincidem, confirmando que são os mesmos arquivos via bind mount.

A coleta de logs atual não encontrou erros de marcador nos últimos 30 minutos. O servidor continuou executando tarefas agendadas, incluindo scan de bibliotecas e criação de memórias.

**Conclusão:** não criar, apagar, editar ou mover marcadores manualmente. O erro observado não está presente na execução atual. A causa do desaparecimento temporário do marcador não foi comprovada.

## 2. Reinícios e workers

O log atual registrou duas desconexões temporárias do microservices worker, com reconexão após aproximadamente 29 segundos:

- 23:35:21 -03: worker desconectado;
- 23:35:50 -03: worker conectado;
- 23:56:41 -03: worker desconectado;
- 23:57:10 -03: worker conectado.

Isso demonstra indisponibilidade temporária do worker, mas não prova a causa dos 17 reinícios anteriores do container principal. A coleta de eventos Docker não retornou eventos; a retenção limitada impede concluir que não ocorreram eventos.

O servidor está atualmente executando tarefas programadas. Não há evidência nesta coleta de OOM (a inspeção anterior indicou `OOMKilled=false`).

## 3. Machine Learning: CPU em vez de CUDA

Estado observado:

- Host WSL2 reconhece NVIDIA GeForce RTX 4050 via `nvidia-smi`.
- Container ML atual usa `ghcr.io/immich-app/immich-machine-learning:release`.
- ONNX Runtime no container informa somente `AzureExecutionProvider` e `CPUExecutionProvider`.
- Logs de CLIP, reconhecimento facial e OCR indicam `CPUExecutionProvider`.
- Compose já declara reserva de dispositivo NVIDIA.
- `/dev/nvidia*` não foi encontrado no container; isoladamente, isso não deve ser usado para concluir que o caminho NVIDIA do WSL está incorreto.

A documentação oficial do Immich indica usar a variante CUDA da imagem ML para aceleração NVIDIA:

```yaml
image: ghcr.io/immich-app/immich-machine-learning:${IMMICH_VERSION:-release}-cuda
```

Manter a configuração de reserva NVIDIA já existente. Não trocar a imagem do servidor, PostgreSQL ou Redis.

### Correção isolada proposta

**Ainda não aplicada neste ambiente.** O arquivo Compose real não está versionado neste repositório e não foi disponibilizado nesta sessão; portanto, não é seguro presumir o nome exato do arquivo ou reescrever sua configuração.

No WSL, em `/mnt/d/Immich_Config`, faça primeiro uma cópia do arquivo Compose real e confira o diff. Altere somente a linha `image:` do serviço de Machine Learning para a variante `-cuda` acima. Preserve todos os demais parâmetros.

Antes de recriar o serviço, valide o nome do serviço e a configuração:

```bash
cd /mnt/d/Immich_Config
docker compose config --services
docker compose config --images
```

A saída de `config --images` não deve conter segredos. Confirme que somente a imagem do serviço de Machine Learning mudou para a variante CUDA.

Depois, somente quando estiver confortável com a alteração e com o serviço Compose identificado, aplique exclusivamente o serviço ML:

```bash
docker compose pull immich_machine_learning
docker compose up -d --no-deps immich_machine_learning
```

O nome acima é o nome de serviço relatado no inventário, mas deve ser confirmado por `docker compose config --services`. Se o nome diferir, use o nome exibido. Não execute `docker compose down`, `docker compose up -d` sem nome de serviço, nem atualização geral.

### Validação pós-correção

```bash
docker compose ps
docker logs --since 10m immich_machine_learning 2>&1 | grep -Ei 'CUDAExecutionProvider|CPUExecutionProvider|error|warning'
docker exec immich_machine_learning python -c "import onnxruntime as ort; print(ort.get_available_providers())"
```

O resultado esperado é incluir `CUDAExecutionProvider`. Confirmar também que os logs de novos jobs de ML usam CUDA. Jobs já concluídos não precisam ser reprocessados apenas por causa da troca de provider.

Se CUDA não aparecer, não fazer alterações adicionais no driver, runtime ou WSL às cegas. Recolher logs e configuração efetiva para diagnóstico.

## 4. Atualização geral do Immich

O servidor informou que há versão v3.4.2 disponível (release em 2026-11-18). Isso é apenas uma notificação de versão; **não foi executada atualização**.

Não atualizar servidor, banco, Redis ou stack inteira até que:
- backup do banco tenha sido inspecionado e validado;
- exista cópia independente dos originais;
- plano de restauração esteja documentado;
- versão/digest atual e notas de migração tenham sido conferidos.

## 5. Proteção de dados e Git

A biblioteca contém aproximadamente 362 GB, incluindo cerca de 326 GB em `upload`. O disco E: tinha aproximadamente 279 GB livres na coleta anterior; portanto, não há espaço para uma cópia integral adicional da biblioteca nessa mesma unidade.

A existência de uma pasta `backups` não comprova backup restaurável. Não remover nem reorganizar arquivos da biblioteca. Não executar comandos de prune do Docker.

Foi adicionado um `.gitignore` para excluir arquivos de segredos, dados de mídia, dumps, backups e cache de modelos. Conferir sempre:

```bash
git status --short
git diff --check
git diff --stat
```

## 6. Resumo

| Item | Resultado |
|---|---|
| Marcadores `.immich` | Presentes no host e container; erros ausentes nos logs atuais |
| Servidor | Executando tarefas agendadas normalmente na última coleta |
| Worker | Duas desconexões breves, seguidas de reconexão |
| Causa dos 17 reinícios | Ainda não comprovada |
| GPU no ML | Ainda usando CPU; variante CUDA recomendada |
| Correção CUDA | Documentada, não aplicada |
| Atualização para v3.4.2 | Não executada |
| Backup restaurável | Ainda não comprovado |
| Biblioteca original | Não alterada |
