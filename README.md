# Immich — documentação e operação

Repositório de documentação técnica, inventário, diagnóstico e procedimentos de manutenção da instalação Immich.

**Documento principal:** [HANDOFF-IMMICH.md](./HANDOFF-IMMICH.md)

## Estado inicial

Em 2026-11-28, o container `immich_server` foi observado reiniciando com código 1 e 16 reinicializações. PostgreSQL, Redis e Machine Learning apareciam como healthy. A causa ainda está em investigação.

## Estrutura

- `HANDOFF-IMMICH.md`: contexto canônico e regras operacionais.
- `docs/`: inventário, diagnóstico, backup, restauração e procedimentos.
- `scripts/`: ferramentas de auditoria sem segredos (quando adicionadas).

## Segurança

Este repositório não deve conter biblioteca de mídia, dumps, backups, arquivos `.env`, tokens, senhas, cookies ou logs privados. Sanitizar todas as saídas antes de versionar.

## Ambiente documentado

- Configuração: `/mnt/d/Immich_Config`
- Biblioteca: `/mnt/e/Immich_Library`
- Compose service principal: `immich-server`
- PostgreSQL: `pgvector/pgvector:pg14` (imagem observada; validar versão real)
