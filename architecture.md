
# SOFTWARE-ARCHITECTURE.md

## 1. Visão arquitetural

Arquitetura em camadas:

UI Layer (Electron React App)
Application Layer (Workflow + Services)
Agent Layer (Agno via AgentOS)
Integration Layer (MCP Servers)
Persistence Layer (Postgres)
LLM Adapter Layer

---

## 2. Estrutura de diretórios

prospecting-engine/
│
├── backend/
│   ├── orchestrator/
│   │   └── prospect_session_orchestrator.py
│   │
│   ├── discovery/
│   │   └── instagram_discovery_service.py
│   │
│   ├── messaging/
│   │   └── messaging_controller.py
│   │
│   ├── reputation/
│   │   └── reputation_engine.py
│   │
│   ├── learning/
│   │   └── learning_engine.py
│   │
│   ├── repository/
│   │   ├── prospect_repository.py
│   │   └── session_repository.py
│   │
│   └── api/
│       └── application_api.py
│
├── agents/
│   ├── profile_analysis_agent.py
│   ├── personalization_agent.py
│   └── learning_agent.py
│
├── mcp/
│   └── instagram_mcp_server/
│
├── llm/
│   ├── llm_client.py
│   ├── ollama_provider.py
│   └── openai_provider.py
│
├── database/
│   └── models.py
│
└── electron-dashboard/
    └── (React App)

---

## 3. Fluxo de execução

Session Creation → Orchestrator
Orchestrator → DiscoveryService
DiscoveryService → MCP Instagram Server
Candidates → ProfileAnalysisAgent
Evaluation → Qualification
Qualified → PersonalizationAgent
Persist → Repository
Review → Dashboard
MessagingController → Send

---

## 4. Orchestrator

O orchestrator controla o ciclo de vida da sessão.

Pseudo‑fluxo:

while not target_reached:
    candidates = discovery.collect()
    evaluations = analysis_agent.run(candidates)
    qualified = qualify(evaluations)
    personalized = personalize(qualified)
    repository.save(personalized)

---

## 5. Agent Layer

Executado via AgentOS.

Agentes:
- ProfileAnalysisAgent
- PersonalizationAgent
- LearningAgent

Agentes nunca acessam banco diretamente.
Eles recebem DTOs e retornam DTOs.

---

## 6. MCP Layer

Instagram MCP Server expõe ferramentas:

search_profiles()
search_by_hashtag()
get_profile()
get_recent_posts()
get_followers()

DiscoveryService consome essas tools.

---

## 7. Messaging Controller

Modos:

MANUAL
APPROVAL_REQUIRED
AUTO

Responsável por delegar envio ao MCP.

---

## 8. Reputation Engine

Implementa:

rate limiting
cooldown
jitter
duplicate detection

Sem uso de LLM.

---

## 9. Learning Engine

Observa resultados e ajusta heurísticas.

Entrada:
classification
response_status
interest_flag

Saída:
heuristic weight adjustments

---

## 10. LLM Adapter

Interface única:

class LLMClient:
    generate()
    structured_generate()

Providers:
- Ollama
- OpenAI

Agentes nunca dependem de provider específico.

---

## 11. Dashboard Electron

Frontend React consumindo Application API.

Páginas:
Sessions
Prospects
Review Queue
Messaging
Settings

---

## 12. Persistência

Postgres como source of truth.

Tabelas principais:
prospects
sessions
message_logs
evaluations
niche_configs