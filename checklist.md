# Checklist (Do 0 a Producao) - Prospecting Intelligence System (Instagram)

Este checklist cobre **tudo** necessario para implementar o software descrito em `architecture.md` e `requirements.md`, do zero ate producao, usando **Agno + AgentOS**, **MCP**, **Postgres** e **Electron (React)**.

Regra de ouro do projeto (arquitetura):
- Agentes rodam via **AgentOS** (Agno).
- Agentes **nao** acessam banco diretamente: recebem **DTOs** e retornam **DTOs**.
- Persistencia (source of truth) = **Postgres**.
- Integracoes externas via **MCP** (Instagram MCP Server).
- Sistema **model-agnostic** (Ollama / OpenAI / Anthropic).

---

## Fase 0 - Alinhamento, Escopo e Compliance

- [ ] Confirmar nome do produto/repositorio e nomes de modulos (ex: manter `backend/`, `agents/`, `mcp/`, `electron-dashboard/` conforme `architecture.md`).
- [ ] Confirmar o **template oficial da EchoLab** para mensagem (texto exato, placeholders permitidos, variacoes permitidas, limites de tamanho, proibicoes).
- [ ] Definir criterios de qualificacao:
- [ ] Definir como calcular `bio_score`, `visual_score`, `consistency_score`, `authority_score`, `positioning_score`, `engagement_score` e escala (0-10? 0-100?).
- [ ] Definir thresholds para classificacao `HIGH`, `MEDIUM`, `LOW` e regra "prosseguir apenas com HIGH e MEDIUM".
- [ ] Definir estado/fluxo de vida:
- [ ] `ProspectSession.status` (ex: `DRAFT`, `RUNNING`, `PAUSED`, `COMPLETED`, `FAILED`, `CANCELLED`).
- [ ] `Prospect.status` (ex: `DISCOVERED`, `ANALYZED`, `QUALIFIED`, `REJECTED`, `QUEUED_FOR_REVIEW`, `APPROVED`, `SENT`, `REPLIED`, `CONVERTED`).
- [ ] `MessageLog.status` (ex: `QUEUED`, `SENT`, `FAILED`, `RATE_LIMITED`, `BLOCKED`).
- [ ] Definir escopo de dados armazenados (PII, retention, campos de auditoria) e politica de exclusao/anonimizacao.
- [ ] Revisar riscos e conformidade de automacao Instagram:
- [ ] Definir abordagem (API oficial vs scraping), limites e operacao segura.
- [ ] Definir restricoes de uso (anti-spam), responsabilidade, e necessidade de revisao humana.
- [ ] Definir infraestrutura alvo de producao (minimo viavel):
- [ ] Onde rodara (VPS com Docker Compose / AWS ECS / etc).
- [ ] Dominio, TLS, secrets, backups, logs, monitoramento.
- [ ] Escrever um `docs/adr/` com decisoes iniciais (ORM, fila/background jobs, deploy).

---

## Fase 1 - Bootstrap do Repo, Padroes e Ambiente de Dev

- [ ] Criar estrutura de pastas conforme arquitetura:
- [ ] `backend/` (services + api)
- [ ] `agents/` (Agno agents definitions)
- [ ] `mcp/instagram_mcp_server/` (MCP server)
- [ ] `llm/` (adapter/providers)
- [ ] `database/` (modelos/migrations)
- [ ] `electron-dashboard/` (Electron + React)
- [ ] Adicionar `README.md` com:
- [ ] Como subir stack local (docker compose).
- [ ] Como rodar backend, agentos, mcp e dashboard.
- [ ] Como configurar variaveis (.env).
- [ ] Definir padrao de configuracao via env vars e criar `.env.example`.
- [ ] Fixar versoes de runtime (Python e Node) e documentar:
- [ ] Python (ex: 3.12)
- [ ] Node (ex: 20 LTS)
- [ ] Criar padrao de qualidade:
- [ ] Python: formatter (ruff format/black), linter (ruff), type-check (mypy/pyright), tests (pytest).
- [ ] JS/TS: eslint, prettier, typecheck.
- [ ] Configurar `pre-commit` (Python) e hooks do frontend.
- [ ] Definir padrao de logs (JSON estruturado) e correlation-id desde o comeco.
- [ ] Criar `docker-compose.yml` para dev com:
- [ ] Postgres
- [ ] Backend API
- [ ] AgentOS runtime
- [ ] Instagram MCP Server
- [ ] (Opcional) Ollama local
- [ ] Criar `Makefile` (ou scripts) para comandos padrao:
- [ ] `make dev`, `make test`, `make lint`, `make fmt`, `make migrate`
- [ ] Configurar CI minimo (GitHub Actions):
- [ ] Lint + typecheck + tests (Python)
- [ ] Lint + typecheck + build (frontend)
- [ ] Build de imagens Docker (sem deploy ainda)

---

## Fase 2 - Modelos de Dominio, DTOs e Contratos

- [ ] Criar pacote compartilhado de contratos (recomendado):
- [ ] `shared/` (Pydantic models) para DTOs entre backend <-> agentes <-> mcp.
- [ ] Definir DTOs base (Pydantic):
- [ ] `NicheConfigDTO` (niche_name, keywords, hashtags, seed_accounts).
- [ ] `ProspectSessionDTO` (id, niche, target_profiles, qualified_count, status, created_at).
- [ ] `InstagramProfileDTO` (username, name, bio, metrics, urls, etc).
- [ ] `InstagramPostDTO` (caption, hashtags, timestamp, media info, engagement).
- [ ] `ProfileEvaluationDTO` (scores + notes conforme requirements).
- [ ] `ClassificationDTO` (`HIGH|MEDIUM|LOW` + justificativa curta).
- [ ] `PersonalizationDTO` (nome, profissao, elogio_verificavel).
- [ ] `MessageDraftDTO` (texto gerado via template + metadados).
- [ ] `MessageLogDTO` (prospect_id, sent_at, mode, status, provider metadata).
- [ ] Definir erros padrao (DTO de erro) entre servicos:
- [ ] Erros MCP (auth falhou, rate limit, bloqueio, timeout, dados incompletos).
- [ ] Erros LLM (timeout, invalid schema, provider error).
- [ ] Documentar contratos no `docs/contracts/`:
- [ ] Payloads de entrada/saida dos endpoints do backend.
- [ ] Payloads de entrada/saida das execucoes de agentes via AgentOS.
- [ ] Tools expostas pelo Instagram MCP (assinaturas, parametros e exemplos).

---

## Fase 3 - Persistencia (Postgres) e Migracoes

- [ ] Escolher stack de persistencia (ex: SQLAlchemy 2 + Alembic) e padronizar.
- [ ] Modelar tabelas conforme requirements/architecture:
- [ ] `sessions`
- [ ] `prospects`
- [ ] `evaluations`
- [ ] `message_logs`
- [ ] `niche_configs`
- [ ] Incluir campos de auditoria:
- [ ] `created_at`, `updated_at`
- [ ] `source` (como descobriu), `raw_snapshot_ref` (ponteiro para blob, se usar)
- [ ] `last_error`, `last_attempt_at`, `locked_until` (para controle resiliente)
- [ ] Criar migracoes iniciais (DDL) e rodar em dev via compose.
- [ ] Criar camada repository (sem regras de negocio):
- [ ] `backend/repository/prospect_repository.py`
- [ ] `backend/repository/session_repository.py`
- [ ] Repos adicionais: `niche_config_repository.py`, `message_log_repository.py`, `evaluation_repository.py`
- [ ] Garantir idempotencia e constraints:
- [ ] Unique por `prospects.username` (por nicho, se necessario).
- [ ] Unique/indices para evitar duplicados em `message_logs` (prospect + template + janela de tempo).
- [ ] Criar testes de persistencia (pytest) com banco ephemeral (ex: testcontainers ou postgres do compose).
- [ ] Criar politica de retencao (migracao/cron) para dados antigos, se aplicavel.

---

## Fase 4 - Backend API (Application Layer)

- [ ] Implementar `backend/api/application_api.py` (FastAPI recomendado) com:
- [ ] Healthcheck (`/healthz`, `/readyz`) e endpoint de versao.
- [ ] AuthN/AuthZ (minimo viavel):
- [ ] Protecao do dashboard (login) e tokens para chamadas.
- [ ] RBAC simples (admin/operator/viewer) se necessario.
- [ ] Endpoints CRUD:
- [ ] `NicheConfig` (listar/criar/editar/remover).
- [ ] `ProspectSession` (criar/iniciar/pausar/retomar/finalizar).
- [ ] `Prospects` (listar/filtrar/detalhar, status transitions).
- [ ] `Review Queue` (listar pendentes, aprovar/rejeitar, editar mensagem draft).
- [ ] `Messaging` (enfileirar envio, reenviar, cancelar).
- [ ] Endpoints operacionais:
- [ ] Iniciar loop do orchestrator para uma sessao.
- [ ] Parar/pausar com seguranca.
- [ ] Consultar progresso/metricas (qualified_count, tentativas, rate-limit status).
- [ ] Padronizar responses + errors (DTOs da Fase 2).
- [ ] Instrumentar logging estruturado + correlation-id.
- [ ] Criar testes API (pytest + httpx) para endpoints principais.

---

## Fase 5 - LLM Adapter Layer (Model-Agnostic)

- [ ] Implementar interface `LLMClient` (`generate`, `structured_generate`) conforme `architecture.md`.
- [ ] Implementar providers:
- [ ] Ollama (dev/local)
- [ ] OpenAI (prod)
- [ ] Anthropic (prod)
- [ ] Definir configuracao via env:
- [ ] provider default, model id, timeouts, retries, max tokens.
- [ ] Implementar `structured_generate` com:
- [ ] Schema (Pydantic) + validacao.
- [ ] Re-try com "repair" quando JSON invalido (limite de tentativas).
- [ ] Medicao de custos/uso (tokens, latencia) e logging.
- [ ] Implementar estrategias de resiliencia:
- [ ] Circuit breaker simples por provider.
- [ ] Fallback opcional (ex: OpenAI -> Anthropic) para operacao.
- [ ] Criar testes unitarios com mocks (nao chamar rede).

---

## Fase 6 - Instagram MCP Server (Integration Layer)

- [ ] Definir implementacao do MCP server (Python ou Node) e padronizar transporte:
- [ ] Dev local: `stdio` (processo local) ou `streamable-http` (recomendado).
- [ ] Prod: `streamable-http` com auth interna (token).
- [ ] Implementar tools (requirements):
- [ ] `search_profiles`
- [ ] `search_by_hashtag`
- [ ] `get_profile`
- [ ] `get_recent_posts`
- [ ] `get_followers`
- [ ] Definir tool(s) de mensageria (necessario para `MessagingController`):
- [ ] Confirmar nome/assinatura (ex: `send_message` / `send_dm`) e implementar.
- [ ] Implementar autenticacao/operacao Instagram:
- [ ] Credenciais armazenadas em secrets (nao versionar).
- [ ] Rotacao/expiracao de sessao.
- [ ] Tratamento de desafios (2FA/checkpoint) com fluxo operacional documentado.
- [ ] Implementar controles de resiliencia:
- [ ] Timeouts, retries, backoff.
- [ ] Rate-limit awareness (retornar erro tipado para ReputationEngine atuar).
- [ ] Anti-ban: user-agent, delays, limites, e "cooldown" por acao.
- [ ] Definir formatos de retorno (DTOs) para o backend/agents consumirem.
- [ ] Criar testes de contrato (schema) e smoke tests em ambiente de dev.
- [ ] Documentar `mcp/instagram_mcp_server/README.md` com como rodar e debugar.

---

## Fase 7 - Discovery Service (Application Layer)

- [ ] Implementar `backend/discovery/instagram_discovery_service.py` que:
- [ ] Consome MCP tools para discovery (keywords, hashtags, followers de seed_accounts, suggested).
- [ ] Normaliza e deduplica candidatos (username como chave).
- [ ] Enriquecimento minimo (buscar perfil e posts recentes via MCP).
- [ ] Salva candidatos como `Prospect` com status `DISCOVERED` (ou equivalente) de forma idempotente.
- [ ] Definir estrategia de "budget" por sessao:
- [ ] Quantos perfis por rodada, limites por tool, e priorizacao.
- [ ] Implementar filtros basicos pre-LLM (semantica simples) para reduzir custo:
- [ ] Idioma, sinais minimos de negocio, tamanho de conta, etc (configuravel).
- [ ] Criar testes (mock MCP) e fixtures com perfis simulados.

---

## Fase 8 - Agentes (Agno) + AgentOS Runtime (Agent Layer)

- [ ] Definir runtime do AgentOS (servico separado recomendado):
- [ ] Criar app que sobe `AgentOS(agents=[...])` e expoe FastAPI.
- [ ] Configurar armazenamento de session/memory do AgentOS (dev: sqlite; prod: decidir).
- [ ] Implementar **ProfileAnalysisAgent**:
- [ ] Input schema: `InstagramProfileDTO` + posts/reels/stories (quando disponivel) + signals agregados.
- [ ] Output schema: `ProfileEvaluationDTO` + `ClassificationDTO` + notas.
- [ ] Instrucoes cobrindo todos os itens do requirements (BIO/FEED/POSTS/REELS/STORIES/ENGAGEMENT/CONSTANCIA/POSICIONAMENTO).
- [ ] Implementar **PersonalizationAgent**:
- [ ] Output schema: `PersonalizationDTO` (nome, profissao, elogio real verificavel).
- [ ] Regra: elogio deve referenciar algo verificavel no conteudo recebido (sem inventar).
- [ ] Implementar geracao de mensagem via template (recomendado deterministico):
- [ ] Criar `MessageTemplateEngine` que aplica o template EchoLab com placeholders (sem "improvisar").
- [ ] (Opcional) Se usar LLM para preencher campos, limitar a gerar apenas os placeholders, nao o texto inteiro.
- [ ] Implementar **LearningAgent** (se usar LLM) ou manter rule-based:
- [ ] Input: outcomes (reply, interest, conversion) + avaliacao/classificacao.
- [ ] Output: ajustes sugeridos de pesos/heuristicas (estrutura tipada).
- [ ] Criar testes de schema (garantir que output sempre valida nos Pydantic models).
- [ ] Instrumentar metricas de execucao dos agentes (latencia, tokens, falhas) para observabilidade.

---

## Fase 9 - Orchestrator + Workflow End-to-End

- [ ] Implementar `backend/orchestrator/prospect_session_orchestrator.py`:
- [ ] Loop principal ate `qualified_profiles >= target_profiles`.
- [ ] Rodadas: discovery -> analysis -> qualify -> personalize -> persist.
- [ ] Persistir checkpoints para retomar apos crash (sessao stateful).
- [ ] Garantir idempotencia por rodada (nao reprocessar o mesmo prospect desnecessariamente).
- [ ] Implementar fila/execucao em background (decidir tecnologia):
- [ ] Minimo: task runner simples por processo + lock no Postgres.
- [ ] Prod: considerar fila (Redis/Celery/Dramatiq/Arq) e workers separados.
- [ ] Implementar Qualificacao:
- [ ] Regra: somente `HIGH|MEDIUM` viram "qualified".
- [ ] Atualizar `qualified_count` na sessao e status do prospect.
- [ ] Implementar politicas de re-tentativa:
- [ ] Falha no MCP: retry com backoff e marcar prospect como `FAILED_TEMP` com `locked_until`.
- [ ] Falha no agente/LLM: retry limitado e fallback de provider (se habilitado).
- [ ] Criar teste de integracao end-to-end (mock MCP + mock LLM) simulando uma sessao completa.

---

## Fase 10 - Messaging Controller + Reputation Engine

- [ ] Implementar `backend/messaging/messaging_controller.py` com modos:
- [ ] `MANUAL` (somente envia quando usuario clicar).
- [ ] `APPROVAL_REQUIRED` (gera draft, coloca em Review Queue; envia apos aprovacao).
- [ ] `AUTO` (envia automaticamente respeitando ReputationEngine).
- [ ] Implementar `backend/reputation/reputation_engine.py` (sem LLM) com:
- [ ] Limite diario de mensagens (global e por conta).
- [ ] Intervalos entre envios (cooldown) + jitter.
- [ ] Deteccao de duplicados (mesmo prospect / mesma campanha / janela de tempo).
- [ ] Bloqueio ao detectar sinais de risco (ex: muitas falhas, muitos desafios).
- [ ] Persistir `MessageLog` com status e metadados do envio (inclui erro/response).
- [ ] Integrar envio via MCP (tool de mensageria) e tratar respostas.
- [ ] Criar testes unitarios do ReputationEngine (deterministico, com clock fake).

---

## Fase 11 - Learning Engine (Heuristicas e Feedback Loop)

- [ ] Implementar `backend/learning/learning_engine.py`:
- [ ] Consumir outcomes (reply_status, interest_flag, conversion) a partir de `message_logs` e atualizacoes do usuario.
- [ ] Calcular metricas por nicho/campanha (taxa de resposta, interesse, conversao).
- [ ] Ajustar heuristicas de qualificacao ao longo do tempo:
- [ ] Rule-based inicialmente (simples e observavel).
- [ ] (Opcional) Incorporar LearningAgent para sugestoes, sempre com aprovacao/limites.
- [ ] Expor no dashboard configuracoes e visibilidade do aprendizado (o que mudou e por que).
- [ ] Criar testes de regressao (garantir que mudancas nao pioram drasticamente metricas em dados historicos).

---

## Fase 12 - Electron Dashboard (UI Layer)

- [ ] Inicializar `electron-dashboard/` (Electron + React + TS) com:
- [ ] Estrutura de rotas/paginas: Sessions, Prospects, Review Queue, Messaging, Settings.
- [ ] Cliente API (fetch/axios) com auth, retries e tratamento de erros.
- [ ] Tela Sessions:
- [ ] Criar sessao (escolher niche_config, definir target_profiles).
- [ ] Iniciar/pausar/retomar/finalizar e ver progresso.
- [ ] Tela Prospects:
- [ ] Lista com filtros (status, classificacao, nicho).
- [ ] Detalhe do prospect (bio, posts, avaliacao, notas).
- [ ] Tela Review Queue:
- [ ] Aprovar/rejeitar, editar placeholders da mensagem (sem fugir do template).
- [ ] Tela Messaging:
- [ ] Historico de envios, status, re-tentativas, erros, rate-limit.
- [ ] Tela Settings:
- [ ] CRUD de NicheConfig.
- [ ] Configs do ReputationEngine (limites, cooldowns).
- [ ] Configs de providers (somente leitura/mascarado, ou via backend).
- [ ] Implementar UX para operacao segura:
- [ ] Confirmacoes antes de AUTO mode.
- [ ] Alertas de risco (rate-limit, falhas, bloqueios).
- [ ] Build e packaging (Windows/macOS/Linux) e assinaturas (se aplicavel).

---

## Fase 13 - Observabilidade, Auditoria e Resiliencia

- [ ] Logging estruturado em todos os servicos (backend, agentos, mcp).
- [ ] Correlation-id propagado entre:
- [ ] Backend -> AgentOS
- [ ] Backend -> MCP server
- [ ] Adicionar tracing (OpenTelemetry) com export (ex: OTLP) e dashboard (Jaeger/Grafana Tempo).
- [ ] Metricar:
- [ ] Latencia por endpoint/tool/agent
- [ ] Taxa de erro por componente
- [ ] Throughput por sessao
- [ ] Tokens/custos por agente
- [ ] Criar auditoria:
- [ ] Tabela `audit_logs` (quem fez o que, quando, antes/depois) para acoes criticas (envio de mensagem, mudanca de config).
- [ ] Criar runbook operacional em `docs/runbooks/`:
- [ ] Como lidar com desafios/locks do Instagram
- [ ] Como pausar rapidamente o envio (kill switch)
- [ ] Como rotacionar credenciais
- [ ] Implementar "kill switch":
- [ ] Flag global para desativar envios (backend recusa enviar e mostra motivo).
- [ ] Implementar protecoes contra loops infinitos e runaway costs.

---

## Fase 14 - Seguranca e Boas Praticas de Producao

- [ ] Secrets:
- [ ] Remover segredos do repo, usar env vars/secret manager.
- [ ] Rotacao e permissao minima.
- [ ] Hardening de rede:
- [ ] Servicos internos nao expostos publicamente (AgentOS e MCP atras de rede privada/VPN ou auth forte).
- [ ] TLS e headers de seguranca.
- [ ] Rate limiting no backend API.
- [ ] Validacao forte de entrada (Pydantic) e protecao contra abuso.
- [ ] Backup/restore do Postgres (automatizado) + teste de restore.
- [ ] Migracoes seguras (deploy com migra antes, rollback plan).
- [ ] Politica de retencao/anonimizacao (se aplicavel).

---

## Fase 15 - Deploy e Operacao (Producao)

- [ ] Definir estrategia de deploy:
- [ ] Imagens Docker para `backend`, `agentos`, `instagram-mcp`, `electron-dashboard` (se servir assets) e `postgres`.
- [ ] Definir ambientes: `dev`, `staging`, `prod` com configs isoladas.
- [ ] Provisionar infraestrutura:
- [ ] Banco gerenciado ou VM + Postgres.
- [ ] Storage/logging/monitoring.
- [ ] Configurar CI/CD:
- [ ] Pipeline: test -> build -> push -> deploy staging -> smoke -> deploy prod.
- [ ] Migracoes automatizadas (com guard rails).
- [ ] Smoke tests pos-deploy (healthz, run de agente dummy, MCP ping).
- [ ] Definir estrategia de atualizacao do Electron:
- [ ] Manual (download) ou auto-update (com assinatura).
- [ ] Criar checklist de release (versao, changelog, rollback).

---

## Fase 16 - Validacao Final (E2E), Documentacao e Go-Live

- [ ] Criar conjunto de testes E2E:
- [ ] Sessao completa com MCP em sandbox/conta de teste.
- [ ] Review Queue -> aprovacao -> envio -> log.
- [ ] Testes de carga basicos (limites do backend e fila).
- [ ] Validar comportamento anti-spam (limites, cooldown, jitter) na pratica.
- [ ] Validar que a mensagem segue 100% o template EchoLab (sem improvisacao).
- [ ] Documentacao final:
- [ ] `docs/` com arquitetura atual, operacao, troubleshooting.
- [ ] Playbook de nichos (como configurar keywords/hashtags/seed_accounts).
- [ ] Treinamento interno (EchoLab) + checklist operacional diario.
- [ ] Go-live em producao:
- [ ] Monitorar metricas de erro e rate-limit nas primeiras execucoes.
- [ ] Ajustar limites do ReputationEngine e heuristicas iniciais.
