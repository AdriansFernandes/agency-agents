# Nexus Spatial: Exercício Completo de Descoberta da Agência

> **Tipo de exercício:** Descoberta de produto multiagente
> **Data:** 5 de março de 2026
> **Agentes mobilizados:** 8 (em paralelo)
> **Duração:** ~10 minutos de tempo real
> **Propósito:** Demonstrar a orquestração da agência inteira, da identificação da oportunidade até o planejamento completo

---

## Sumário (Table of Contents)

1. [A Oportunidade](#1-a-oportunidade-1-the-opportunity)
2. [Validação de Mercado](#2-validação-de-mercado-2-market-validation)
3. [Arquitetura Técnica](#3-arquitetura-técnica-3-technical-architecture)
4. [Estratégia de Marca](#4-estratégia-de-marca-4-brand-strategy)
5. [Go-to-Market e Crescimento](#5-go-to-market-e-crescimento-5-go-to-market--growth)
6. [Blueprint de Suporte ao Cliente](#6-blueprint-de-suporte-ao-cliente-6-customer-support-blueprint)
7. [Direção de Pesquisa e Design de UX](#7-direção-de-pesquisa-e-design-de-ux-7-ux-research--design-direction)
8. [Plano de Execução do Projeto](#8-plano-de-execução-do-projeto-8-project-execution-plan)
9. [Arquitetura de Interface Espacial](#9-arquitetura-de-interface-espacial-9-spatial-interface-architecture)
10. [Síntese Entre Agentes](#10-síntese-entre-agentes-10-cross-agent-synthesis)

---

## 1. A Oportunidade (1. The Opportunity)

### Como foi encontrada

Pesquisa web em múltiplas fontes identificou três tendências convergentes:

- A **infraestrutura/orquestração de IA** é a categoria de software que mais cresce (mercado de orquestração de IA avaliado em ~US$ 13,5 bi em 2026, CAGR de 22%+)
- A **computação espacial** (Vision Pro, WebXR) está amadurecendo, mas carece de apps corporativos matadores
- Toda ferramenta de workflow de IA existente (LangSmith, n8n, Flowise, CrewAI) é um **dashboard 2D plano**

### O conceito: Nexus Spatial

Um Centro de Comando de Agentes de IA em computação espacial -- uma aplicação VisionOS + WebXR que oferece um centro de comando 3D imersivo para orquestrar, monitorar e interagir com agentes de IA. Os usuários visualizam pipelines de agentes como grafos de nós em 3D, monitoram saídas em tempo real em painéis espaciais, constroem workflows com arrastar e soltar no espaço 3D e colaboram em ambientes espaciais compartilhados.

### Por que esta agência está posicionada de forma única

A agência tem expertise profunda em computação espacial (desenvolvedores XR, engenheiros VisionOS, especialistas em Metal, arquitetos de interface) junto com uma stack completa de engenharia, design, marketing e operações -- uma combinação rara para um produto que exige tanto domínio de computação espacial quanto rigor de software corporativo.

### Fontes

- [Profitable SaaS Ideas 2026 (273K+ Reviews)](https://bigideasdb.com/profitable-saas-micro-saas-ideas-2026)
- [2026 SaaS and AI Revolution: 20 Top Trends](https://fungies.io/the-2026-saas-and-ai-revolution-20-top-trends/)
- [Top 21 Underserved Markets 2026](https://mktclarity.com/blogs/news/list-underserved-niches)
- [Fastest Growing Products 2026 - G2](https://www.g2.com/best-software-companies/fastest-growing)
- [PwC 2026 AI Business Predictions](https://www.pwc.com/us/en/tech-effect/ai-analytics/ai-predictions.html)

---

## 2. Validação de Mercado (2. Market Validation)

**Agente:** Product Trend Researcher

### Veredito: GO CONDICIONAL -- 2D primeiro, espacial depois

### Tamanho de mercado

| Segmento | Valor em 2026 | Crescimento |
|---------|-----------|--------|
| Ferramentas de orquestração de IA | US$ 13,5 bi | CAGR de 22,3% |
| Agentes de IA autônomos | US$ 8,5 bi | CAGR de 45,8% até US$ 50,3 bi em 2030 |
| Realidade estendida | US$ 10,64 bi | CAGR de 40,95% |
| Computação espacial (amplo) | US$ 170-220 bi | Varia conforme a definição |

### Cenário competitivo

**Orquestração de agentes de IA (tudo 2D):**

| Ferramenta | Força | Lacuna de UX |
|------|----------|--------|
| LangChain/LangSmith | Orquestração baseada em grafo, US$ 39/usuário/mês | Dashboard plano; grafos complexos ilegíveis em escala |
| CrewAI | 100 mil+ desenvolvedores, execução rápida | CLI-first, ferramental visual mínimo |
| Microsoft Agent Framework | Integração corporativa | Embutido no portal Azure, sem UI própria |
| n8n | Construtor visual de workflows, US$ 20-50/mês | Canvas 2D sofre com relações entre agentes |
| Flowise | Fluxos de IA com arrastar e soltar | Limitado a fluxos lineares, sem monitoramento multiagente |

**Produtos de "mission control" (emergentes, todos 2D):**
- cmd-deck: quadro Kanban para agentes de código de IA
- Supervity Agent Command Center: observabilidade corporativa
- OpenClaw Command Center: gestão de frotas de agentes
- Mission Control AI: gestão de trabalhadores sintéticos
- Mission Control HQ: coordenação por squads

**A lacuna:** os produtos são ou espaciais-mas-não-focados-em-IA, ou focados-em-IA-mas-2D-planos. Nenhum produto ocupa a interseção.

### Reality check do Vision Pro

- Base instalada: ~1 milhão de unidades no mundo (vendas caíram 95% desde o lançamento)
- A Apple mudou o foco para óculos AR leves
- Existem apenas ~3.000 apps específicos para VisionOS
- **Implicação:** NÃO lidere com VisionOS. Lidere com web, adicione WebXR, VisionOS nativo por último.

### WebXR como o desbloqueio de distribuição

- O Safari adotou a WebXR Device API no fim de 2025
- Aumento de 40% na adoção de WebXR em 2026
- O WebGPU entrega renderização quase nativa nos navegadores
- O Android XR suporta os padrões WebXR e OpenXR

### Personas-alvo e preços

| Nível | Preço | Alvo |
|------|-------|--------|
| Explorer | Grátis | Desenvolvedores, construtores solo (3 agentes, visualizador WebXR) |
| Pro | US$ 99/usuário/mês | Times pequenos (25 agentes, colaboração) |
| Team | US$ 249/usuário/mês | Times de IA de médio porte (agentes ilimitados, analytics) |
| Enterprise | Personalizado (US$ 2 mil-10 mil/mês) | Grandes empresas (SSO, RBAC, on-prem, SLA) |

### Estratégia faseada recomendada

1. **Meses 1-6:** Construir um dashboard web 2D premium com capacidades 2.5D via Three.js. Meta: 50 times pagantes, US$ 60 mil de MRR.
2. **Meses 6-12:** Adicionar modo espacial WebXR opcional (no navegador). Meta: 200 times, US$ 300 mil de MRR.
3. **Meses 12-18:** App nativo para VisionOS apenas se a demanda espacial for validada. Meta: 500 times, US$ 1 mi+ de MRR.

### Riscos principais

| Risco | Severidade |
|------|----------|
| A base instalada do Vision Pro é criticamente pequena | ALTA |
| "Solução espacial em busca de um problema" -- o 3D é realmente 10x melhor que o 2D? | ALTA |
| Posicionamento de "mission control" lotado (5+ produtos já) | MODERADA |
| Adoção de computação espacial no corporativo ainda em estágio inicial | MODERADA |
| Complexidade de integração entre frameworks de IA | MODERADA |

### Fontes

- [MarketsandMarkets - AI Orchestration Market](https://www.marketsandmarkets.com/Market-Reports/ai-orchestration-market-148121911.html)
- [Deloitte - AI Agent Orchestration Predictions 2026](https://www.deloitte.com/us/en/insights/industry/technology/technology-media-and-telecom-predictions/2026/ai-agent-orchestration.html)
- [Mordor Intelligence - Extended Reality Market](https://www.mordorintelligence.com/industry-reports/extended-reality-xr-market)
- [Fintool - Vision Pro Production Halted](https://fintool.com/news/apple-vision-pro-production-halt)
- [MadXR - WebXR Browser-Based Experiences 2026](https://www.madxr.io/webxr-browser-immersive-experiences-2026.html)

---

## 3. Arquitetura Técnica (3. Technical Architecture)

**Agente:** Backend Architect

### Visão geral do sistema

Uma arquitetura de 8 serviços com fronteiras de responsabilidade claras, desenhada para escala horizontal e integração de IA agnóstica de fornecedor.

```
+------------------------------------------------------------------+
|                     CLIENT TIER                                   |
|  VisionOS Native (Swift/RealityKit)  |  WebXR (React Three Fiber) |
+------------------------------------------------------------------+
                              |
+-----------------------------v------------------------------------+
|                      API GATEWAY (Kong / AWS API GW)              |
|  Rate limiting | JWT validation | WebSocket upgrade | TLS        |
+------------------------------------------------------------------+
                              |
+------------------------------------------------------------------+
|                      SERVICE TIER                                 |
|  Auth | Workspace | Workflow | Orchestration (Rust) |             |
|  Collaboration (Yjs CRDT) | Streaming (WS) | Plugin | Billing    |
+------------------------------------------------------------------+
                              |
+------------------------------------------------------------------+
|                      DATA TIER                                    |
|  PostgreSQL 16 | Redis 7 Cluster | S3 | ClickHouse | NATS        |
+------------------------------------------------------------------+
                              |
+------------------------------------------------------------------+
|                    AI PROVIDER TIER                                |
|  OpenAI | Anthropic | Google | Local Models | Custom Plugins      |
+------------------------------------------------------------------+
```

### Stack tecnológica

| Componente | Tecnologia | Justificativa |
|-----------|------------|-----------|
| Engine de orquestração | **Rust** | Agendamento em sub-ms, zero pausas de GC, segurança de memória para sandboxing de agentes |
| Serviços de API | TypeScript / NestJS | Velocidade de desenvolvimento para serviços com muito CRUD |
| Cliente VisionOS | Swift 6, SwiftUI, RealityKit | Computação espacial de primeira linha com Liquid Glass |
| Cliente WebXR | TypeScript, React Three Fiber | WebXR de nível de produção com o modelo de componentes do React |
| Broker de mensagens | NATS JetStream | Leve, entrega exactly-once, mais simples que o Kafka |
| Colaboração | Yjs (CRDT) + WebRTC | Edição concorrente de grafo 3D sem conflitos |
| Banco primário | PostgreSQL 16 | JSONB para configurações flexíveis, Row-Level Security para isolamento de inquilinos |

### Modelo de dados central

14 tabelas cobrindo:
- **Identidade e acesso:** users, workspaces, team_memberships, api_keys
- **Workflows:** workflows, workflow_versions, nodes, edges
- **Execuções:** executions, execution_steps, step_output_chunks
- **Colaboração:** collaboration_sessions, session_participants
- **Credenciais:** provider_credentials (criptografadas com AES-256-GCM)
- **Cobrança:** subscriptions, usage_records
- **Auditoria:** audit_log (somente inclusão)

### Registro de tipos de nó

```
Built-in Node Types:
  ai_agent          -- Calls an AI provider with a prompt
  prompt_template   -- Renders a template with variables
  conditional       -- Routes based on expression
  transform         -- Sandboxed code snippet (JS/Python)
  input / output    -- Workflow entry/exit points
  human_review      -- Pauses for human approval
  loop              -- Repeats subgraph
  parallel_split    -- Fans out to branches
  parallel_join     -- Waits for branches
  webhook_trigger   -- External HTTP trigger
  delay             -- Timed pause
```

### Canais WebSocket

Streaming em tempo real via WSS com:
- Números de sequência por canal para ordenação
- Detecção de lacunas com pedidos de replay
- Recuperação por snapshot quando atrás de mais de 1000 eventos
- Throttling no cliente para dispositivos menos potentes

### Arquitetura de segurança

| Camada | Mecanismo |
|-------|-----------|
| Autenticação de usuário | OAuth 2.0 (GitHub, Google, Apple) + e-mail/senha + TOTP MFA opcional |
| Chaves de API | Hash SHA-256, com escopo, expiração opcional |
| Serviço a serviço | mTLS via service mesh |
| Autenticação WebSocket | Tickets de uso único com expiração de 30 segundos |
| Armazenamento de credenciais | Envelope encryption (AES-256-GCM + AWS KMS) |
| Sandboxing de código | microVMs gVisor/Firecracker (sem rede, 256MB de RAM, 30s de CPU) |
| Isolamento de inquilinos | Row-Level Security do PostgreSQL + políticas IAM do S3 + escopo de subjects no NATS |

### Metas de escala

| Métrica | Ano 1 | Ano 2 |
|--------|--------|--------|
| Execuções concorrentes de agentes | 5.000 | 50.000 |
| Conexões WebSocket | 10.000 | 100.000 |
| Latência de API P95 | < 150ms | < 100ms |
| Latência de eventos WS P95 | < 80ms | < 50ms |

### Fases do MVP

1. **Semanas 1-6:** editor web 2D, execução sequencial, adaptadores OpenAI + Anthropic
2. **Semanas 7-12:** modo 3D WebXR, execução paralela, hand tracking, RBAC
3. **Semanas 13-20:** colaboração multiusuário, VisionOS nativo, cobrança
4. **Semanas 21-30:** SSO corporativo, SDK de plugins, SOC 2, hardening de escala

---

## 4. Estratégia de Marca (4. Brand Strategy)

**Agente:** Brand Guardian

### Posicionamento

**Criação de categoria em vez de competição em categoria.** A Nexus Spatial define uma nova categoria -- **Spatial AI Operations (SpatialAIOps)** -- em vez de brigar por posição no saturado espaço dos dashboards de observabilidade de IA.

**Declaração de posicionamento:** Para times técnicos que gerenciam workflows complexos de agentes de IA, a Nexus Spatial é o centro de comando 3D imersivo que oferece consciência espacial da orquestração de agentes, ao contrário dos dashboards 2D planos, porque a computação espacial transforma o monitoramento de ler dashboards em habitar sua infraestrutura.

### Validação do nome

"Nexus Spatial" é **validado como forte:**
- "Nexus" se conecta ao framework de orquestração NEXUS (Network of EXperts, Unified in Strategy)
- "Nexus" significa, por si só, "ponto central de conexão" -- perfeito para um centro de comando
- "Spatial" é o descritor padrão de mercado que a Apple e o setor normalizaram
- Foneticamente equilibrado: três sílabas, depois duas
- **Ação necessária:** busca de anterioridade de marca nas Classes de Nice 9, 42 e 38

### Personalidade da marca: O Comandante

| Traço | Expressão | Evita |
|-------|------------|--------|
| **Autoritário** | Claro, direto, tecnicamente preciso | Hype, superlativos, futurismo vago |
| **Composto** | Design limpo, ritmo comedido, espaço em branco | Urgência pela urgência, caos |
| **Pioneiro** | Orgulho discreto, referências contidas ao novo paradigma | "Revolucionário", "que muda o jogo" |
| **Preciso** | Especificações exatas, métricas reais, requisitos honestos | Alegações vagas, jargão de marketing |
| **Acessível** | Linguagem natural de interação, metáforas espaciais | Condescendência, portões de acesso |

### Taglines (classificadas)

1. **"Mission Control for the Agent Era"** -- PRINCIPAL RECOMENDADA
2. "See Your Agents in Space"
3. "Orchestrate in Three Dimensions"
4. "Where AI Operations Become Spatial"
5. "Command Center. Reimagined in Space."
6. "The Dimension Your Dashboards Are Missing"
7. "AI Agents Deserve More Than Flat Screens"

### Sistema de cores

| Cor | Hex | Uso |
|-------|-----|-------|
| Deep Space Indigo | `#1B1F3B` | Canvas escuro fundamental, fundos |
| Nexus Blue | `#4A7BF7` | Marca assinatura, ações primárias |
| Signal Cyan | `#00D4FF` | Destaques espaciais, conexões de dados |
| Command Green | `#00E676` | Sistemas saudáveis, sucesso |
| Alert Amber | `#FFB300` | Avisos, atenção necessária |
| Critical Red | `#FF3D71` | Erros, falhas |

Proporção de uso: Deep Space Indigo 60%, Nexus Blue 25%, Signal Cyan 10%, Semânticas 5%.

### Tipografia

- **Primária:** Inter (UI, corpo de texto, labels)
- **Monoespaçada:** JetBrains Mono (código, logs, saída de agentes)
- **Display:** Space Grotesk (apenas manchetes de marketing)

### Conceitos de logo

Três direções para explorar:

1. **The Spatial Nexus Mark** -- Linhas convergentes que se encontram em um nó central brilhante, com sutil profundidade em perspectiva
2. **The Dimensional Window** -- Viewport estilizado com linhas de perspectiva criando o efeito de olhar para dentro do espaço 3D
3. **The Orbital Array** -- Anéis orbitais ao redor de um ponto central, sugerindo agentes coordenados em movimento

### Valores da marca

- **Spatial Truthfulness** -- Representação honesta do estado do sistema, sem suavização cosmética
- **Operational Gravity** -- Feito para produção, não para demos
- **Dimensional Generosity** -- O WebXR garante que o valor espacial seja acessível a todos
- **Composure Under Complexity** -- Quanto mais complexo o sistema, mais calma a interface

### Design tokens

```css
:root {
  --nxs-deep-space:       #1B1F3B;
  --nxs-blue:             #4A7BF7;
  --nxs-cyan:             #00D4FF;
  --nxs-green:            #00E676;
  --nxs-amber:            #FFB300;
  --nxs-red:              #FF3D71;
  --nxs-void:             #0A0E1A;
  --nxs-slate-900:        #141829;
  --nxs-slate-700:        #2A2F45;
  --nxs-slate-500:        #4A5068;
  --nxs-slate-300:        #8B92A8;
  --nxs-slate-100:        #C8CCE0;
  --nxs-cloud:            #E8EBF5;
  --nxs-white:            #F8F9FC;
  --nxs-font-primary:     'Inter', sans-serif;
  --nxs-font-mono:        'JetBrains Mono', monospace;
  --nxs-font-display:     'Space Grotesk', sans-serif;
}
```

---

## 5. Go-to-Market e Crescimento (5. Go-to-Market & Growth)

**Agente:** Growth Hacker

### Métrica North Star

**Weekly Active Pipelines (WAP)** -- pipelines de agentes únicos com pelo menos uma interação espacial nos últimos 7 dias. Captura criação e engajamento, correlaciona com valor e não é fácil de manipular.

### Preços

| Nível | Anual | Mensal | Alvo |
|------|--------|---------|--------|
| Explorer | Grátis | Grátis | 3 pipelines, prévia WebXR, comunidade |
| Pro | US$ 29/usuário/mês | US$ 39/usuário/mês | Pipelines ilimitados, VisionOS, histórico de 30 dias |
| Team | US$ 59/usuário/mês | US$ 79/usuário/mês | Colaboração, RBAC, SSO, histórico de 90 dias |
| Enterprise | Personalizado (~US$ 150+) | Personalizado | Infra dedicada, SLA, opção on-prem |

Estratégia: teste reverso de 14 dias (recursos Pro, depois downgrade para Free). Meta de conversão de free para pago entre 5% e 8%.

### GTM em 3 fases

**Fase 1: vendas lideradas pelo fundador (meses 1-3)**
- Alvo: engenheiros de IA individuais em startups que usam LangChain/CrewAI e têm Vision Pro
- Táticas: DM para 200 engenheiros de IA de alto perfil, posts semanais de build-in-public, clipes de demo de 30 segundos
- Canais: X/Twitter, LinkedIn, servidores Discord focados em IA, Reddit

**Fase 2: comunidade de desenvolvedores (meses 4-6)**
- Lançamento no Product Hunt (agendado para esta fase, não para a Fase 1)
- Hacker News Show HN, artigos no Dev.to, palestras em conferências
- Anúncios de integração com frameworks de IA populares

**Fase 3: corporativo (meses 7-12)**
- Pipeline de indicação corporativa da Apple, campanhas ABM no LinkedIn
- Estudos de caso corporativos, briefings com analistas (Gartner, Forrester)
- Primeira contratação de AE corporativo, conformidade SOC 2

### Loops de crescimento

1. **Loop de demo com "fator uau"** -- demos espaciais são intrinsecamente compartilháveis. O botão "Share Spatial Preview" gera um link WebXR ou vídeo com um clique. Meta K = 0,3-0,5.
2. **Marketplace de templates** -- usuários avançados publicam templates de pipeline, descobertos por busca, gerando novos cadastros.
3. **Expansão de assentos por colaboração** -- um engenheiro adota, compartilha com colegas, o time expande para plano pago (playbook Slack/Figma).
4. **Descoberta via integração** -- listagens nos diretórios de parceiros LangChain, n8n, OpenAI/Anthropic.

### Estratégia de código aberto

**Código aberto (Apache 2.0):**
- `nexus-spatial-sdk` -- SDK TypeScript/Python para conectar frameworks de agentes
- `nexus-webxr-components` -- biblioteca de componentes React Three Fiber para pipelines 3D
- `nexus-agent-schemas` -- schemas padronizados para representar pipelines de agentes em 3D

**Manter proprietário:** app nativo VisionOS, engine de colaboração, recursos corporativos, infraestrutura hospedada.

### Metas de receita

| Métrica | Mês 6 | Mês 12 |
|--------|---------|----------|
| MRR | US$ 8-15 mil | US$ 50-80 mil |
| Contas gratuitas | 5.000 | 15.000 |
| Assentos pagos | 300 | 1.200 |
| Membros no Discord | 2.000 | 5.000 |
| Estrelas no GitHub (SDK) | 500 | 2.000 |

### Orçamento do primeiro US$ 50 mil

| Categoria | Valor | % |
|----------|--------|---|
| Produção de conteúdo | US$ 12.000 | 24% |
| Developer Relations | US$ 10.000 | 20% |
| Testes de aquisição paga | US$ 8.000 | 16% |
| Comunidade e ferramentas | US$ 5.000 | 10% |
| Product Hunt e lançamento | US$ 3.000 | 6% |
| Manutenção de código aberto | US$ 3.000 | 6% |
| PR e outreach | US$ 4.000 | 8% |
| Parcerias | US$ 2.000 | 4% |
| Reserva | US$ 3.000 | 6% |

### Parcerias principais

- **Nível 1 (crítico):** Anthropic, OpenAI -- integrações de API de primeira linha, listagens no programa de parceiros
- **Nível 2 (adoção):** LangChain, CrewAI, n8n -- integrações com frameworks, polinização cruzada de comunidade
- **Nível 3 (plataforma):** Apple -- kit de desenvolvimento Vision Pro, destaque na App Store, WWDC
- **Nível 4 (ecossistema):** GitHub, Hugging Face, Docker -- integrações com plataformas de desenvolvedor

### Fontes

- [AI Orchestration Market Size - MarketsandMarkets](https://www.marketsandmarkets.com/Market-Reports/ai-orchestration-market-148121911.html)
- [Spatial Computing Market - Precedence Research](https://www.precedenceresearch.com/spatial-computing-market)
- [How to Price AI Products - Aakash Gupta](https://www.news.aakashg.com/p/how-to-price-ai-products)
- [Product Hunt Launch Guide 2026](https://calmops.com/indie-hackers/product-hunt-launch-guide/)

---

## 6. Blueprint de Suporte ao Cliente (6. Customer Support Blueprint)

**Agente:** Support Responder

### Estrutura de níveis de suporte

| Atributo | Explorer (Grátis) | Builder (Pro) | Command (Enterprise) |
|-----------|-----------------|---------------|---------------------|
| SLA de primeira resposta | Melhor esforço (48h) | 4 horas (horário comercial) | 30 min (P1), 2h (P2) |
| SLA de resolução | 5 dias úteis | 24h (P1/P2), 72h (P3) | 4h (P1), 12h (P2) |
| Canais | Comunidade, base de conhecimento, assistente de IA | + chat ao vivo, e-mail, vídeo (2/mês) | + Slack dedicado, CSE nomeado, 24/7 |
| Escopo | Dúvidas gerais, documentação | Diagnóstico técnico, integrações | Integração completa, design sob medida, conformidade |

### Definições de prioridade

- **P1 Crítico:** orquestração fora do ar, risco de perda de dados, violação de segurança
- **P2 Alto:** recurso principal degradado, existe contorno
- **P3 Médio:** problemas não bloqueantes, falhas menores
- **P4 Baixo:** pedidos de recurso, problemas cosméticos

### O Nexus Guide: suporte no produto com IA

A decisão de design que mais se destaca: o agente de suporte vive como um nó visível **dentro do workspace espacial do usuário**. Ele tem contexto completo do layout do usuário, dos agentes ativos e dos erros recentes.

**Capacidades:**
- Perguntas e respostas em linguagem natural sobre recursos
- Diagnóstico de agentes em tempo real ("Por que o Agente X está lento?")
- Sugestões de configuração ("Sua topologia teria melhor desempenho como mesh")
- Passo a passo espacial guiado de troubleshooting
- Criação de ticket com anexo automático de contexto

**Autocorreção:**

| Cenário | Detecção | Correção automática |
|----------|-----------|-----------------|
| Loop infinito de agente | Pico de CPU/tokens | Matar e reiniciar com a última configuração boa |
| Queda de frames na renderização | FPS abaixo do limite | Reduzir fidelidade visual, sugerir fechar painéis |
| Expiração de credencial | Respostas 401 da API | Solicitar nova autenticação, pausar agentes com cuidado |
| Timeout de comunicação | Pico de latência | Redirecionar mensagens por caminho alternativo |

### Fluxo de onboarding

Onboarding adaptativo com base no perfil do usuário:

| Experiência com IA | Experiência espacial | Caminho |
|---------------|-------------------|------|
| Baixa | Baixa | Tour guiado completo (20 min) |
| Alta | Baixa | Foco no espacial (12 min) |
| Baixa | Alta | Foco nos agentes (12 min) |
| Alta | Alta | Setup expresso (5 min) |

Primeiro passo crítico: calibração espacial de 60 segundos (hand tracking, olhar, verificação de conforto) antes de qualquer interação com o produto.

**Marco de ativação** (o usuário está "onboarded" quando):
- Criou pelo menos um agente personalizado
- Conectou dois ou mais agentes em uma topologia
- Ancorou pelo menos um dashboard de monitoramento
- Voltou para uma terceira sessão

### Montagem do time

| Fase | Headcount | Papéis |
|-------|-----------|--------|
| Meses 0-6 | 4 | Head de CX, 2 Support Engineers, Technical Writer |
| Meses 6-12 | 8 | + 2 Support Engineers, CSE, Community Manager, Ops Analyst |
| Meses 12-24 | 16 | + 4 Engineers (24/7), Spatial Specialist, Integration Specialist, KB Manager, Engineering Manager |

### Comunidade: Discord primeiro

```
NEXUS SPATIAL DISCORD
  INFORMATION: #announcements, #changelog, #status
  SUPPORT: #help-getting-started, #help-agents, #help-spatial
  DISCUSSION: #general, #show-your-workspace, #feature-requests
  PLATFORMS: #visionos, #webxr, #api-and-sdk
  EVENTS: office-hours (weekly voice), community-demos (monthly)
  PRO MEMBERS: #pro-lounge, #beta-testing
  ENTERPRISE: per-customer private channels
```

**Programa de champions ("Nexus Navigators"):** 5-10 usuários avançados iniciais com badge de Navigator, Slack direto com o time de produto, nível Pro gratuito, acesso antecipado a recursos e um summit anual.

---

## 7. Direção de Pesquisa e Design de UX (7. UX Research & Design Direction)

**Agente:** UX Researcher

### Personas de usuário

**Maya Chen -- Engenheira de plataforma de IA (32, São Francisco)**
- Gerencia 15-30 workflows de agentes ativos, usa n8n + LangSmith
- Passa 40% do tempo depurando falhas de agentes por inspeção de logs
- Cética em relação à computação espacial: "Isso é realmente mais rápido ou só mais bonito?"
- Necessidade principal: reduzir o tempo médio de diagnóstico de 45 min para menos de 10

**David Okoro -- Gerente de produto técnico (38, Londres)**
- Revisa e aprova designs de workflow de agentes, apresenta para a diretoria
- Não consegue contribuir de forma significativa nas revisões de workflow porque as ferramentas exigem entendimento de código
- Necessidade principal: entender e comunicar arquiteturas de agentes sem ler código

**Dra. Amara Osei -- Cientista de pesquisa (45, Zurique)**
- Desenha workflows de pesquisa multiagente com comparações A/B
- Tem 12 variações do mesmo pipeline sem uma boa forma de comparar
- Necessidade principal: comparação lado a lado de pipelines variantes no espaço 3D

**Jordan Rivera -- Tecnólogo criativo (27, Austin)**
- Usuário diário de Vision Pro, constrói instalações de arte com IA
- Quer ferramentas que pareçam instrumentos, não dashboards
- Necessidade principal: construir workflows de agentes rapidamente, com feedback espacial imediato

### Descoberta principal: o debugging é o caso de uso matador

A sobreposição espacial de traces de execução sobre a estrutura do workflow resolve uma dor real e quantificada que nenhuma ferramenta 2D trata bem. Esse workflow deve receber o maior investimento de design e engenharia.

### Insight crítico de design

O espacial agrega valor em tarefas **estruturais** (posicionar, conectar, reorganizar nós), mas cria atrito em tarefas de **parâmetro** (entrada de texto, configuração). A interface deve misturar de forma fluida os modos espacial e 2D -- painéis 2D ancorados em posições espaciais.

### 7 princípios de design

1. **O espacial precisa justificar seu lugar** -- Se o 2D é mais claro, use 2D. Toda revisão deve perguntar: "Isso seria melhor na plano?"
2. **Reconhecível de relance antes de inspecionável** -- Informação crítica percebida em menos de 2 segundos via cor, tamanho, movimento, posição
3. **Mãos livres é o padrão** -- Olhar + voz cobrem todas as operações de leitura e navegação; as mãos adicionam precisão, mas não são obrigatórias
4. **Respeite a gravidade cognitiva** -- Estenda os modelos mentais 2D (fluxo da esquerda para a direita), não os substitua; o eixo z adiciona camadas
5. **Complexidade espacial progressiva** -- Novos usuários começam quase em 2D; as capacidades espaciais se revelam conforme a confiança cresce
6. **Metáforas físicas, capacidades digitais** -- Nós são "pegos" (físico), mas também duplicados e versionados (digital)
7. **O silêncio é um recurso** -- Sistemas saudáveis parecem calmos; cor e movimento sinalizam desvio do normal

### Paradigma de navegação: zoom semântico em 4 níveis

| Nível | O que você vê |
|-------|-------------|
| Visão de frota | Todos os workflows como formas abstratas, codificados por cor conforme o status |
| Visão de workflow | Grafo de nós com rótulos e conexões |
| Visão de nó | Configuração expandida, I/O recente, métricas de status |
| Visão de trace | Trace de execução completo com inspeção de dados |

### Resumo de UX competitivo

| Capacidade | n8n | Flowise | LangSmith | Langflow | Meta Nexus Spatial |
|-----------|-----|---------|-----------|----------|---------------------|
| Construção visual de workflow | A | B+ | N/A | A | A+ (espacial) |
| Debugging/tracing | C+ | C | A | B | A+ (sobreposição espacial) |
| Monitoramento | B | C | A | B | A (frota espacial) |
| Colaboração | D | D | C | D | A (copresença espacial) |
| Escalabilidade de workflows grandes | C | C | B | C | A (espaço 3D) |

### Requisitos de acessibilidade

- Toda interação alcançável por pelo menos duas modalidades
- Nenhuma informação transmitida apenas por cor
- Modo de alto contraste, modo de movimento reduzido, modo de achatamento de profundidade
- Compatibilidade com leitores de tela e descrições de elementos espaciais
- Avisos de duração de sessão a cada 20-30 minutos
- Todas as tarefas centrais completáveis sentado, com uma mão, dentro de um cone de movimento de 30 graus

### Plano de pesquisa (16 semanas)

| Fase | Semanas | Estudos |
|-------|-------|---------|
| Fundacional | 1-4 | Entrevistas de modelo mental (15-20 participantes), análise de tarefas competitivas |
| Validação de conceito | 5-8 | Testes de protótipo espacial Wizard-of-Oz, card sort 3D para arquitetura de informação |
| Testes de usabilidade | 9-14 | Experiência de primeiro uso (20 usuários), estudo de diário longitudinal de 4 semanas, testes de colaboração em pares |
| Auditoria de acessibilidade | 12-16 | Avaliação heurística por especialistas, testes com usuários com deficiências |

---

## 8. Plano de Execução do Projeto (8. Project Execution Plan)

**Agente:** Project Shepherd

### Cronograma: 35 semanas (9 de março -- 6 de novembro de 2026)

| Fase | Semanas | Duração | Objetivo |
|-------|-------|----------|------|
| Descoberta e pesquisa | S1-3 | 3 semanas | Validar viabilidade, definir escopo |
| Fundação | S4-9 | 6 semanas | Infraestrutura central, shells das duas plataformas, design system |
| Construção do MVP | S10-19 | 10 semanas | Centro de comando de agentes para usuário único com orquestração |
| Beta | S20-27 | 8 semanas | Colaboração, polimento, hardening, 50-100 usuários beta |
| Lançamento | S28-31 | 4 semanas | Lançamento na App Store + web, empurrão de marketing |
| Escala | S32-35+ | Contínuo | Marketplace de plugins, recursos avançados, crescimento |

### Marco crítico: semana 12 (29 de maio)

**Primeira execução de workflow de ponta a ponta.** Um usuário cria e executa um workflow de agentes com 3 nós em 3D. É o momento em que o produto prova sua proposta de valor central. Se isso atrasar, tudo a jusante se desloca.

### Seis primeiros sprints (65 tickets)

**Sprint 1 (9-20 de março):** auditoria do SDK do VisionOS, matriz de compatibilidade WebXR, viabilidade do engine de orquestração, entrevistas com stakeholders, protótipos descartáveis para as duas plataformas.

**Sprint 2 (23 de março - 3 de abril):** registros de decisão de arquitetura, fechamento de escopo do MVP com MoSCoW, PRD v1.0, pesquisa de padrões de UI espacial, definição do modelo de interação, kickoff do design system.

**Sprint 3 (6-17 de abril):** setup do monorepo, serviço de autenticação (OAuth2), schema do banco, API gateway, inicialização do projeto Xcode do VisionOS, inicialização do projeto WebXR, pipelines de CI/CD.

**Sprint 4 (20 de abril - 1 de maio):** servidor WebSocket + SDKs de cliente, gestão de janelas espaciais, biblioteca de componentes 3D, camada de entrada por hand tracking, CRUD de times, testes de integração.

**Sprint 5 (4-15 de maio):** núcleo do engine de orquestração (Rust), máquina de estados de agentes, renderizadores de grafo de nós (as duas plataformas), interface de plugins v0, plugin de provedor OpenAI.

**Sprint 6 (18-29 de maio):** persistência + versionamento de workflows, execução de DAG, visualização de execução em tempo real, plugin de provedor Anthropic, integração de eye tracking, áudio espacial.

### Alocação de time

5 squads atuando ao longo das fases:

| Squad | Membros centrais | Fases ativas |
|-------|-------------|---------------|
| Arquitetura central | Backend Architect, XR Interface Architect, Senior Dev, VisionOS Engineer | Descoberta até MVP |
| Experiência espacial | XR Immersive Dev, XR Cockpit Specialist, Metal Engineer, UX Architect, UI Designer | Fundação até Beta |
| Orquestração | AI Engineer, Backend Architect, Senior Dev, API Tester | MVP até Beta |
| Entrega de plataforma | Frontend Dev, Mobile App Builder, VisionOS Engineer, DevOps | MVP até Lançamento |
| Lançamento | Growth Hacker, Content Creator, App Store Optimizer, Visual Storyteller, Brand Guardian | Beta até Escala |

### 5 principais riscos

| Risco | Probabilidade | Impacto | Mitigação |
|------|------------|--------|------------|
| Apple rejeita o app VisionOS | Média | Crítico | Acionar o Apple Developer Relations na Semana 4, pré-revisão até a Semana 20 |
| Fragmentação de navegadores no WebXR | Alta | Alto | Matriz de suporte de navegadores na Semana 1, testes cross-browser automatizados |
| Conflitos de sincronização multiusuário | Média | Alto | Sincronização baseada em CRDT (Yjs) desde o início, protótipo na Fundação |
| Orquestração não escala | Média | Crítico | Escala horizontal desde o primeiro dia, teste de carga em 10x até a Semana 22 |
| Desempenho do RealityKit para 100+ nós | Média | Alto | Profiling cedo, implementar LOD culling, renderização instanciada |

### Orçamento: US$ 121.500 -- US$ 155.500 (sem pessoal)

| Categoria | Custo estimado |
|----------|---------------|
| Infraestrutura de nuvem (35 semanas) | US$ 35.000 - 45.000 |
| Hardware (3 Vision Pro, 2 Quest 3, Mac Studio) | US$ 17.500 |
| Licenças e serviços | US$ 15.000 - 20.000 |
| Serviços externos (jurídico, segurança, PR) | US$ 30.000 - 45.000 |
| Custos de API de IA (dev/teste) | US$ 8.000 |
| Contingência (15%) | US$ 16.000 - 20.000 |

---

## 9. Arquitetura de Interface Espacial (9. Spatial Interface Architecture)

**Agente:** XR Interface Architect

### O Teatro de Comando

O workspace é organizado como um teatro curvo ao redor do usuário:

```
                        OVERVIEW CANOPY
                     (pipeline topology)
                    ~~~~~~~~~~~~~~~~~~~~~~~~
                   /                        \
                  /     FOCUS ARC (120 deg)   \
                 /    primary node graph work   \
                /________________________________\
               |                                  |
    LEFT       |        USER POSITION             |       RIGHT
    UTILITY    |        (origin 0,0,0)            |       UTILITY
    RAIL       |                                  |       RAIL
               |__________________________________|
                \                                /
                 \      SHELF (below sightline) /
                  \   agent status, quick tools/
                   \_________________________ /
```

- **Focus Arc** (120 graus, 1,2-2,0m): workspace principal do grafo de nós
- **Overview Canopy** (acima, 2,5-4,0m): topologia em miniatura do pipeline + heatmap de saúde
- **Utility Rails** (flancos esquerdo/direito): biblioteca de agentes, monitoramento, logs
- **Shelf** (abaixo da linha de visão, 0,8-1,0m): executar/parar, desfazer/refazer, ferramentas rápidas

### Sistema de profundidade em três camadas

| Camada | Profundidade | Conteúdo | Opacidade |
|-------|-------|---------|---------|
| Primeiro plano | 0,8 - 1,2m | Painéis ativos, inspetores, modais | 100% |
| Plano médio | 1,2 - 2,5m | Grafo de nós, conexões, workspace | 100% |
| Fundo | 2,5 - 5,0m | Mapa de visão geral, status ambiente | 40-70% |

### Grafo de nós em 3D

**Os dados fluem na direção do usuário.** Os nós se organizam ao longo do eixo z pela ordem de execução:

```
USER (here)
  z=0.0m   [Output Nodes]     -- Results
  z=0.3m   [Transform Nodes]  -- Processors
  z=0.6m   [Agent Nodes]      -- LLM calls
  z=0.9m   [Retrieval Nodes]  -- RAG, APIs
  z=1.2m   [Input Nodes]      -- Triggers
```

Ramos paralelos se espalham horizontalmente (eixo x). Ramos condicionais se espalham verticalmente (eixo y).

**Representação dos nós (3 LODs):**
- **LOD-0** (em repouso, >1,5m): retângulo de vidro fosco de 12x8cm com ícone de tipo, nome e brilho de status
- **LOD-1** (hover, 400ms de olhar): expande para 14x10cm, revela portas e info da última execução
- **LOD-2** (selecionado): desliza para o primeiro plano, expande para um painel de detalhe de 30x40cm com edição de configuração ao vivo

**Conexões como tubos luminosos:**
- 4mm de diâmetro em repouso, 8mm ao transportar dados
- Codificadas por tipo de dado (branco=texto, ciano=estruturado, magenta=imagens, âmbar=áudio, verde=chamadas de ferramenta)
- Partículas animadas mostram direção e velocidade do fluxo
- Agrupamento automático quando mais de 3 correm em paralelo entre as mesmas camadas

### 7 estados de agente

| Estado | Brilho da borda | Interior | Som | Partículas |
|-------|-----------|----------|-------|-----------|
| Ocioso | Verde constante, baixo | Vidro fosco estático | Nenhum | Nenhuma |
| Na fila | Âmbar pulsante, 1Hz | Rotação tênue | Nenhum | Deriva lenta na entrada |
| Executando | Azul constante, médio | Cintilância animada | Zumbido espacial suave | Fluxo rápido nas conexões |
| Em streaming | Azul + fluxo de saída | Cintilância + fragmentos de texto | Zumbido | Fragmentos de texto fluindo para frente |
| Concluído | Flash branco, depois verde | Estático | Som de conclusão | Nenhuma |
| Erro | Vermelho pulsante, 2Hz | Tonalidade vermelha | Tom de alerta (uma vez) | Nenhuma |
| Pausado | Âmbar constante | Freeze-frame + ícone de pausa | Nenhum | Congeladas no lugar |

### Modelo de interação

| Ação | VisionOS | Controles WebXR | Voz |
|--------|----------|-------------------|-------|
| Selecionar nó | Olhar + pinça | Raio de apontar + gatilho | "Select [name]" |
| Mover nó | Pinça + arrastar | Grip + mover | -- |
| Conectar portas | Pinça na porta + arrastar | Gatilho na porta + arrastar | "Connect [A] to [B]" |
| Deslocar workspace | Arrastar com as duas mãos | Thumbstick | "Pan left/right" |
| Zoom | Afastar/aproximar com as duas mãos | Thumbstick para frente/trás | "Zoom in/out" |
| Inspecionar nó | Pinça + puxar na direção do corpo | Gatilho duplo | "Inspect [name]" |
| Executar pipeline | Toque no botão da Shelf | Botão de gatilho | "Run pipeline" |
| Desfazer | Toque duplo com dois dedos | Botão B | "Undo" |

### Presença de colaboração

Cada colaborador é representado por:
- **Proxy de cabeça:** esfera translúcida com imagem de perfil, que gira conforme a orientação da cabeça
- **Proxies de mão:** modelos de mão fantasma mostrando os estados de pinça/agarrar
- **Cone de olhar:** cone sutil de 10 graus mostrando para onde a pessoa olha
- **Rótulo de nome:** renderizado como billboard, mostra a ação atual ("editing Node X")

**Resolução de conflito:** o primeiro editor recebe o bloqueio de escrita; o segundo vê "locked by [name]" com a opção de pedir acesso ou duplicar o nó.

### Layout adaptativo

| Ambiente | Escala do nó | Máximo de nós em LOD-2 | Distribuição em Z do grafo |
|-------------|-----------|-----------------|----------------|
| Janela VisionOS | 4x3cm | 5 | 0,05m/camada |
| VisionOS imersivo | 12x8cm | 15 | 0,3m/camada |
| WebXR desktop | 120x80px | 8 (sobreposições) | Projeção em perspectiva |
| WebXR imersivo | 12x8cm | 12 | 0,3m/camada |

### Coreografia de transições

Todas as transições servem à orientação. Máximo de 600ms para transições principais, 200ms para menores, 0ms para seleção.

| Transição | Duração | Movimento principal |
|-----------|----------|------------|
| Visão geral para foco | 600ms | Câmera desliza até o alvo, outras regiões esmaecem para 30% |
| Foco para detalhe | 500ms | Nó desliza para frente, expande, conexões se destacam |
| Detalhe para visão geral | 600ms | Painel recolhe, nó recua, topologia completa fica visível |
| Troca de zona | 500ms | O atual desliza lateralmente para fora, o novo para dentro |
| Janela para imersivo | 1000ms | Bordas se dissolvem, nós expandem para posições espaciais completas |

### Medidas de conforto

- Nenhum movimento iniciado pela câmera sem ação do usuário
- Horizonte estável (o plano horizontal nunca inclina)
- Interação principal dentro de 0,8-2,5m, +/-15 graus da linha dos olhos
- Alerta de descanso após 45 minutos (mudança na iluminação ambiente, não modal)
- Vinheta periférica durante movimento rápido
- Todos os controles de uso frequente acessíveis com os braços ao lado do corpo (apenas pulsos/dedos)

---

## 10. Síntese Entre Agentes (10. Cross-Agent Synthesis)

### Pontos de concordância entre os 8 agentes

1. **2D primeiro, espacial depois.** Cada agente chegou a essa conclusão de forma independente. Construa primeiro um ótimo dashboard web, depois adicione capacidades espaciais de forma progressiva.

2. **O debugging é o caso de uso matador.** O Product Researcher, o UX Researcher e o XR Interface Architect convergiram nisso: a sobreposição espacial de traces de execução sobre a estrutura do workflow é onde o 3D genuinamente vence o 2D.

3. **WebXR em vez de VisionOS para alcance inicial.** A base instalada de ~1 milhão de Vision Pro não sustenta um negócio. O WebXR no navegador é o desbloqueio de distribuição.

4. **O cenário de colaboração "war room".** Vários agentes destacaram a resposta colaborativa a incidentes como a proposta de valor espacial mais forte -- times entrando em um espaço 3D compartilhado para depurar juntos um pipeline com falha.

5. **A revelação progressiva é essencial.** UX Research, Spatial UI e Support enfatizaram que a complexidade espacial deve ser revelada gradualmente, nunca despejada em um usuário de primeira vez.

6. **A voz como acelerador do usuário avançado.** Tanto o UX Researcher quanto o XR Interface Architect identificaram os comandos de voz como a "linha de comando da computação espacial" -- essenciais para acessibilidade e eficiência de especialistas.

### Tensões principais a resolver

| Tensão | Posição A | Posição B | Resolução necessária |
|---------|-----------|-----------|-------------------|
| **Preços** | Growth Hacker: US$ 29-59/usuário/mês | Trend Researcher: US$ 99-249/usuário/mês | Teste A/B no beta |
| **Prioridade do VisionOS** | Arquitetura: Fase 3 (Semana 13+) | Spatial UI: especificação completa pronta | Construir WebXR primeiro, VisionOS quando validado |
| **Linguagem de orquestração** | Arquitetura: Rust | Plano de projeto: não especificado | Rust está correto para execução de DAG crítica em desempenho |
| **Escopo do MVP** | Arquitetura: apenas 2D na Fase 1 | Marca: liderar com o espacial | 2D primeiro, mas garantir o espacial em toda demo |
| **Plataforma de comunidade** | Suporte: Discord primeiro | Marketing: Discord + código aberto | Ambas -- Discord para comunidade, GitHub para engajamento de desenvolvedores |

### O que este exercício demonstra

Este documento de descoberta foi produzido por 8 agentes especializados rodando em paralelo, cada um trazendo expertise profunda de domínio para um objetivo compartilhado. Os agentes chegaram de forma independente a conclusões consistentes, ao mesmo tempo que revelaram insights específicos de domínio que seriam difíceis de produzir para qualquer generalista isolado:

- O **Product Trend Researcher** encontrou os dados sóbrios de vendas do Vision Pro que reenquadraram toda a estratégia
- O **Backend Architect** desenhou um engine de orquestração em Rust que nenhum time focado em marketing teria considerado
- O **Brand Guardian** criou uma categoria ("SpatialAIOps") em vez de competir em uma existente
- O **UX Researcher** identificou que a computação espacial cria atrito em tarefas de parâmetro -- uma descoberta contraintuitiva
- O **XR Interface Architect** desenhou a topologia "os dados fluem na sua direção", que mapeia a cognição espacial natural
- O **Project Shepherd** identificou os três papéis gargalo críticos que poderiam descarrilar todo o cronograma
- O **Growth Hacker** desenhou loops virais específicos para a compartilhabilidade inerente da computação espacial
- O **Support Responder** transformou as capacidades de IA do próprio produto em um diferencial de suporte

O resultado é um plano de produto abrangente e multifuncional que poderia servir de base para desenvolvimento real -- produzido em uma única sessão por uma agência de agentes de IA trabalhando em conjunto.
