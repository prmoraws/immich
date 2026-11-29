# Diagnóstico inicial — 2026-11-28

## Evidências fornecidas

- `immich_machine_learning`: Up 9 minutes (healthy).
- `immich_postgres`: Up 9 minutes (healthy), imagem `pgvector/pgvector:pg14`.
- `immich_redis`: Up 9 minutes (healthy), imagem `redis:6.2-alpine`.
- `immich_server`: Restarting (1), imagem `ghcr.io/immich-app/immich-server:release`.
- RestartCount do servidor: 16.
- State.Error: vazio.
- Mount `/data`: volume Docker nomeado/hash.
- Mount `/usr/src/app/upload`: bind `/mnt/e/Immich_Library`.
- Diretórios existentes na biblioteca: backups, encoded-video, library, profile, thumbs e upload.

## Conclusão possível neste momento

Há uma falha no processo do container do servidor. As evidências não identificam a causa. A saúde de banco/Redis/ML é um sinal útil, mas não elimina problemas de autenticação, rede, schema, variáveis, compatibilidade, permissões, espaço em disco ou falhas de inicialização.

## Próxima coleta

Executar o roteiro de auditoria somente leitura indicado na conversa e anexar as saídas sanitizadas. Não publicar `.env`, valores de variáveis, credenciais, logs com tokens ou dados privados.

## Ações não realizadas

Nenhum container, volume, banco ou arquivo da biblioteca foi alterado por este diagnóstico.
