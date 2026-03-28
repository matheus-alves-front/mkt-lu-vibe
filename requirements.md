
# SOFTWARE-REQUIREMENTS.md

## 1. Visão Geral do Sistema

O sistema é um Prospecting Intelligence System para Instagram, desenvolvido para a EchoLab.
Seu objetivo é identificar perfis profissionais no Instagram com potencial para contratação
de serviços de gestão de redes sociais, analisar profundamente sua comunicação digital e
gerar abordagens personalizadas para prospecção.

O software implementa integralmente o fluxo definido no documento de prospecção da EchoLab.

O sistema deve ser robusto, stateful, extensível e orientado a workflows multi‑agent
utilizando Agno + AgentOS.

---

## 2. Objetivos do Software

O sistema deve:

- Descobrir perfis automaticamente no Instagram
- Analisar profundamente perfis profissionais
- Classificar oportunidades
- Gerar mensagens personalizadas
- Registrar interações
- Permitir envio manual e assistido
- Aprender com resultados
- Evitar comportamento de spam
- Operar com dashboard Electron

---

## 3. Arquitetura Geral

### Backend Services
- ProspectSessionOrchestrator
- InstagramDiscoveryService
- MessagingController
- ReputationEngine
- LearningEngine
- Persistence Layer
- MCP Client Layer
- LLM Adapter Layer

### Agents (Agno + AgentOS)
- ProfileAnalysisAgent
- PersonalizationAgent
- LearningAgent

### Infraestrutura
- AgentOS runtime
- MCP Instagram Server
- PostgreSQL database
- Electron dashboard
- LLM provider adapter

---

## 4. Sessões de Prospecção

### ProspectSession
Campos:

- id
- niche
- target_profiles
- qualified_count
- status
- created_at

O orchestrator deve executar até:

qualified_profiles >= target_profiles

---

## 5. Discovery Automático

O sistema deve buscar perfis automaticamente utilizando:

- palavras-chave do nicho
- hashtags
- seguidores de perfis referência
- perfis sugeridos

Discovery deve ser realizado via MCP.

---

## 6. Configuração de Nichos

### NicheConfig

- niche_name
- keywords[]
- hashtags[]
- seed_accounts[]

Configurável via dashboard.

---

## 7. Análise Completa de Perfil do Instagram

O ProfileAnalysisAgent deve analisar TODO o conteúdo público disponível:

BIO:
- proposta de valor
- clareza do serviço
- CTA
- linguagem

FEED:
- consistência visual
- qualidade das artes
- padrão de design
- estratégia de conteúdo

POSTS:
- legendas
- hashtags
- frequência
- storytelling
- valor educativo
- autoridade

REELS:
- formato
- narrativa
- consistência

STORIES (quando acessível):
- frequência
- bastidores
- prova social

ENGAGEMENT:
- comentários
- interação
- comunidade

CONSTÂNCIA:
- intervalos entre posts
- perfil parado

POSICIONAMENTO:
- percepção profissional
- consistência de marca

---

## 8. Evaluation Model

ProfileEvaluation:

- bio_score
- visual_score
- consistency_score
- authority_score
- positioning_score
- engagement_score
- notes

---

## 9. Classificação

- HIGH
- MEDIUM
- LOW

Prosseguir apenas com HIGH e MEDIUM.

---

## 10. Personalização

O PersonalizationAgent deve extrair:

- nome
- profissão
- elogio real verificável

---

## 11. Geração de Mensagem

A IA deve usar exclusivamente o template definido pela EchoLab.
Sem improvisação.

---

## 12. Messaging Controller

Modos:

- MANUAL
- APPROVAL_REQUIRED
- AUTO

---

## 13. Reputation Engine

Controla:

- limite diário de mensagens
- intervalos entre envios
- duplicação de contatos
- jitter timing

---

## 14. Learning Engine

Aprende com:

- resposta do lead
- interesse
- conversão

Ajusta heurísticas de qualificação.

---

## 15. Persistência

### Prospect
- username
- name
- niche
- evaluation
- classification
- status
- personalized_message

### MessageLog
- prospect_id
- sent_at
- mode
- status

---

## 16. Dashboard Electron

Páginas:

- Sessions
- Prospects
- Review Queue
- Messaging
- Settings

---

## 17. MCP Requirements

Instagram MCP deve expor:

- search_profiles
- search_by_hashtag
- get_profile
- get_recent_posts
- get_followers

---

## 18. LLM Requirements

Sistema model‑agnostic:

- Ollama
- OpenAI
- Anthropic

---

## 19. Requisitos Não Funcionais

O sistema deve ser:

- stateful
- extensível
- observável
- resiliente
- auditável
- desacoplado de providers
- desacoplado de UI