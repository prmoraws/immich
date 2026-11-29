# HANDOFF TÉCNICO — IMMICH

**Documento canônico do projeto.**  
**Status:** inventário inicial; diagnóstico e coleta local pendentes.  
**Última atualização:** 2026-11-28  
**Repositório:** `prmoraws/immich`  
**Branch principal:** `main`

> Este documento é a referência operacional para qualquer pessoa ou agente que venha a manter este ambiente. Informações não verificadas estão explicitamente marcadas como pendentes; não devem ser tratadas como fatos.

## 0. Regras obrigatórias para qualquer alteração

1. Ler este handoff e os documentos de `docs/` antes de agir.
2. No host, executar `git status --short` e revisar os commits antes de modificar arquivos.
3. Não atualizar Immich, imagens Docker, PostgreSQL, Redis ou modelos antes de concluir inventário e backup verificável.
4. Não executar `docker compose down -v`, `docker volume prune`, `docker system prune --volumes`, `rm -rf` ou comandos destrutivos sem autorização explícita e plano de recuperação.
5. Nunca apagar, mover ou reorganizar a biblioteca de fotos/vídeos como tentativa de corrigir o servidor.
6. Nunca recriar o banco PostgreSQL nem trocar seu volume sem backup testado e autorização.
7. Nunca publicar `.env`, senhas, tokens, chaves, cookies, URLs privadas, dumps de banco, metadados pessoais ou logs com dados sensíveis no Git.
8. Antes de alterar Compose, registrar cópia dos arquivos e o diff.
9. Fazer uma alteração por vez; validar logs e saúde dos serviços após cada mudança.
10. Distinguir sempre fatos observados, hipóteses e ações executadas.
11. Atualizar este handoff e os documentos correspondentes após mudanças relevantes.
12. Não afirmar que há backup válido apenas porque existe uma pasta chamada `backups`: verificar conteúdo, data, integridade e possibilidade de restauração.

## 1. Objetivo e escopo

Documentar e manter a instalação Immich executada em Docker Compose no ambiente WSL/Linux do usuário, com armazenamento da biblioteca em unidade Windows montada.

O repositório GitHub é destinado a:
- documentação técnica e operacional;
- inventário de arquitetura e armazenamento;
- procedimentos de diagnóstico, backup, restauração e atualização;
- scripts seguros de auditoria e validação;
- histórico de decisões e incidentes.

**Este repositório não deve armazenar fotos, vídeos, banco de dados, miniaturas, arquivos de upload, backups binários ou segredos.**

## 2. Identificação do ambiente — dados confirmados

| Item | Valor observado | Situação |
|---|---|---|
| Diretório de trabalho | `/mnt/d/Immich_Config` | Confirmado pelo terminal |
| Biblioteca externa | `/mnt/e/Immich_Library` | Confirmado pelo bind mount |
| Container principal | `immich_server` | Confirmado |
| Serviço Compose | `immich-server` | Confirmado |
| Banco | `immich_postgres` | Confirmado |
| Imagem do banco | `pgvector/pgvector:pg14` | Confirmado |
| Redis | `immich_redis` | Confirmado |
| Imagem Redis | `redis:6.2-alpine` | Confirmado |
| Machine Learning | `immich_machine_learning` | Confirmado |
| Imagem ML | `ghcr.io/immich-app/immich-machine-learning:release` | Confirmado |
| Imagem do servidor | `ghcr.io/immich-app/immich-server:release` | Confirmado |
| Tempo de criação informado | aproximadamente 2 meses | Observado em 2026-11-28 |
| Plataforma | WSL/Linux com unidades Windows montadas em `/mnt/d` e `/mnt/e` | Indício forte; confirmar versão e configuração |

### 2.1 Containers — último estado informado

| Container | Estado informado |
|---|---|
| `immich_machine_learning` | Up, healthy |
| `immich_postgres` | Up, healthy |
| `immich_redis` | Up, healthy |
| `immich_server` | Restarting (1), reinício repetido |

O servidor principal apresentava:
- `Status=restarting`;
- `RestartCount=16`;
- `State.Error` vazio;
- último estado de Compose: `Restarting (1) 47 seconds ago`.

**Diagnóstico ainda aberto:** o processo principal do Immich falha com código de saída 1. A causa não foi determinada. É necessário coletar logs completos e configuração efetiva, sem expor segredos.

A saúde dos outros três containers não prova que banco, Redis, rede, permissões ou compatibilidade estejam corretos para o servidor.

## 3. Mapeamento de armazenamento observado

O container `immich_server` apresentou estes mounts:

| Origem | Destino no container | Tipo |
|---|---|---|
| Volume Docker com nome/hash `168a18469fcc9659b067a76eef4e60cd7cd1067004c55628aa893ddb09e92095` | `/data` | Volume nomeado |
| `/etc/localtime` | `/etc/localtime` | Bind read-only |
| `/mnt/e/Immich_Library` | `/usr/src/app/upload` | Bind read-write |

O hash do volume foi observado no container do servidor. Ainda é necessário identificar todos os volumes e descobrir qual volume contém o banco PostgreSQL. Não assumir que o volume `/data` é o banco.

Estrutura observada em `/mnt/e/Immich_Library`:
- `backups/`
- `encoded-video/`
- `library/`
- `profile/`
- `thumbs/`
- `upload/`

A listagem inicial mostrou diretórios, mas não confirmou quantidade, tamanho, permissões efetivas, integridade ou conteúdo dos backups.

## 4. Arquitetura lógica esperada — validar contra Compose real

Arquitetura funcional típica:
- `immich-server`: API, interface e processamento de tarefas;
- `database`: PostgreSQL com pgvector;
- `redis`: fila/cache;
- `immich-machine-learning`: inferência para recursos inteligentes;
- armazenamento persistente: biblioteca e dados de aplicação.

O diagrama final deverá ser atualizado após inspeção de `compose.yaml`, variáveis (com valores secretos removidos), redes, volumes e portas.

Não assumir que a configuração deste ambiente é idêntica à documentação padrão do Immich.

## 5. Prioridade operacional: servidor reiniciando

**Não fazer atualização nem recriação de containers como primeira resposta.**

Ordem segura de diagnóstico:
1. capturar `docker compose ps -a`;
2. capturar logs recentes do `immich-server` e logs dos serviços relacionados;
3. obter `docker inspect` do estado, mounts, redes e configuração sem revelar variáveis secretas;
4. validar resolução DNS e conectividade entre containers;
5. verificar versão/tag/digest das imagens;
6. verificar espaço livre e inodes nas unidades D:, E: e filesystem WSL;
7. verificar permissões e acesso de leitura/escrita aos diretórios montados;
8. validar compatibilidade das variáveis de ambiente com a versão instalada;
9. formular hipótese com evidências antes de qualquer correção.

A coleta deve ser preferencialmente somente leitura. Não reiniciar serviços durante a coleta, a menos que o usuário autorize.

## 6. Backup e recuperação

Ainda não há procedimento de backup/restore validado neste inventário.

O plano deverá cobrir, separadamente:
- banco PostgreSQL (dump lógico consistente e/ou backup físico compatível);
- diretório de dados da aplicação montado em `/data`;
- biblioteca em `/mnt/e/Immich_Library`;
- arquivos de configuração Compose e variáveis (segredos armazenados fora do Git);
- documentação das versões de imagens e parâmetros.

Regras:
- banco e arquivos devem representar um ponto de recuperação consistente;
- registrar data, tamanho, método e resultado de validação;
- manter cópia em outro dispositivo/local físico, não apenas na mesma unidade E:;
- executar teste de restauração em ambiente isolado antes de considerar o plano confiável;
- nunca sobrescrever a biblioteca original durante teste.

## 7. Atualizações

Antes de atualizar:
1. identificar a versão exata do Immich e a versão de PostgreSQL suportada por essa versão;
2. ler notas oficiais de release e avisos de breaking changes;
3. conferir requisitos de migração do banco;
4. criar e validar backup completo;
5. registrar imagens atuais (tag e digest);
6. definir plano de rollback compatível com migrações de banco;
7. atualizar seguindo o procedimento oficial da versão;
8. validar login, biblioteca, upload, jobs, thumbnails, vídeos e ML.

Não usar `:release` como prova suficiente da versão efetivamente em execução. Registrar digest e versão interna.

## 8. Segurança e privacidade

- Repositório público: somente documentação sanitizada, scripts genéricos e exemplos fictícios.
- `.env`, arquivos de credenciais, tokens, chaves e cookies: nunca versionar.
- Não incluir nomes, rostos, caminhos pessoais, dados EXIF ou listagens de fotos nos relatórios públicos.
- Sanitizar logs e saídas de inspeção antes de enviar ao GitHub.
- Manter backups criptografados quando armazenados fora do dispositivo.
- Verificar `.gitignore` antes de adicionar qualquer arquivo.

## 9. Inventário pendente

- [ ] Versão do Windows e WSL.
- [ ] Versões de Docker Engine e Docker Compose.
- [ ] Arquivos do projeto e árvore de diretórios.
- [ ] `compose.yaml` / `docker-compose.yml` sanitizado.
- [ ] `.env`: somente nomes das variáveis, nunca valores secretos.
- [ ] Versão efetiva do Immich Server e digest das imagens.
- [ ] Versão do PostgreSQL e extensão pgvector.
- [ ] Volumes Docker e identificação do volume do banco.
- [ ] Redes, portas publicadas e dependências.
- [ ] Logs do servidor e eventos de reinicialização.
- [ ] Espaço livre, inodes e saúde das unidades.
- [ ] Tamanho e permissões da biblioteca.
- [ ] Conteúdo, datas e integridade dos backups.
- [ ] Estratégia de backup automatizado.
- [ ] Estratégia e teste de restauração.
- [ ] Acesso à interface e testes funcionais.
- [ ] Estado de filas/jobs, thumbnails, vídeos e Machine Learning.
- [ ] Política de atualização e rollback.

## 10. Rotina Git

Antes de trabalhar:
```bash
git status --short
git log -5 --oneline --decorate
git diff
```

Antes de commit:
```bash
git diff --check
git status --short
git diff --cached --stat
```

Não adicionar diretórios de dados do Immich ao Git.

## 11. Critério de conclusão do inventário

O inventário será considerado concluído quando:
- todos os serviços, imagens, versões, redes, portas e volumes estiverem identificados;
- o caminho do banco e de todos os dados persistentes estiver confirmado;
- o motivo do restart loop estiver comprovado ou documentado como inconclusivo;
- backup e restauração estiverem documentados e testados;
- segredos estiverem excluídos;
- os procedimentos de manutenção forem reproduzíveis.

## 12. Prompt de continuidade para outro agente

> Antes de qualquer ação, leia integralmente `HANDOFF-IMMICH.md` e os documentos em `docs/`. Este ambiente contém uma biblioteca pessoal de fotos e vídeos; preserve todos os dados. O container `immich_server` foi observado em restart loop (exit code 1, RestartCount 16), enquanto PostgreSQL, Redis e Machine Learning estavam healthy. A instalação está em `/mnt/d/Immich_Config`, e `/mnt/e/Immich_Library` está montado em `/usr/src/app/upload`; o container também tem um volume Docker em `/data`. A causa da falha ainda não foi identificada. Comece por inspeção somente leitura e coleta de logs/configuração sanitizada. Não atualize, remova volumes, recrie banco, apague arquivos ou reinicie serviços sem autorização explícita e backup validado. Atualize a documentação após cada mudança relevante.
