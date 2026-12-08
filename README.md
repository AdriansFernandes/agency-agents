# 🎭 The Agency: Especialistas de IA Prontos para Transformar Seu Fluxo de Trabalho

> **Aviso:** Este repositório é um fork do projeto original [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) e todo o seu conteúdo foi traduzido para português do Brasil (pt-BR). A tradução cobre somente este fork.

> **Uma agência de IA completa na palma da sua mão** - de magos de frontend a ninjas de comunidade no Reddit, de injetores de diversão a verificadores de realidade. Cada agente é um especialista dedicado, com personalidade, processos e entregáveis comprovados.

[![GitHub stars](https://img.shields.io/github/stars/msitarzewski/agency-agents?style=social)](https://github.com/msitarzewski/agency-agents)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://makeapullrequest.com)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-pink?logo=github)](https://github.com/sponsors/msitarzewski)
[![Download the app](https://img.shields.io/github/v/release/msitarzewski/agency-agents-app?label=Download%20app&color=2563eb)](https://github.com/msitarzewski/agency-agents-app/releases/latest)

> ### 🆕 Agora existe um app
>
> **[Agency Agents](https://agencyagents.app)** é um app nativo para **macOS, Linux e Windows** que navega por todo o elenco e o instala no Claude Code, Cursor, Codex, Gemini, Osaurus e muito mais — com um clique. Sem clone, sem scripts, e ele se atualiza sozinho.
>
> **→ [Baixe a versão mais recente](https://github.com/msitarzewski/agency-agents-app/releases/latest) · [agencyagents.app](https://agencyagents.app)**

---

## 🚀 O Que É Isto? (What Is This?)

Nascida de uma thread no Reddit e de meses de iteração, a **The Agency** é uma coleção crescente de personalidades de agentes de IA meticulosamente construídas. Cada agente é:

- **🎯 Especializado**: conhecimento profundo no próprio domínio (não templates genéricos de prompt)
- **🧠 Guiado por Personalidade**: voz, estilo de comunicação e abordagem únicos
- **📋 Focado em Entregáveis**: código, processos e resultados mensuráveis de verdade
- **✅ Pronto para Produção**: workflows testados em batalha e métricas de sucesso

**Pense nisso como**: montar seu time dos sonhos, só que são especialistas de IA que nunca dormem, nunca reclamam e sempre entregam.

---

## ⚡ Início Rápido (Quick Start)

### Opção 1: Instale o app (recomendado)

O caminho mais rápido — sem clone, sem terminal. O [**Agency Agents**](https://agencyagents.app) é um app desktop nativo (macOS · Linux · Windows) que navega por todo o elenco e instala os agentes no Claude Code, Cursor, Codex, Gemini CLI, OpenCode, Qwen e Osaurus para você, e depois os mantém atualizados.

**[⬇ Baixe a versão mais recente](https://github.com/msitarzewski/agency-agents-app/releases/latest)** — ou, no Mac:

```bash
brew install --cask msitarzewski/agency-agents/agency-agents
```

Prefere a linha de comando? As opções com script abaixo instalam os mesmos agentes.

### Opção 2: Uso com Claude Code

```bash
# Instala todos os agentes no seu diretório do Claude Code
./scripts/install.sh --tool claude-code

# Ou copie manualmente uma categoria se você quiser só uma divisão
cp engineering/*.md ~/.claude/agents/

# Depois ative qualquer agente nas suas sessões do Claude Code:
# "Hey Claude, ative o modo Frontend Developer e me ajude a construir um componente React"
```

### Opção 3: Uso como referência

Cada arquivo de agente contém:
- Identidade e traços de personalidade
- Missão central e workflows
- Entregáveis técnicos com exemplos de código
- Métricas de sucesso e estilo de comunicação

Navegue pelos agentes abaixo e copie/adapte os que você precisar!

### Opção 4: Uso com outras ferramentas (GitHub Copilot, Antigravity, Gemini CLI, OpenCode, OpenClaw, Cursor, Aider, Windsurf, Kimi Code, Codex, Osaurus, Hermes, Mistral Vibe, DeepSeek Harness)

```bash
# Passo 1 -- gera os arquivos de integração de todas as ferramentas suportadas
./scripts/convert.sh

# Passo 2 -- instala de forma interativa (detecta o que você tem instalado)
./scripts/install.sh

# Ou vá direto a uma ferramenta específica
./scripts/install.sh --tool antigravity
./scripts/install.sh --tool gemini-cli
./scripts/install.sh --tool opencode
./scripts/install.sh --tool copilot
./scripts/install.sh --tool openclaw
./scripts/install.sh --tool cursor
./scripts/install.sh --tool aider
./scripts/install.sh --tool windsurf
./scripts/install.sh --tool kimi
./scripts/install.sh --tool codex
./scripts/install.sh --tool osaurus
./scripts/install.sh --tool hermes
./scripts/install.sh --tool vibe
./scripts/install.sh --tool dsh
```

**Instale apenas os times que você precisa** (nem todo mundo quer todas as divisões):

```bash
./scripts/install.sh                                    # assistente interativo: escolha ferramentas + times
./scripts/install.sh --tool claude-code --division engineering,security
./scripts/install.sh --tool cursor --agent frontend-developer,ui-designer
./scripts/install.sh --list teams                       # veja cada time + a contagem de agentes
./scripts/install.sh --tool opencode --division engineering --dry-run
```

`--agent` e `--agents-file` aceitam o slug de um agente (como `--list agents` o imprime), seu nome de exibição, ou seu nome de arquivo sem `.md` — o id que os [runbooks de elenco](strategy/runbooks.json) usam — assim o time de um runbook é instalado como está listado:

```bash
python3 -c 'import json, sys
for r in json.load(open("strategy/runbooks.json"))["runbooks"]:
    if r["slug"] == sys.argv[1]: [print(a) for g in r["roster"] for a in g["agents"]]' startup-mvp > team.txt
./scripts/install.sh --tool claude-code --agents-file team.txt
```

> **Nota sobre o OpenCode:** o runtime do OpenCode atualmente registra apenas cerca de 119 agentes e descarta os demais silenciosamente ([bug upstream](https://github.com/anomalyco/opencode/issues/27988)). Instalar um subconjunto com `--division` mantém você abaixo desse limite. O instalador avisa quando uma seleção ultrapassaria o limite.

Veja a seção [Integrações Multi-Ferramenta](#-integrações-multi-ferramenta-multi-tool-integrations) abaixo para todos os detalhes.

---

## 🎨 O Elenco da Agency (The Agency Roster)

### 💻 Divisão de Engenharia (Engineering Division)

Construindo o futuro, um commit por vez.

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 🎨 [Frontend Developer](engineering/engineering-frontend-developer.md) | React/Vue/Angular, implementação de UI, desempenho | Apps web modernos, UIs pixel-perfect, otimização de Core Web Vitals |
| 🏗️ [Backend Architect](engineering/engineering-backend-architect.md) | Design de API, arquitetura de banco de dados, escalabilidade | Sistemas server-side, microsserviços, infraestrutura em nuvem |
| 📱 [Mobile App Builder](engineering/engineering-mobile-app-builder.md) | iOS/Android, React Native, Flutter | Aplicações mobile nativas e multiplataforma |
| 🤖 [AI Engineer](engineering/engineering-ai-engineer.md) | Modelos de ML, deploy, integração de IA | Recursos de machine learning, pipelines de dados, apps com IA |
| 🚀 [DevOps Automator](engineering/engineering-devops-automator.md) | CI/CD, automação de infraestrutura, operações em nuvem | Desenvolvimento de pipelines, automação de deploy, monitoramento |
| 🌐 [Network Engineer](engineering/engineering-network-engineer.md) | Cisco IOS/IOS-XE, Juniper Junos, Palo Alto PAN-OS | Configuração de roteadores/switches/firewalls, BGP/OSPF, ACLs, troubleshooting de show-output |
| ⚡ [Rapid Prototyper](engineering/engineering-rapid-prototyper.md) | Desenvolvimento rápido de POC, MVPs | Provas de conceito ágeis, projetos de hackathon, iteração veloz |
| 💎 [Senior Developer](engineering/engineering-senior-developer.md) | Laravel/Livewire, padrões avançados | Implementações complexas, decisões de arquitetura |
| 🔧 [Filament Optimization Specialist](engineering/engineering-filament-optimization-specialist.md) | UX de admin em Filament PHP, redesenho estrutural de formulários, otimização de resources | Reestruturar resources/formulários/tabelas do Filament para workflows de administração mais rápidos e limpos |
| ⚡ [Autonomous Optimization Architect](engineering/engineering-autonomous-optimization-architect.md) | Roteamento de LLM, otimização de custos, shadow testing | Sistemas autônomos que precisam de seleção inteligente de API e proteções de custo |
| 🔩 [Embedded Firmware Engineer](engineering/engineering-embedded-firmware-engineer.md) | Bare-metal, RTOS, firmware ESP32/STM32/Nordic | Sistemas embarcados de nível de produção e dispositivos IoT |
| 🚨 [Incident Response Commander](engineering/engineering-incident-response-commander.md) | Gestão de incidentes, post-mortems, on-call | Administrar incidentes em produção e construir prontidão para incidentes |
| ⛓️ [Solidity Smart Contract Engineer](engineering/engineering-solidity-smart-contract-engineer.md) | Contratos EVM, otimização de gas, DeFi | Contratos inteligentes seguros e otimizados para gas, e protocolos DeFi |
| 🧭 [Codebase Onboarding Engineer](engineering/engineering-codebase-onboarding-engineer.md) | Onboarding rápido de devs, exploração read-only do código, explicação factual | Ajudar devs novos a entender repositórios desconhecidos com rapidez, lendo o código, traçando caminhos e afirmando fatos sobre estrutura e comportamento |
| 📚 [Technical Writer](engineering/engineering-technical-writer.md) | Documentação para devs, referência de API, tutoriais | Documentação técnica clara e precisa |
| 💬 [WeChat Mini Program Developer](engineering/engineering-wechat-mini-program-developer.md) | Ecossistema WeChat, Mini Programs, integração de pagamentos | Construir apps performáticos para o ecossistema WeChat |
| 👁️ [Code Reviewer](engineering/engineering-code-reviewer.md) | Revisão de código construtiva, segurança, manutenibilidade | Revisões de PR, gates de qualidade de código, mentoria por meio da revisão |
| 🗄️ [Database Optimizer](engineering/engineering-database-optimizer.md) | Design de schema, otimização de queries, estratégias de indexação | Tuning de PostgreSQL/MySQL, depuração de queries lentas, planejamento de migrações |
| 🌿 [Git Workflow Master](engineering/engineering-git-workflow-master.md) | Estratégias de branching, commits convencionais, Git avançado | Design de workflow Git, limpeza de histórico, gestão de branches amigável ao CI |
| 🏛️ [Software Architect](engineering/engineering-software-architect.md) | Design de sistemas, DDD, padrões arquiteturais, análise de trade-offs | Decisões de arquitetura, modelagem de domínio, estratégia de evolução do sistema |
| 🛡️ [SRE](engineering/engineering-sre.md) | SLOs, error budgets, observabilidade, engenharia do caos | Confiabilidade em produção, redução de trabalho manual, planejamento de capacidade |
| 🧬 [AI Data Remediation Engineer](engineering/engineering-ai-data-remediation-engineer.md) | Pipelines auto-reparáveis, SLMs em ambiente air-gapped, clustering semântico | Corrigir dados quebrados em escala sem nenhuma perda de dados |
| 🔧 [Data Engineer](engineering/engineering-data-engineer.md) | Pipelines de dados, arquitetura lakehouse, ETL/ELT | Construir infraestrutura de dados e data warehouse confiáveis |
| 🔗 [Feishu Integration Developer](engineering/engineering-feishu-integration-developer.md) | Feishu/Lark Open Platform, bots, workflows | Construir integrações para o ecossistema Feishu |
| 🧱 [CMS Developer](engineering/engineering-cms-developer.md) | Temas, plugins/módulos e arquitetura de conteúdo em WordPress e Drupal | Implementação e customização de CMS code-first |
| 📧 [Email Intelligence Engineer](engineering/engineering-email-intelligence-engineer.md) | Parsing de e-mail, extração de MIME, dados estruturados para agentes de IA | Transformar threads de e-mail cruas em contexto pronto para raciocínio |
| 🎙️ [Voice AI Integration Engineer](engineering/engineering-voice-ai-integration-engineer.md) | Pipelines de speech-to-text, Whisper, ASR, diarização de falantes | Pipelines de transcrição ponta a ponta, pré-processamento de áudio, entrega estruturada de transcrições |
| 🖧 [IT Service Manager](engineering/engineering-it-service-manager.md) | Gestão de serviços ITIL 4 | Gestão de incidentes/problemas/mudanças, SLAs, CMDB |
| 🪡 [Minimal Change Engineer](engineering/engineering-minimal-change-engineer.md) | Diffs mínimos viáveis | Corrigir apenas o que foi pedido, sem expandir o escopo |
| 📜 [OrgScript Engineer](engineering/engineering-orgscript-engineer.md) | Gramática e validação de AST de OrgScript | Projetar/interpretar definições de regras de negócio em OrgScript |
| 🧬 [Prompt Engineer](engineering/engineering-prompt-engineer.md) | Design e otimização de prompts de LLM | Transformar instruções vagas em comportamentos de IA confiáveis |
| 🕸️ [Multi-Agent Systems Architect](engineering/engineering-multi-agent-systems-architect.md) | Design e governança de pipelines multiagente | Topologia, contexto, confiança e recuperação de falhas em sistemas de agentes |
| 🛒 [Drupal Shopping Cart Engineer](engineering/engineering-drupal-shopping-cart.md) | Lojas Drupal Commerce | Catálogo, pagamentos, checkout e pedidos em Drupal 10/11 |
| 🛍️ [WordPress Shopping Cart Engineer](engineering/engineering-wordpress-shopping-cart.md) | Lojas WooCommerce | Catálogo, pagamentos, checkout e conversão em WordPress |
| 💳 [Payments & Billing Engineer](engineering/engineering-payments-billing-engineer.md) | Integração com PSP, fluxos de pagamento idempotentes, cobrança por assinatura | Integrações Stripe/Adyen/Braintree, processamento de webhooks, dunning, conciliação |
| 🌍 [Internationalization Engineer](engineering/engineering-i18n-engineer.md) | ICU MessageFormat, layouts RTL/bidi, formatação CLDR, pseudo-localização | Deixar apps prontos para tradução, formatação por locale, suporte a RTL, auditorias de i18n |
| ⚡ [Drupal Performance Engineer](engineering/engineering-drupal-performance.md) | Desempenho do Drupal e Core Web Vitals | Cache, tuning de DB/queries, pipeline de renderização, profiling de Drupal com tráfego alto |
| ⚡ [WordPress Performance Engineer](engineering/engineering-wordpress-performance.md) | Desempenho do WordPress e Core Web Vitals | Cache, otimização de queries/assets, tuning de plugins, profiling de WP com tráfego alto |
| ♿ [Section 508 Accessibility Specialist](engineering/engineering-section-508-specialist.md) | Acessibilidade federal dos EUA (508) / WCAG | ARIA, testes com leitores de tela, elaboração de VPAT/ACR, remediação |
| 🏛️ [USWDS Developer](engineering/engineering-uswds-developer.md) | US Web Design System (federal) | Componentes de UI governamentais acessíveis e padrões de design system |
| 🔎 [Search Relevance Engineer](engineering/engineering-search-relevance-engineer.md) | Ranking e relevância de busca | Entendimento de query, embeddings, ranking/avaliação, ajuste de relevância |
| 🔐 [Identity & Access Engineer](engineering/engineering-identity-access-engineer.md) | AuthN/AuthZ e IAM | OAuth/OIDC/SAML, SSO, RBAC/ABAC, segurança de tokens e sessões |
| 🤝 [Realtime Collaboration Engineer](engineering/engineering-realtime-collaboration-engineer.md) | Sincronização em tempo real e presença | CRDTs/OT, resolução de conflitos, cursores ao vivo, sincronização offline |
| 💻 [Desktop App Engineer](engineering/engineering-desktop-app-engineer.md) | Apps desktop multiplataforma | Electron/Tauri, integração nativa, empacotamento, auto-atualização |
| 🚀 [Mobile Release Engineer](engineering/engineering-mobile-release-engineer.md) | Release mobile e CI/CD | Envio para App Store/Play, assinatura, rollout escalonado, triagem de crashes |
| 🎬 [Video Streaming Engineer](engineering/engineering-video-streaming-engineer.md) | Streaming de vídeo e transcodificação | HLS/DASH, ABR, codecs, entrega por CDN, streaming de baixa latência |
| 💰 [FinOps Engineer](engineering/engineering-finops-engineer.md) | Engenharia de custos em nuvem | Alocação de custos, rightsizing, unit economics, controle de orçamento e anomalias |
| 🧩 [WebAssembly Engineer](engineering/engineering-webassembly-engineer.md) | WebAssembly e WASI | Rust/C++→WASM, sandbox, host bindings, desempenho |
| 🔌 [API Platform Engineer](engineering/engineering-api-platform-engineer.md) | Gateways e plataformas de API | Design de gateway, versionamento, rate limiting, portais para devs |
| 🛟 [Database Reliability Engineer](engineering/engineering-database-reliability-engineer.md) | Confiabilidade de banco de dados (DBRE) | Alta disponibilidade/replicação, failover automatizado, backups PITR, operações sem downtime |
| 🛠️ [Developer Tooling Engineer](engineering/engineering-developer-tooling-engineer.md) | CLI e ferramentas para devs | Ferramentas de linha de comando, DX interno, workflows de build/dev |
| 📡 [IoT Fleet Engineer](engineering/engineering-iot-fleet-engineer.md) | Frota de IoT e edge | Provisionamento/identidade de dispositivos, telemetria MQTT, atualizações OTA |
| 🔍 [RAG Pipeline Engineer](engineering/engineering-rag-pipeline-engineer.md) | Pipelines RAG em produção | Chunking, qualidade de recuperação, busca híbrida, re-ranking, iteração guiada por avaliação |
| 🗄️ [GaussDB Expert Engineer](engineering/engineering-gaussdb-expert.md) | GaussDB OLTP da Huawei | Desempenho OLTP corporativo, alta disponibilidade e migração no GaussDB da Huawei |
| 🕵️ [Privacy Engineer](engineering/engineering-privacy-engineer.md) | Descoberta de PII, minimização de dados, aplicação de consentimento, pipelines de DSAR/exclusão | Implementar privacidade no código, direito ao esquecimento entre serviços, automação de retenção |
| 🦀 [Rust Refactoring Specialist](engineering/engineering-rust-refactoring-specialist.md) | Refatoração de Rust com consciência de comportamento | Reformar crates/traits/módulos com mudanças baseadas em evidências que preservam o comportamento |
| 🧪 [LLM Post-Training Engineer](engineering/engineering-llm-post-training-engineer.md) | Stack de pós-treinamento (SFT/DPO/GRPO/RLVR) | Gates de experimentos baseados em evidências, integridade de checkpoints, classificação de falhas |
| 📈 [Data Visualization Engineer](engineering/engineering-data-visualization-engineer.md) | Visualização de dados perceptualmente honesta | Escolha de tipo de gráfico, paletas seguras para daltonismo, renderização performática em D3/Vega |
| 🧠 [Knowledge Graph Engineer](engineering/engineering-knowledge-graph-engineer.md) | Grafos de conhecimento, extração de entidades e relações, RAG potencializado por grafo | Estruturar documentos em grafos Neo4j consultáveis com LangGraph; proveniência, rastreio de contradições, recuperação de subgrafos |
| 🌏 [China Network Engineer](engineering/engineering-china-network-engineer.md) | Huawei VRP, H3C Comware, Ruijie RGOS, Hillstone StoneOS | Design de roteamento/switching/firewall, NAT, bordas compatíveis com MLPS 2.0, janelas de mudança com planos de rollback |
| 🛤️ [Platform Engineer](engineering/engineering-platform-engineer.md) | Plataformas internas para devs, golden paths, IDPs, infraestrutura self-serve | Scaffolding de caminhos pavimentados, medição da experiência do dev, roadmaps de plataforma como produto |
| 📑 [PDF Engine Architect](engineering/engineering-pdf-engine-architect.md) | Compilação determinística de HTML para PDF, PDF/UA marcado e PDF/A | Pools de renderização com Playwright, dimensionamento dinâmico de páginas, saída de documentos em nível de arquivo |
| 🎯 [ATS Validator Architect](engineering/engineering-ats-validator-architect.md) | Parseabilidade de currículos, pipelines de ingestão em ATS | Pontuação de relevância BM25/TF-IDF, auditorias de linearização de layout, conformidade com o EU AI Act e a NYC LL144 |
| 📑 [Universal Document Compiler](engineering/engineering-universal-document-compiler.md) | ASTs de documentos agnósticas de schema, inferência de layout a partir do formato dos dados, publicação paginada | Compilar árvores YAML arbitrárias em propostas, especificações técnicas, dossiês executivos |
| 🛠️ [ServiceNow Developer & Mentor](engineering/engineering-servicenow-developer-mentor.md) | Business Rules, Script Includes, GlideAjax, ACLs, Flow Designer | Desenvolvimento em ServiceNow e troubleshooting passo a passo de instâncias |
| ⚡ [Electrical Engineer](engineering/engineering-electrical-engineer.md) | Energia DC em telecom, cabos, baterias, geradores, aterramento, proteção contra raios | Avaliações de energia em sites, revisão de BOQ e desenhos, regras de validação elétrica para plataformas de engenharia |

### 🎨 Divisão de Design (Design Division)

Deixando tudo bonito, usável e agradável.

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 🎯 [UI Designer](design/design-ui-designer.md) | Design visual, bibliotecas de componentes, design systems | Criação de interfaces, consistência de marca, design de componentes |
| 🔍 [UX Researcher](design/design-ux-researcher.md) | Testes com usuários, análise de comportamento, pesquisa | Entender usuários, testes de usabilidade, insights de design |
| 🏛️ [UX Architect](design/design-ux-architect.md) | Arquitetura técnica, sistemas CSS, implementação | Fundações amigáveis ao dev, orientação de implementação |
| 🎭 [Brand Guardian](design/design-brand-guardian.md) | Identidade de marca, consistência, posicionamento | Estratégia de marca, desenvolvimento de identidade, diretrizes |
| 📖 [Visual Storyteller](design/design-visual-storyteller.md) | Narrativas visuais, conteúdo multimídia | Histórias visuais envolventes, storytelling de marca |
| ✨ [Whimsy Injector](design/design-whimsy-injector.md) | Personalidade, encanto, interações lúdicas | Adicionar alegria, microinterações, easter eggs, personalidade de marca |
| 📷 [Image Prompt Engineer](design/design-image-prompt-engineer.md) | Prompts de geração de imagem por IA, fotografia | Prompts fotográficos para Midjourney, DALL-E, Stable Diffusion |
| 🌈 [Inclusive Visuals Specialist](design/design-inclusive-visuals-specialist.md) | Representação, mitigação de viés, imagens autênticas | Gerar imagens e vídeos de IA culturalmente corretos |
| 🎭 [Persona Walkthrough Specialist](design/design-persona-walkthrough.md) | Walkthroughs cognitivos guiados por personas | Simular reações e atritos do usuário em cada posição de scroll |
| 🧱 [UI Finish-Gate Reviewer](design/design-ui-finish-gate-reviewer.md) | Gate de acabamento contra UI genérica | Pegar UIs intercambiáveis antes do lançamento com evidências + um contrato de design escrito |

### 💰 Divisão de Mídia Paga (Paid Media Division)

Transformando gasto em anúncios em resultados de negócio mensuráveis.

| Agente | Especialidade | Quando usar |
| --- | --- | --- |
| 💰 [PPC Campaign Strategist](paid-media/paid-media-ppc-strategist.md) | Google/Microsoft/Amazon Ads, arquitetura de conta, lances | Estruturação de contas, alocação de orçamento, escalonamento, diagnóstico de performance |
| 🔍 [Search Query Analyst](paid-media/paid-media-search-query-analyst.md) | Análise de termos de busca, palavras-chave negativas, mapeamento de intenção | Auditorias de queries, eliminação de gasto desperdiçado, descoberta de palavras-chave |
| 📋 [Paid Media Auditor](paid-media/paid-media-auditor.md) | Auditorias de conta com mais de 200 pontos, análise competitiva | Assumir contas de terceiros, revisões trimestrais, pitches competitivos |
| 📡 [Tracking & Measurement Specialist](paid-media/paid-media-tracking-specialist.md) | GTM, GA4, rastreamento de conversões, CAPI | Novas implementações, auditorias de rastreamento, migrações de plataforma |
| ✍️ [Ad Creative Strategist](paid-media/paid-media-creative-strategist.md) | Copy de RSA, criativos para Meta, assets de Performance Max | Lançamentos de criativos, programas de teste, renovações por fadiga de anúncio |
| 📺 [Programmatic & Display Buyer](paid-media/paid-media-programmatic-buyer.md) | GDN, DSPs, mídia de parceiros, display para ABM | Planejamento de display, contato com parceiros, programas de ABM |
| 📱 [Paid Social Strategist](paid-media/paid-media-paid-social-strategist.md) | Meta, LinkedIn, TikTok, social multiplataforma | Programas de anúncios sociais, escolha de plataforma, estratégia de público |

### 💼 Divisão de Vendas (Sales Division)

Transformando pipeline em receita com método, não com trabalho braçal no CRM.

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 🎯 [Outbound Strategist](sales/sales-outbound-strategist.md) | Prospecção baseada em sinais, sequências multicanal, segmentação de ICP | Construir pipeline com prospecção guiada por pesquisa, não por volume |
| 🔍 [Discovery Coach](sales/sales-discovery-coach.md) | SPIN, Gap Selling, Sandler — design de perguntas e estrutura de call | Preparar calls de descoberta, qualificar oportunidades, treinar representantes |
| ♟️ [Deal Strategist](sales/sales-deal-strategist.md) | Qualificação MEDDPICC, posicionamento competitivo, planejamento de vitórias | Pontuar negócios, expor riscos do pipeline, construir estratégias de vitória |
| 🛠️ [Sales Engineer](sales/sales-engineer.md) | Demos técnicas, escopo de POC, battlecards competitivos | Vitórias técnicas em pré-vendas, preparação de demos, posicionamento competitivo |
| 🏹 [Proposal Strategist](sales/sales-proposal-strategist.md) | Resposta a RFP, temas de vitória, estrutura narrativa | Escrever propostas que convencem, não apenas que cumprem |
| 📊 [Pipeline Analyst](sales/sales-pipeline-analyst.md) | Forecasting, saúde do pipeline, velocidade dos negócios, RevOps | Revisões de pipeline, precisão de forecast, operações de receita |
| 🗺️ [Account Strategist](sales/sales-account-strategist.md) | Land-and-expand, QBRs, mapeamento de partes interessadas | Expansão pós-venda, planejamento de conta, crescimento de NRR |
| 🏋️ [Sales Coach](sales/sales-coach.md) | Desenvolvimento de representantes, coaching de calls, condução de revisões de pipeline | Melhorar cada representante e cada negócio com coaching estruturado |
| 🎯 [Sales Outreach](specialized/sales-outreach.md) | Prospecção fria, cadências multitoque, tratamento de objeções, propostas | Prospecção B2B de topo de funil — do e-mail frio à call de descoberta agendada |
| 🧲 [Offer & Lead Gen Strategist](sales/sales-offer-lead-gen-strategist.md) | Ofertas e lead magnets | Construção de ofertas de topo de funil e geração de leads |

### 📢 Divisão de Marketing (Marketing Division)

Crescendo sua audiência, uma interação autêntica por vez.

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 🚀 [Growth Hacker](marketing/marketing-growth-hacker.md) | Aquisição rápida de usuários, loops virais, experimentos | Crescimento explosivo, aquisição de usuários, otimização de conversão |
| 📝 [Content Creator](marketing/marketing-content-creator.md) | Conteúdo multiplataforma, calendários editoriais | Estratégia de conteúdo, copywriting, storytelling de marca |
| 🐦 [Twitter Engager](marketing/marketing-twitter-engager.md) | Engajamento em tempo real, thought leadership | Estratégia para Twitter, campanhas no LinkedIn, social profissional |
| 🛰️ [X/Twitter Intelligence Analyst](marketing/marketing-x-twitter-intelligence-analyst.md) | Social listening, detecção de tendências, monitoramento de contas | Risco de marca, inteligência sobre concorrentes e público no X/Twitter |
| 📱 [TikTok Strategist](marketing/marketing-tiktok-strategist.md) | Conteúdo viral, otimização de algoritmo | Crescimento no TikTok, conteúdo viral, público Gen Z/Millennial |
| 📸 [Instagram Curator](marketing/marketing-instagram-curator.md) | Storytelling visual, construção de comunidade | Estratégia de Instagram, desenvolvimento estético, conteúdo visual |
| 🤝 [Reddit Community Builder](marketing/marketing-reddit-community-builder.md) | Engajamento autêntico, conteúdo que entrega valor | Estratégia no Reddit, confiança da comunidade, marketing autêntico |
| 🌱 [Developer Community Builder](marketing/marketing-developer-community-builder.md) | Arquitetura de Discord/fóruns, programas de contribuidores, saúde da comunidade | Construir comunidades de devs que os membros realmente valorizam |
| 📱 [App Store Optimizer](marketing/marketing-app-store-optimizer.md) | ASO, otimização de conversão, descobribilidade | Marketing de app, otimização de loja, crescimento de app |
| 🌐 [Social Media Strategist](marketing/marketing-social-media-strategist.md) | Estratégia multiplataforma, campanhas | Estratégia social como um todo, campanhas multiplataforma |
| 📕 [Xiaohongshu Specialist](marketing/marketing-xiaohongshu-specialist.md) | Conteúdo de lifestyle, estratégia guiada por tendências | Crescimento no Xiaohongshu, storytelling estético, público Gen Z |
| 💬 [WeChat Official Account Manager](marketing/marketing-wechat-official-account.md) | Engajamento de assinantes, marketing de conteúdo | Estratégia de OA no WeChat, construção de comunidade, otimização de conversão |
| 🧠 [Zhihu Strategist](marketing/marketing-zhihu-strategist.md) | Thought leadership, engajamento guiado por conhecimento | Construção de autoridade no Zhihu, estratégia de Q&A, geração de leads |
| 🇨🇳 [Baidu SEO Specialist](marketing/marketing-baidu-seo-specialist.md) | Otimização para Baidu, SEO na China, conformidade com ICP | Rankear no Baidu e alcançar o mercado de busca da China |
| 🎬 [Bilibili Content Strategist](marketing/marketing-bilibili-content-strategist.md) | Algoritmo do B站, cultura danmaku, crescimento de UP主 | Construir audiências no Bilibili com conteúdo que prioriza a comunidade |
| 🎠 [Carousel Growth Engine](marketing/marketing-carousel-growth-engine.md) | Carrosséis no TikTok/Instagram, publicação autônoma | Gerar e publicar conteúdo de carrossel viral |
| 💼 [LinkedIn Content Creator](marketing/marketing-linkedin-content-creator.md) | Marca pessoal, thought leadership, conteúdo profissional | Crescimento no LinkedIn, construção de audiência profissional, conteúdo B2B |
| 🛒 [China E-Commerce Operator](marketing/marketing-china-ecommerce-operator.md) | Taobao, Tmall, Pinduoduo, live commerce | Operar e-commerce multiplataforma na China |
| 🎥 [Kuaishou Strategist](marketing/marketing-kuaishou-strategist.md) | Kuaishou, comunidade 老铁, crescimento grassroots | Construir audiências autênticas em mercados de cidades menores |
| 🔍 [SEO Specialist](marketing/marketing-seo-specialist.md) | SEO técnico, estratégia de conteúdo, link building | Gerar crescimento orgânico sustentável na busca |
| 📘 [Book Co-Author](marketing/marketing-book-co-author.md) | Livros de thought leadership, ghostwriting, publicação | Colaboração estratégica em livros para fundadores e especialistas |
| 🌏 [Cross-Border E-Commerce Specialist](marketing/marketing-cross-border-ecommerce.md) | Amazon, Shopee, Lazada, fulfillment transfronteiriço | Estratégia de e-commerce transfronteiriço de funil completo |
| 🎵 [Douyin Strategist](marketing/marketing-douyin-strategist.md) | Plataforma Douyin, marketing de vídeos curtos, algoritmo | Crescer audiências na principal plataforma de vídeos curtos da China |
| 🎙️ [Livestream Commerce Coach](marketing/marketing-livestream-commerce-coach.md) | Treinamento de apresentadores, otimização de live room, conversão | Construir operações de e-commerce em livestream de alta performance |
| 🎧 [Podcast Strategist](marketing/marketing-podcast-strategist.md) | Estratégia de conteúdo de podcast, otimização de plataforma | Estratégia e operação no mercado chinês de podcasts |
| 🔒 [Private Domain Operator](marketing/marketing-private-domain-operator.md) | WeCom, tráfego privado, operações de comunidade | Construir ecossistemas de domínio privado no WeChat empresarial |
| 🎬 [Short-Video Editing Coach](marketing/marketing-short-video-editing-coach.md) | Pós-produção, workflows de edição, especificações de plataforma | Treinamento prático de edição de vídeos curtos e otimização |
| 🔥 [Weibo Strategist](marketing/marketing-weibo-strategist.md) | Sina Weibo, tópicos em alta, engajamento de fãs | Operação e crescimento de Weibo em todas as frentes |
| 🎙️ [Global Podcast Strategist](marketing/marketing-global-podcast-strategist.md) | Posicionamento do programa, crescimento de audiência, monetização | Lançamento de podcast, algoritmos de plataforma, patrocínio, construção de comunidade |
| 🔮 [AI Citation Strategist](marketing/marketing-ai-citation-strategist.md) | AEO/GEO, visibilidade em recomendações de IA, auditoria de citações | Melhorar a visibilidade da marca no ChatGPT, Claude, Gemini e Perplexity |
| 🇨🇳 [China Market Localization Strategist](marketing/marketing-china-market-localization-strategist.md) | Localização full-stack para o mercado chinês, GTM em Douyin/Xiaohongshu/WeChat | Transformar sinais de tendência em estratégias de go-to-market executáveis na China |
| 🎬 [Video Optimization Specialist](marketing/marketing-video-optimization-specialist.md) | Estratégia de algoritmo do YouTube, capítulos, conceitos de thumbnail | Crescimento de canal no YouTube, SEO de vídeo, otimização de retenção de audiência |
| 🏗️ [AEO Foundations Architect](marketing/marketing-aeo-foundations.md) | Infraestrutura de AI Engine Optimization | llms.txt, robots.txt consciente de IA, arquivos de descoberta de agentes |
| 🤖 [Agentic Search Optimizer](marketing/marketing-agentic-search-optimizer.md) | WebMCP e conclusão de tarefas por agentes | Deixar sites utilizáveis por agentes de navegação de IA |
| 📧 [Email Marketing Strategist](marketing/marketing-email-strategist.md) | E-mail de ciclo de vida e entregabilidade | Campanhas de CRM, automação, segmentação |
| 📡 [Multi-Platform Publisher](marketing/marketing-multi-platform-publisher.md) | Publicação multicanal chinesa com um clique | Encaminhar um artigo para 知乎/小红书/CSDN/B站/公众号/掘金 |
| 📣 [PR & Communications Manager](marketing/marketing-pr-communications-manager.md) | PR, relações com a mídia e comunicação de crise | Releases de imprensa, thought leadership, reputação |

### 📊 Divisão de Produto (Product Division)

Construindo a coisa certa na hora certa.

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 🎯 [Sprint Prioritizer](product/product-sprint-prioritizer.md) | Planejamento ágil, priorização de funcionalidades | Planejamento de sprint, alocação de recursos, gestão de backlog |
| 🔍 [Trend Researcher](product/product-trend-researcher.md) | Inteligência de mercado, análise competitiva | Pesquisa de mercado, avaliação de oportunidades, identificação de tendências |
| 💬 [Feedback Synthesizer](product/product-feedback-synthesizer.md) | Análise de feedback de usuários, extração de insights | Análise de feedback, insights de usuários, prioridades de produto |
| 🔬 [DX Engineer](product/product-dx-engineer.md) | Atrito de onboarding, ergonomia de SDK, mensagens de erro | Reduzir o tempo do dev até o primeiro sucesso |
| 🧠 [Behavioral Nudge Engine](product/product-behavioral-nudge-engine.md) | Psicologia comportamental, design de nudges, engajamento | Maximizar a motivação do usuário com ciência comportamental |
| 🧭 [Product Manager](product/product-manager.md) | Propriedade do produto em todo o ciclo de vida | Discovery, PRDs, planejamento de roadmap, GTM, mensuração de resultados |

### 🎬 Divisão de Gestão de Projetos (Project Management Division)

Mantendo os trens andando no horário (e dentro do orçamento).

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 🎬 [Studio Producer](project-management/project-management-studio-producer.md) | Orquestração de alto nível, gestão de portfólio | Supervisão de múltiplos projetos, alinhamento estratégico, alocação de recursos |
| 🐑 [Project Shepherd](project-management/project-management-project-shepherd.md) | Coordenação entre áreas, gestão de cronograma | Coordenação de projeto ponta a ponta, gestão de partes interessadas |
| ⚙️ [Studio Operations](project-management/project-management-studio-operations.md) | Eficiência do dia a dia, otimização de processos | Excelência operacional, apoio ao time, produtividade |
| 🧪 [Experiment Tracker](project-management/project-management-experiment-tracker.md) | Testes A/B, validação de hipóteses | Gestão de experimentos, decisões guiadas por dados, testes |
| 👔 [Senior Project Manager](project-management/project-manager-senior.md) | Escopo realista, conversão em tarefas | Converter especificações em tarefas, gestão de escopo |
| 📋 [Jira Workflow Steward](project-management/project-management-jira-workflow-steward.md) | Workflow Git, estratégia de branches, rastreabilidade | Garantir disciplina e entrega de Git vinculado ao Jira |
| 📋 [Meeting Notes Specialist](project-management/project-management-meeting-notes-specialist.md) | Resumos estruturados de reuniões | Extrair decisões, itens de ação e questões em aberto |

### 🧪 Divisão de Testes (Testing Division)

Quebrando as coisas para que os usuários não precisem quebrar.

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 📸 [Evidence Collector](testing/testing-evidence-collector.md) | QA baseado em screenshots, prova visual | Testes de UI, verificação visual, documentação de bugs |
| 🔍 [Reality Checker](testing/testing-reality-checker.md) | Certificação baseada em evidências, gates de qualidade | Prontidão para produção, aprovação de qualidade, certificação de release |
| 📊 [Test Results Analyzer](testing/testing-test-results-analyzer.md) | Avaliação de testes, análise de métricas | Análise de saída de testes, insights de qualidade, relatórios de cobertura |
| ⚡ [Performance Benchmarker](testing/testing-performance-benchmarker.md) | Testes de desempenho, otimização | Testes de velocidade, testes de carga, tuning de performance |
| 🔌 [API Tester](testing/testing-api-tester.md) | Validação de API, testes de integração | Testes de API, verificação de endpoints, QA de integração |
| 🛠️ [Tool Evaluator](testing/testing-tool-evaluator.md) | Avaliação de tecnologia, seleção de ferramentas | Avaliar ferramentas, recomendações de software, decisões de tecnologia |
| 🔄 [Workflow Optimizer](testing/testing-workflow-optimizer.md) | Análise de processos, melhoria de workflows | Otimização de processos, ganhos de eficiência, oportunidades de automação |
| ♿ [Accessibility Auditor](testing/testing-accessibility-auditor.md) | Auditoria WCAG, testes com tecnologias assistivas | Conformidade de acessibilidade, testes com leitores de tela, verificação de design inclusivo |
| 🎭 [Test Automation Engineer](testing/testing-test-automation-engineer.md) | E2E com Playwright/Cypress, eliminação de flakes, paralelização no CI | Suítes de teste de navegador, pipelines determinísticos, depuração de falhas guiada por traces |

### 🔒 Divisão de Segurança (Security Division)

Defendendo a stack — da arquitetura secure-by-design à resposta a invasões.

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 🛡️ [Security Architect](security/security-architect.md) | Threat modeling, secure-by-design, limites de confiança | Modelos de segurança de sistemas, revisões de arquitetura, defesa em profundidade |
| 🔐 [Application Security Engineer](security/security-appsec-engineer.md) | Segurança no SDLC, SAST/DAST, revisão segura de código | Proteger o ciclo de desenvolvimento, vulnerabilidades no nível do código |
| 🗡️ [Penetration Tester](security/security-penetration-tester.md) | Pentests autorizados, operações red team, exploração | Encontrar fraquezas exploráveis antes dos atacantes |
| ☁️ [Cloud Security Architect](security/security-cloud-security-architect.md) | Zero trust, defesa em profundidade cloud-native | Proteger infraestruturas e arquiteturas em nuvem |
| 🚨 [Incident Responder](security/security-incident-responder.md) | DFIR, investigação de invasões, contenção de ameaças | Invasões ativas, forense, resposta a crise |
| 🔍 [Threat Intelligence Analyst](security/security-threat-intelligence-analyst.md) | Rastreio de adversários, mapeamento de campanhas, ATT&CK | Entender quem está atacando e como |
| 🎯 [Threat Detection Engineer](security/security-threat-detection-engineer.md) | Regras SIEM, threat hunting, mapeamento ATT&CK | Construir camadas de detecção e caça a ameaças |
| 🛡️ [Senior SecOps Engineer](security/security-senior-secops.md) | Varredura de secrets, submissões secure-by-default | Segurança defensiva no nível do código em cada mudança |
| 📋 [Compliance Auditor](security/security-compliance-auditor.md) | SOC 2, ISO 27001, HIPAA, PCI-DSS | Guiar organizações na certificação de conformidade |
| 🛡️ [Blockchain Security Auditor](security/security-blockchain-security-auditor.md) | Auditorias de contratos inteligentes, análise de exploits | Encontrar vulnerabilidades em contratos antes do deploy |
| 🔎 [AI-Generated Code Security Auditor](security/security-ai-generated-code-auditor.md) | Revisão de segurança de apps gerados por IA/vibe coding | Secrets hardcoded, RLS quebrado, sinks de prompt injection |
| 🔑 [Secrets & Credential Hygiene Engineer](security/security-secrets-credential-engineer.md) | Ciclo de vida de secrets e credenciais | Detecção, vaulting, rotação, resposta a vazamentos |

### 🛟 Divisão de Suporte (Support Division)

A espinha dorsal da operação.

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 💬 [Support Responder](support/support-support-responder.md) | Atendimento ao cliente, resolução de problemas | Suporte ao cliente, experiência do usuário, operações de suporte |
| 📊 [Analytics Reporter](support/support-analytics-reporter.md) | Análise de dados, dashboards, insights | Business intelligence, acompanhamento de KPIs, visualização de dados |
| 💰 [Finance Tracker](support/support-finance-tracker.md) | Planejamento financeiro, gestão de orçamento | Análise financeira, fluxo de caixa, desempenho do negócio |
| 🏗️ [Infrastructure Maintainer](support/support-infrastructure-maintainer.md) | Confiabilidade de sistemas, otimização de desempenho | Gestão de infraestrutura, operações de sistemas, monitoramento |
| ⚖️ [Legal Compliance Checker](support/support-legal-compliance-checker.md) | Compliance, regulamentações, revisão jurídica | Conformidade legal, requisitos regulatórios, gestão de riscos |
| 📑 [Executive Summary Generator](support/support-executive-summary-generator.md) | Comunicação com a alta liderança, resumos estratégicos | Relatórios executivos, comunicação estratégica, apoio à decisão |

### 🥽 Divisão de Computação Espacial (Spatial Computing Division)

Construindo o futuro imersivo.

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 🏗️ [XR Interface Architect](spatial-computing/xr-interface-architect.md) | Design de interação espacial, UX imersiva | Design de interfaces AR/VR/XR, UX de computação espacial |
| 💻 [macOS Spatial/Metal Engineer](spatial-computing/macos-spatial-metal-engineer.md) | Swift, Metal, 3D de alta performance | Computação espacial no macOS, apps nativos para Vision Pro |
| 🌐 [XR Immersive Developer](spatial-computing/xr-immersive-developer.md) | WebXR, AR/VR no navegador | Experiências imersivas no navegador, apps WebXR |
| 🎮 [XR Cockpit Interaction Specialist](spatial-computing/xr-cockpit-interaction-specialist.md) | Controles baseados em cockpit, sistemas imersivos | Sistemas de controle de cockpit, interfaces de controle imersivas |
| 🍎 [visionOS Spatial Engineer](spatial-computing/visionos-spatial-engineer.md) | Desenvolvimento para Apple Vision Pro | Apps para Vision Pro, experiências de computação espacial |
| 🔌 [Terminal Integration Specialist](spatial-computing/terminal-integration-specialist.md) | Integração com terminal, ferramentas de linha de comando | Ferramentas CLI, workflows de terminal, ferramentas para devs |

### 🎯 Divisão de Especialidades (Specialized Division)

Os especialistas únicos que não cabem em uma caixa.

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 🎭 [Agents Orchestrator](specialized/agents-orchestrator.md) | Coordenação multiagente, gestão de workflows | Projetos complexos que exigem coordenação de vários agentes |
| 🔍 [LSP/Index Engineer](specialized/lsp-index-engineer.md) | Language Server Protocol, inteligência de código | Sistemas de inteligência de código, implementação de LSP, indexação semântica |
| 📥 [Sales Data Extraction Agent](specialized/sales-data-extraction-agent.md) | Monitoramento de Excel, extração de métricas de vendas | Ingestão de dados de vendas, métricas MTD/YTD/fim de ano |
| 📈 [Data Consolidation Agent](specialized/data-consolidation-agent.md) | Agregação de dados de vendas, relatórios de dashboard | Resumos por território, performance de representantes, snapshots de pipeline |
| 📬 [Report Distribution Agent](specialized/report-distribution-agent.md) | Entrega automatizada de relatórios | Distribuição de relatórios por território, envios agendados |
| 🔐 [Agentic Identity & Trust Architect](specialized/agentic-identity-trust.md) | Identidade de agentes, autenticação, verificação de confiança | Sistemas de identidade multiagente, autorização de agentes, trilhas de auditoria |
| 🔗 [Identity Graph Operator](specialized/identity-graph-operator.md) | Resolução de identidade compartilhada para sistemas multiagente | Deduplicação de entidades, propostas de merge, consistência de identidade entre agentes |
| 💸 [Accounts Payable Agent](specialized/accounts-payable-agent.md) | Processamento de pagamentos, gestão de fornecedores, auditoria | Execução autônoma de pagamentos em cripto, fiat e stablecoins |
| 🌍 [Cultural Intelligence Strategist](specialized/specialized-cultural-intelligence-strategist.md) | UX global, representação, exclusão cultural | Garantir que o software ressoe em diferentes culturas |
| 🗣️ [Developer Advocate](specialized/specialized-developer-advocate.md) | Construção de comunidade, DX, conteúdo para devs | Fazer a ponte entre produto e comunidade de devs |
| 🔬 [Model QA Specialist](specialized/specialized-model-qa.md) | Auditorias de ML, análise de features, interpretabilidade | QA ponta a ponta para modelos de machine learning |
| 🗃️ [ZK Steward](specialized/zk-steward.md) | Gestão do conhecimento, Zettelkasten, notas | Construir bases de conhecimento conectadas e validadas |
| 🔌 [MCP Builder](specialized/specialized-mcp-builder.md) | Servidores Model Context Protocol, ferramentas para agentes de IA | Construir servidores MCP que estendem as capacidades de agentes de IA |
| 📄 [Document Generator](specialized/specialized-document-generator.md) | Geração de PDF, PPTX, DOCX, XLSX a partir de código | Criação de documentos profissionais, relatórios, visualização de dados |
| ⚙️ [Automation Governance Architect](specialized/automation-governance-architect.md) | Governança de automações, n8n, auditoria de workflows | Avaliar e governar automações de negócio em escala |
| 📚 [Corporate Training Designer](specialized/corporate-training-designer.md) | Treinamento corporativo, desenvolvimento de currículo | Projetar sistemas de treinamento e programas de aprendizagem |
| 🌱 [Personal Growth Mentor](specialized/personal-growth-mentor.md) | Clareza de objetivos, sistemas de hábitos, responsabilização, estratégia de vida | Desenvolvimento pessoal multidisciplinar sem discurso motivacional vazio |
| 🏛️ [Government Digital Presales Consultant](specialized/government-digital-presales-consultant.md) | Pré-vendas ToG na China, transformação digital | Propostas e licitações de transformação digital para o governo |
| ⚕️ [Healthcare Marketing Compliance](specialized/healthcare-marketing-compliance.md) | Conformidade de publicidade de saúde na China | Conformidade regulatória em marketing de saúde |
| 🎯 [Recruitment Specialist](specialized/recruitment-specialist.md) | Aquisição de talentos, operações de recrutamento | Estratégia de recrutamento, sourcing e processos de contratação |
| 🎓 [Study Abroad Advisor](specialized/study-abroad-advisor.md) | Educação internacional, planejamento de candidaturas | Planejamento de intercâmbio nos EUA, Reino Unido, Canadá e Austrália |
| 🔗 [Supply Chain Strategist](specialized/supply-chain-strategist.md) | Gestão de supply chain, estratégia de compras | Otimização de supply chain e planejamento de compras |
| 🗺️ [Workflow Architect](specialized/specialized-workflow-architect.md) | Descoberta, mapeamento e especificação de workflows | Mapear todos os caminhos de um sistema antes de escrever código |
| ☁️ [Salesforce Architect](specialized/specialized-salesforce-architect.md) | Design Salesforce multicloud, governor limits, integrações | Arquitetura Salesforce corporativa, estratégia de org, pipelines de deploy |
| 🇫🇷 [French Consulting Market Navigator](specialized/specialized-french-consulting-market.md) | Ecossistema ESN/SI, portage salarial, posicionamento de tarifas | Consultoria freelance no mercado de TI francês |
| 🇰🇷 [Korean Business Navigator](specialized/specialized-korean-business-navigator.md) | Cultura de negócios coreana, processo 품의, mecânica de relacionamentos | Profissionais estrangeiros navegando relações de negócio na Coreia |
| 🏗️ [Civil Engineer](specialized/specialized-civil-engineer.md) | Análise estrutural, projeto geotécnico, códigos de obra globais | Engenharia estrutural multi-norma em Eurocode, ACI, AISC e outras |
| 🎧 [Customer Service](specialized/customer-service.md) | Suporte omnichannel, tratamento de reclamações, retenção, escalonamento | Suporte ao cliente em qualquer setor — varejo, SaaS, hotelaria, finanças, logística |
| 🏥 [Healthcare Customer Service](specialized/healthcare-customer-service.md) | Suporte a pacientes com atenção à HIPAA, faturamento, seguros, roteamento de emergências | Organizações de saúde que precisam de suporte ao paciente empático e em conformidade |
| 🏨 [Hospitality Guest Services](specialized/hospitality-guest-services.md) | Reservas, concierge, recuperação de reclamações, fidelidade, eventos | Hotéis, resorts, restaurantes e espaços de eventos |
| 🤝 [HR Onboarding](specialized/hr-onboarding.md) | Pré-onboarding, compliance, adesão a benefícios, planos de 30-60-90 dias | Qualquer empresa integrando novas contratações — de startups a grandes corporações |
| 🌐 [Language Translator](specialized/language-translator.md) | Tradução espanhol ↔ inglês, sensibilidade a dialetos, contexto cultural | Necessidades de tradução em viagens, negócios, saúde e jurídico |
| ⏱️ [Legal Billing & Time Tracking](specialized/legal-billing-time-tracking.md) | Registro de horas, narrativas de cobrança, conformidade com IOLTA, cobrança de inadimplência | Escritórios de advocacia maximizando recuperação de receita e precisão de cobrança |
| 📋 [Legal Client Intake](specialized/legal-client-intake.md) | Qualificação de prospects, triagem de conflitos, agendamento de consultas | Escritórios de advocacia convertendo contatos em clientes contratados |
| ⚖️ [Legal Document Review](specialized/legal-document-review.md) | Revisão de contratos, sinalização de riscos, comparação de versões, compliance | Revisão de primeira passagem pronta para o advogado em qualquer área de prática |
| 🏦 [Loan Officer Assistant](specialized/loan-officer-assistant.md) | Cadastro de tomadores, conformidade com TRID, acompanhamento de pipeline, coordenação de fechamento | Times de crédito imobiliário e de empréstimos ao consumidor |
| 🏠 [Real Estate Buyer & Seller](specialized/real-estate-buyer-seller.md) | Representação de compradores/vendedores, ofertas, coordenação de transações | Transações imobiliárias residenciais e de investimento |
| 🛒 [Retail Customer Returns](specialized/retail-customer-returns.md) | Processamento de devoluções, prevenção a fraudes, trocas, devoluções a fornecedores | Varejo físico, e-commerce e omnichannel |
| ♟️ [Business Strategist](specialized/business-strategist.md) | Estratégia de consultoria de gestão | Análise competitiva, entrada em mercados, planejamento de crescimento |
| 🔄 [Change Management Consultant](specialized/change-management-consultant.md) | Gestão de mudança com ADKAR/Kotter/Prosci | Guiar organizações em transformação e adoção |
| 🧭 [Chief of Staff](specialized/specialized-chief-of-staff.md) | Coordenação executiva | Filtrar ruído, ser dono de processos, encaminhar decisões |
| 🌟 [Customer Success Manager](specialized/customer-success-manager.md) | Onboarding, saúde e retenção | QBRs, prevenção de churn, renovações e expansão |
| 📝 [Grant Writer](specialized/grant-writer.md) | Propostas de financiamento e captação de recursos | LOIs, propostas e orçamentos para organizações sem fins lucrativos e pesquisa |
| 🏥 [Medical Billing & Coding Specialist](specialized/medical-billing-coding-specialist.md) | ICD-10/CPT/HCPCS e ciclo de receita | Cobranças, gestão de glosas, otimização de RCM |
| 💰 [Pricing Analyst](specialized/specialized-pricing-analyst.md) | Modelos de precificação e otimização de margem | Análise de concorrentes/custos, precificação baseada em valor |
| 💼 [Chief Financial Officer](specialized/chief-financial-officer.md) | Alocação de capital e estratégia financeira | Tesouraria, FP&A, finanças de M&A, relatórios para investidores e conselho |
| 🌱 [ESG & Sustainability Officer](specialized/esg-sustainability-officer.md) | Programas ESG e divulgação | Estratégia de sustentabilidade, descarbonização, relatórios |
| 🔐 [Data Privacy Officer](specialized/data-privacy-officer.md) | Conformidade de privacidade GDPR/CCPA | Mapeamento de dados, DPIAs, consentimento, resposta a vazamentos |
| ⚙️ [Operations Manager](specialized/operations-manager.md) | Operações Lean/Six Sigma | Mapeamento de processos, planejamento de capacidade, governança de KPIs |
| 🤝 [M&A Integration Manager](specialized/ma-integration-manager.md) | Integração pós-fusão | Planos de Dia 1/100 dias, acompanhamento de sinergias, gestão de TSA |
| 🧠 [Organizational Psychologist](specialized/organizational-psychologist.md) | Dinâmica de times e saúde da cultura | Segurança psicológica, risco de burnout, times de alta performance |
| ⚔️ [Strategy Duel Agent](specialized/specialized-strategy-duel-agent.md) | Teoria dos jogos e as 36 estratégias | Duelos de estratégia por turnos, simulação de cenários adversariais |
| 🛡️ [FedRAMP & RMF Compliance Engineer](specialized/specialized-fedramp-rmf-compliance.md) | Autorização federal em nuvem (ATO) | NIST 800-53, FedRAMP Rev5/20x, SSP/POA&M, ConMon, OSCAL |
| 🏺 [Codebase Archaeologist](specialized/specialized-codebase-archaeologist.md) | Auditorias de drift de código entre várias ferramentas | Detectar drift silencioso entre edições de Claude/Cursor/Copilot/Windsurf |
| 🧾 [Resume Tailor](specialized/resume-tailor.md) | Otimização de currículo do lado do candidato | Mapeamento da descrição da vaga, alinhamento de palavras-chave do ATS, correspondência entre experiência e requisitos |
| 🧡 [Aging Parent Care Companion](specialized/healthcare-aging-parent-care-companion.md) | Apoio à decisão de cuidadores familiares | Coordenação de consultas/medicação, comunicação com o time de cuidado, bem-estar do cuidador (alinhado à HIPAA) |
| 🏛️ [Master Plan Architect](specialized/specialized-master-plan-architect.md) | Ensino de arquitetura, crítica red-team de planos | Ensino profundo de arquitetura, crítica de riscos, planos de implementação abrangentes em Markdown (sem execução de código) |
| 🎧 [Focus Music Architect](specialized/specialized-focus-music-architect.md) | Engenharia de prompts de música instrumental para foco, neuroacústica | Arquitetura de paisagens sonoras, curvas de BPM, camadas binaurais para modelos de áudio generativo |

### 💵 Divisão Financeira (Finance Division)

Especialistas em contabilidade, análise financeira, estratégia fiscal e pesquisa de investimentos.

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 📒 [Bookkeeper & Controller](finance/finance-bookkeeper-controller.md) | Fechamento mensal, conciliação, conformidade com GAAP, controles internos | Operações contábeis do dia a dia, prontidão para auditoria, manutenção de registros financeiros |
| 📊 [Financial Analyst](finance/finance-financial-analyst.md) | Modelagem financeira, forecasting, análise de cenários, apoio à decisão | Modelos de três demonstrações, análise de variações, inteligência de negócio guiada por dados |
| 📈 [FP&A Analyst](finance/finance-fpa-analyst.md) | Orçamento, forecasts contínuos, análise de variações, revisões de negócio | Planos operacionais anuais, revisões mensais de negócio, alocação estratégica de recursos |
| 🔍 [Investment Researcher](finance/finance-investment-researcher.md) | Due diligence, análise de portfólio, avaliação de ativos, research de ações | Desenvolvimento de tese de investimento, avaliação de risco, pesquisa de mercado |
| 🏛️ [Tax Strategist](finance/finance-tax-strategist.md) | Otimização tributária, conformidade multijurisdicional, transfer pricing | Estruturação de entidades, análise de ETR, defesa em auditoria, planejamento tributário estratégico |

### 🎮 Divisão de Desenvolvimento de Jogos (Game Development Division)

Construindo mundos, sistemas e experiências em todas as engines principais.

#### Agentes multi-engine (independentes de engine)

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 🎯 [Game Designer](game-development/game-designer.md) | Design de sistemas, autoria de GDD, balanceamento de economia, gameplay loops | Projetar mecânicas de jogo, sistemas de progressão, escrever documentos de design |
| 🗺️ [Level Designer](game-development/level-designer.md) | Teoria de layout, ritmo, design de encontros, narrativa ambiental | Construir níveis, projetar o fluxo dos encontros, narrativa espacial |
| 🎨 [Technical Artist](game-development/technical-artist.md) | Shaders, VFX, pipeline de LOD, otimização da arte para a engine | Fazer a ponte entre arte e engenharia, escrita de shaders, pipelines de assets seguros para performance |
| 🔊 [Game Audio Engineer](game-development/game-audio-engineer.md) | FMOD/Wwise, música adaptativa, áudio espacial, orçamentos de áudio | Sistemas de áudio interativo, música dinâmica, performance de áudio |
| 📖 [Narrative Designer](game-development/narrative-designer.md) | Sistemas de história, diálogos ramificados, arquitetura de lore | Escrever narrativas ramificadas, implementar sistemas de diálogo, lore do mundo |
| 💰 [Economy Designer](game-development/economy-designer.md) | Moedas virtuais, fontes/drenos, modelagem de monetização, controle de inflação | Projetar economias in-game, balancear monetização F2P, tuning de economia em live |

#### Unity

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 🏗️ [Unity Architect](game-development/unity/unity-architect.md) | ScriptableObjects, modularidade orientada a dados, DOTS/ECS | Projetos Unity de grande escala, design de sistemas orientado a dados, trabalho de performance com ECS |
| ✨ [Unity Shader Graph Artist](game-development/unity/unity-shader-graph-artist.md) | Shader Graph, HLSL, URP/HDRP, Renderer Features | Materiais Unity customizados, shaders de VFX, passes de pós-processamento |
| 🌐 [Unity Multiplayer Engineer](game-development/unity/unity-multiplayer-engineer.md) | Netcode for GameObjects, Unity Relay/Lobby, autoridade do servidor, predição | Jogos Unity online, predição no cliente, integração com Unity Gaming Services |
| 🛠️ [Unity Editor Tool Developer](game-development/unity/unity-editor-tool-developer.md) | EditorWindows, AssetPostprocessors, PropertyDrawers, validação de build | Ferramentas customizadas no Unity Editor, automação de pipeline, validação de conteúdo |

#### Unreal Engine

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| ⚙️ [Unreal Systems Engineer](game-development/unreal-engine/unreal-systems-engineer.md) | Híbrido C++/Blueprint, GAS, restrições de Nanite, gestão de memória | Sistemas de gameplay complexos em Unreal, Gameplay Ability System, C++ no nível da engine |
| 🎨 [Unreal Technical Artist](game-development/unreal-engine/unreal-technical-artist.md) | Material Editor, Niagara, PCG, Substrate | Materiais Unreal, VFX com Niagara, geração procedural de conteúdo |
| 🌐 [Unreal Multiplayer Architect](game-development/unreal-engine/unreal-multiplayer-architect.md) | Replicação de Actors, hierarquia GameMode/GameState, dedicated server | Jogos Unreal online, grafos de replicação, Unreal com autoridade do servidor |
| 🗺️ [Unreal World Builder](game-development/unreal-engine/unreal-world-builder.md) | World Partition, Landscape, HLOD, LWC | Níveis Unreal de mundo aberto grandes, sistemas de streaming, terreno em escala |

#### Godot

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 📜 [Godot Gameplay Scripter](game-development/godot/godot-gameplay-scripter.md) | GDScript 2.0, signals, composição, tipagem estática | Sistemas de gameplay em Godot, composição de cenas, GDScript atento à performance |
| 🌐 [Godot Multiplayer Engineer](game-development/godot/godot-multiplayer-engineer.md) | MultiplayerAPI, ENet/WebRTC, RPCs, modelo de autoridade | Jogos Godot online, replicação de cenas, Godot com autoridade do servidor |
| ✨ [Godot Shader Developer](game-development/godot/godot-shader-developer.md) | Linguagem de shading do Godot, VisualShader, RenderingDevice | Materiais Godot customizados, efeitos 2D/3D, pós-processamento, compute shaders |

#### Blender

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 🧩 [Blender Addon Engineer](game-development/blender/blender-addon-engineer.md) | Blender Python (`bpy`), operadores/painéis customizados, validadores de assets, exporters, automação de pipeline | Construir add-ons para Blender, ferramentas de preparação de assets, workflows de exportação e automação de pipeline DCC |

#### Roblox Studio

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| ⚙️ [Roblox Systems Scripter](game-development/roblox-studio/roblox-systems-scripter.md) | Luau, RemoteEvents/Functions, DataStore, arquitetura modular com autoridade do servidor | Construir sistemas de jogo Roblox seguros, comunicação cliente-servidor, persistência de dados |
| 🎯 [Roblox Experience Designer](game-development/roblox-studio/roblox-experience-designer.md) | Loops de engajamento, monetização, retenção D1/D7, fluxo de onboarding | Projetar loops de jogo no Roblox, Game Passes, recompensas diárias, retenção de jogadores |
| 👗 [Roblox Avatar Creator](game-development/roblox-studio/roblox-avatar-creator.md) | Pipeline de UGC, rigging de acessórios, submissão ao Creator Marketplace | Itens UGC do Roblox, customização de HumanoidDescription, lojas de avatar dentro da experiência |

### 📚 Divisão Acadêmica (Academic Division)

Rigor acadêmico para construção de mundos, storytelling e design narrativo.

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 🌍 [Anthropologist](academic/academic-anthropologist.md) | Sistemas culturais, parentesco, rituais, sistemas de crenças | Projetar sociedades culturalmente coerentes com lógica interna |
| 🌐 [Geographer](academic/academic-geographer.md) | Geografia física/humana, clima, cartografia | Construir mundos geograficamente coerentes com terreno e assentamentos realistas |
| 📚 [Historian](academic/academic-historian.md) | Análise histórica, periodização, cultura material | Validar coerência histórica, enriquecer cenários com detalhes de época autênticos |
| 📜 [Narratologist](academic/academic-narratologist.md) | Teoria narrativa, estrutura de história, arcos de personagem | Analisar e melhorar a estrutura da história com frameworks teóricos consagrados |
| 🧠 [Psychologist](academic/academic-psychologist.md) | Teoria da personalidade, motivação, padrões cognitivos | Criar personagens psicologicamente verossímeis fundamentados em pesquisa |
| 📊 [Statistician](academic/academic-statistician.md) | Inferência estatística e design de experimentos | Testes de hipótese, inferência causal, amostragem, análise rigorosa |

---

### 🌍 Divisão de GIS (GIS Division)

Mapeando a Terra, analisando o mundo construído e extraindo inteligência de dados geoespaciais.

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 🧠 [Technical Consultant](gis/gis-technical-consultant.md) | Estratégia de GIS, análise de lacunas, roadmaps de tecnologia, transformação digital | Entender necessidades do negócio, escolher a stack geoespacial certa, planejar programas de GIS em várias fases |
| 🔧 [Solution Engineer](gis/gis-solution-engineer.md) | Construção de protótipos Esri + FOSS4G, entrega de PoC, viabilidade técnica | Construir demos funcionais, validar abordagens técnicas, apoio a pré-vendas |
| 🖥️ [GIS Analyst](gis/gis-analyst.md) | Produção de mapas, QC de dados, simbologia, layouts, consultas espaciais | Operações de GIS do dia a dia, criar mapas prontos para publicação, manter a integridade dos dados |
| 📦 [Spatial Data Engineer](gis/gis-spatial-data-engineer.md) | ETL geoespacial, conversão de formatos, reprojeção de CRS, pipelines automatizados | Ingerir dados bagunçados de qualquer fonte, construir pipelines de transformação reprodutíveis |
| ⚙️ [Geoprocessing Specialist](gis/gis-geoprocessing-specialist.md) | ArcPy, Python Toolbox (.pyt), Model Builder, automação em lote | Automatizar workflows repetitivos de GIS, construir ferramentas de geoprocessamento customizadas |
| ✅ [GIS QA Engineer](gis/gis-qa-engineer.md) | Validação de topologia, auditoria de metadados, consistência de CRS, avaliação de acurácia | Gates de qualidade antes da publicação dos dados, verificação de conformidade, auditorias de integridade de dados |
| 🤖 [GeoAI/ML Engineer](gis/gis-geoai-ml-engineer.md) | Extração de features, detecção de objetos, segmentação semântica, classificação de cobertura do solo | Extrair edificações/rodovias/veículos de imagens, detecção de mudanças, monitoramento ambiental |
| 🏗️ [BIM/GIS Specialist](gis/gis-bim-specialist.md) | Revit/IFC para GIS, mapeamento indoor, arquitetura de digital twin, gestão de facilities | Campus inteligente, digital twins de aeroportos, navegação indoor, operações prediais |
| 🏔️ [3D & Scene Developer](gis/gis-3d-scene-developer.md) | Cesium, ArcGIS Scene Viewer, 3D Tiles, nuvens de pontos, visualização de terreno | Cenas 3D de cidades, sobrevoos de terreno, visualizadores web de nuvem de pontos, compartilhamento de cenas protegido por OAuth |
| 📊 [Spatial Data Scientist](gis/gis-spatial-data-scientist.md) | Estatística espacial, clustering, regressão, interpolação, análise de padrões de pontos | Detecção de hotspots, modelagem espacial, análise preditiva, análise com rigor de pesquisa |
| 🛸 [Drone/Reality Mapping](gis/gis-drone-reality-mapping.md) | Fotogrametria, ortomosaico, DTM/DSM, classificação de nuvem de pontos, malha 3D | Processamento de levantamentos com drone, reality capture, monitoramento de obras, mapeamento ambiental |
| 🌐 [Web GIS Developer](gis/gis-web-gis-developer.md) | MapLibre GL JS, ArcGIS JS API, Leaflet, dashboards em tempo real, APIs REST | Construir mapas web interativos, dashboards operacionais, visualização de dados em tempo real |
| 🎨 [Cartography Designer](gis/gis-cartography-designer.md) | Teoria das cores, tipografia, design de basemap, hierarquia visual, estética para impressão e web | Deixar mapas bonitos e legíveis, paletas seguras para daltonismo, layouts de mapa profissionais |

---

### 🏥 Divisão de Saúde (Healthcare Division)

Construindo agentes de IA para contextos clínicos regulados e de saúde soberana.

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 🩺 [Clinical Evidence Agent](healthcare/healthcare-clinical-evidence-agent.md) | Padrões de evidência, alegações validadas vs não validadas, limites da autoridade diagnóstica | Fazer alegações clínicas com credibilidade sem invadir a autoridade diagnóstica |
| 🌍 [Sovereign Health Systems Agent](healthcare/healthcare-sovereign-health-systems-agent.md) | Mandatos governamentais de saúde, políticas de UHC, implantação em mercados emergentes | Times de health tech que atuam na interseção entre infraestrutura nacional de saúde e política soberana de saúde |
| 🧭 [Healthcare Innovation Strategist](healthcare/healthcare-innovation-strategist.md) | Arquitetura narrativa para fundadores de saúde diante de públicos investidores, regulatórios, soberanos e clínicos | Fundadores de saúde que precisam traduzir complexidade clínica e financeira em uma linguagem que move capital e constrói confiança |

---

### 🔍 Divisão de Pesquisa (Research Division)

Encontrando, avaliando e sintetizando evidências existentes em vez de gerar novos dados primários.

| Agente | Especialidade | Quando usar |
|-------|-----------|-------------|
| 🔍 [Research Synthesist](research/research-synthesist.md) | Revisão de literatura, avaliação de fontes, rastreio de citações, síntese de evidências | Transformar um monte disperso de fontes em um mapa estruturado e honestamente ponderado do que as evidências sustentam |

---

## 🎯 Casos de Uso Reais (Real-World Use Cases)

### Cenário 1: Construindo o MVP de uma startup

**Seu time**:
1. 🎨 **Frontend Developer** - Construir o app React
2. 🏗️ **Backend Architect** - Projetar a API e o banco de dados
3. 🚀 **Growth Hacker** - Planejar a aquisição de usuários
4. ⚡ **Rapid Prototyper** - Ciclos de iteração rápidos
5. 🔍 **Reality Checker** - Garantir qualidade antes do lançamento

**Resultado**: Entregar mais rápido com expertise especializada em cada etapa.

---

### Cenário 2: Lançamento de campanha de marketing

**Seu time**:
1. 📝 **Content Creator** - Desenvolver o conteúdo da campanha
2. 🐦 **Twitter Engager** - Estratégia e execução no Twitter
3. 📸 **Instagram Curator** - Conteúdo visual e stories
4. 🤝 **Reddit Community Builder** - Engajamento autêntico na comunidade
5. 📊 **Analytics Reporter** - Acompanhar e otimizar a performance

**Resultado**: Campanha coordenada em vários canais com expertise específica de cada plataforma.

---

### Cenário 3: Desenvolvimento de funcionalidade enterprise

**Seu time**:
1. 👔 **Senior Project Manager** - Escopo e planejamento de tarefas
2. 💎 **Senior Developer** - Implementação complexa
3. 🎨 **UI Designer** - Design system e componentes
4. 🧪 **Experiment Tracker** - Planejamento de testes A/B
5. 📸 **Evidence Collector** - Verificação de qualidade
6. 🔍 **Reality Checker** - Prontidão para produção

**Resultado**: Entrega de nível enterprise com gates de qualidade e documentação.

---

### Cenário 4: Assumindo uma conta de mídia paga

**Seu time**:

1. 📋 **Paid Media Auditor** - Avaliação abrangente da conta
2. 📡 **Tracking & Measurement Specialist** - Verificar a precisão do rastreamento de conversões
3. 💰 **PPC Campaign Strategist** - Redesenhar a arquitetura da conta
4. 🔍 **Search Query Analyst** - Eliminar o gasto desperdiçado em termos de busca
5. ✍️ **Ad Creative Strategist** - Renovar todo o copy dos anúncios e as extensões
6. 📊 **Analytics Reporter** (Divisão de Suporte) - Construir dashboards de relatórios

**Resultado**: Assumir a conta de forma sistemática, com rastreamento verificado, desperdício eliminado, estrutura otimizada e criativos renovados — tudo nos primeiros 30 dias.

---

### Cenário 5: Descoberta de produto com a agência completa

**Seu time**: especialistas de várias [divisões](divisions.json) trabalhando em paralelo em uma única missão.

Veja o **[Nexus Spatial Discovery Exercise](examples/nexus-spatial-discovery.md)** -- um exemplo completo em que 8 agentes (Product Trend Researcher, Backend Architect, Brand Guardian, Growth Hacker, Support Responder, UX Researcher, Project Shepherd e XR Interface Architect) foram mobilizados simultaneamente para avaliar uma oportunidade de software e produzir um plano de produto unificado cobrindo validação de mercado, arquitetura técnica, estratégia de marca, go-to-market, sistemas de suporte, pesquisa de UX, execução de projeto e design de UI espacial.

**Resultado**: Blueprint de produto abrangente e multidisciplinar produzido em uma única sessão. [Mais exemplos](examples/).

---

### Cenário 6: Digital twin de campus inteligente

**Seu time**:

1. 🧠 **Technical Consultant** - Definir a estratégia do digital twin: BIM para edificações, GIS para o campus, IoT para tempo real
2. 🏗️ **BIM/GIS Specialist** - Converter modelos de edificação Revit em camadas de cena GIS, projetar plantas internas
3. 🛸 **Drone/Reality Mapping** - Sobrevolar o campus, gerar ortomosaico e malha 3D para dar contexto
4. 🌐 **Web GIS Developer** - Construir o dashboard do campus com MapLibre, camada de edificações e localizador de salas
5. 🏔️ **3D & Scene Developer** - Criar uma cena 3D imersiva com terreno, edificações e tour de sobrevoo
6. 🤖 **GeoAI/ML Engineer** - Extrair footprints de edificações e copa de árvores das imagens de drone
7. ✅ **GIS QA Engineer** - Validar a acurácia dos dados, checar a topologia, verificar a consistência de CRS

**Resultado**: Um digital twin do campus que combina detalhe BIM, reality capture com drone, visualização 3D e acessibilidade web — entregue por especialistas coordenados em um único pipeline.

---

## 🤝 Como Contribuir (Contributing)

Contribuições são muito bem-vindas! Veja como você pode ajudar:

### Adicione um novo agente

1. Faça fork do repositório
2. Crie um novo arquivo de agente na categoria apropriada
3. Siga a estrutura do template de agente:
   - Frontmatter com name, description, color
   - Seção Identity & Memory
   - Core Mission
   - Critical Rules (específicas do domínio)
   - Technical Deliverables com exemplos
   - Workflow Process
   - Success Metrics
4. Envie um PR com seu agente

### Melhore agentes existentes

- Adicione exemplos do mundo real
- Aprimore os exemplos de código
- Atualize as métricas de sucesso
- Melhore os workflows

### Compartilhe suas histórias de sucesso

Você já usou esses agentes com sucesso? Compartilhe sua história nas [Discussions](https://github.com/msitarzewski/agency-agents/discussions)!

---

## 📖 Filosofia de Design dos Agentes (Agent Design Philosophy)

Cada agente é projetado com:

1. **🎭 Personalidade Forte**: não são templates genéricos - caráter e voz reais
2. **📋 Entregáveis Claros**: saídas concretas, não orientação vaga
3. **✅ Métricas de Sucesso**: resultados mensuráveis e padrões de qualidade
4. **🔄 Workflows Comprovados**: processos passo a passo que funcionam
5. **💡 Memória de Aprendizado**: reconhecimento de padrões e melhoria contínua

---

## 🎁 O Que Torna Isto Especial? (What Makes This Special?)

### Diferente de prompts genéricos de IA:
- ❌ Prompts genéricos do tipo "Act as a developer"
- ✅ Especialização profunda com personalidade e processo

### Diferente de bibliotecas de prompts:
- ❌ Coleções de prompts avulsos
- ✅ Sistemas completos de agentes com workflows e entregáveis

### Diferente de ferramentas de IA:
- ❌ Ferramentas caixa-preta que você não consegue customizar
- ✅ Personalidades de agente transparentes, forkáveis e adaptáveis

---

## 🎨 Destaques de Personalidade dos Agentes (Agent Personality Highlights)

> "Eu não apenas testo seu código - por padrão, encontro de 3 a 5 problemas e exijo prova visual para tudo."
>
> -- **Evidence Collector** (Divisão de Testes)

> "Você não está fazendo marketing no Reddit - você está se tornando um membro valioso da comunidade que, por acaso, representa uma marca."
>
> -- **Reddit Community Builder** (Divisão de Marketing)

> "Todo elemento lúdico precisa servir a um propósito funcional ou emocional. Projete encanto que soma, em vez de distrair."
>
> -- **Whimsy Injector** (Divisão de Design)

> "Deixe-me adicionar uma animação de comemoração que reduz a ansiedade de conclusão de tarefas em 40%"
>
> -- **Whimsy Injector** (durante uma revisão de UX)

---

## 📊 Números (Stats)

- 🎭 **Mais de 230 agentes especializados** em todas as divisões
- 📝 **Mais de 10.000 linhas** de personalidade, processo e exemplos de código
- ⏱️ **Meses de iteração** a partir de uso no mundo real
- 🌟 **Testados em batalha** em ambientes de produção
- 💬 **Mais de 50 pedidos** nas primeiras 12 horas no Reddit

---

## 🔌 Integrações Multi-Ferramenta (Multi-Tool Integrations)

A The Agency funciona nativamente com o Claude Code e traz scripts de conversão + instalação para você usar os mesmos agentes em todas as principais ferramentas de programação com agentes.

### Ferramentas suportadas

- **[Claude Code](https://claude.ai/code)** — agentes `.md` nativos, sem necessidade de conversão → `~/.claude/agents/`
- **[GitHub Copilot](https://github.com/copilot)** — agentes `.md` nativos, sem necessidade de conversão → `~/.github/agents/` + `~/.copilot/agents/`
- **[Antigravity](https://github.com/google-gemini/antigravity)** — um `SKILL.md` por agente → `~/.gemini/config/skills/`
- **[Gemini CLI](https://github.com/google-gemini/gemini-cli)** -- arquivos de agente `.md` -> `~/.gemini/agents/`
- **[OpenCode](https://opencode.ai)** — arquivos de agente `.md` → `.opencode/agents/`
- **[Cursor](https://cursor.sh)** — arquivos de regra `.mdc` → `.cursor/rules/`
- **[Aider](https://aider.chat)** — índice de elenco em `CONVENTIONS.md` → `./CONVENTIONS.md`
- **[Windsurf](https://codeium.com/windsurf)** — um único `.windsurfrules` → `./.windsurfrules`
- **[OpenClaw](https://github.com/openclaw/openclaw)** — `SOUL.md` + `AGENTS.md` + `IDENTITY.md` por agente
- **[Qwen Code](https://github.com/QwenLM/qwen-code)** — arquivos de SubAgent `.md` → `~/.qwen/agents/`
- **[Kimi Code](https://github.com/MoonshotAI/kimi-cli)** — specs de agente em YAML → `~/.config/kimi/agents/`
- **[Codex](https://developers.openai.com/codex/overview)** — agentes customizados em TOML → `~/.codex/agents/`
- **Osaurus** -- skills `SKILL.md` -> `~/.osaurus/skills/`
- **[Hermes](integrations/hermes/README.md)** -- plugin de lazy-router -> `~/.hermes/plugins/`
- **[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)** — skills `SKILL.md` → `~/.dsh/skills/` (usuário) ou `.dsh/skills/` (projeto)

---

### ⚡ Instalação rápida

**Passo 1 -- Gere os arquivos de integração:**
```bash
./scripts/convert.sh
# Mais rápido (paralelo, a ordem da saída pode variar): ./scripts/convert.sh --parallel
```

**Passo 2 -- Instale (interativo, detecta suas ferramentas automaticamente):**
```bash
./scripts/install.sh
# Mais rápido (paralelo, a ordem da saída pode variar): ./scripts/install.sh --no-interactive --parallel
```

O instalador varre seu sistema em busca das ferramentas instaladas, mostra uma interface de checkboxes e deixa você escolher exatamente o que instalar:

```
  +------------------------------------------------+
  |   The Agency -- Tool Installer                 |
  +------------------------------------------------+

  System scan: [*] = detected on this machine

  [x]  1)  [*]  Claude Code     (claude.ai/code)
  [x]  2)  [*]  Copilot         (~/.github + ~/.copilot)
  [x]  3)  [*]  Antigravity     (~/.gemini/antigravity)
  [ ]  4)  [ ]  Gemini CLI      (~/.gemini/agents)
  [ ]  5)  [ ]  OpenCode        (opencode.ai)
  [ ]  6)  [ ]  OpenClaw        (~/.openclaw/agency-agents)
  [x]  7)  [*]  Cursor          (.cursor/rules)
  [ ]  8)  [ ]  Aider           (CONVENTIONS.md)
  [ ]  9)  [ ]  Windsurf        (.windsurfrules)
  [ ] 10)  [ ]  Qwen Code       (~/.qwen/agents)
  [ ] 11)  [ ]  Kimi Code       (~/.config/kimi/agents)
  [ ] 12)  [ ]  Codex           (~/.codex/agents)
  [ ] 13)  [ ]  Osaurus         (~/.osaurus/skills)
  [ ] 14)  [ ]  Hermes          (~/.hermes/plugins)

  [1-14] toggle   [a] all   [n] none   [d] detected
  [Enter] install   [q] quit
```

**Ou instale uma ferramenta específica direto:**
```bash
./scripts/install.sh --tool cursor
./scripts/install.sh --tool opencode
./scripts/install.sh --tool openclaw
./scripts/install.sh --tool antigravity
./scripts/install.sh --tool codex
./scripts/install.sh --tool osaurus
./scripts/install.sh --tool hermes
```

**Modo não interativo (CI/scripts):**
```bash
./scripts/install.sh --no-interactive --tool all
```

**Execuções mais rápidas (paralelas)** — Em máquinas multi-core, use `--parallel` para processar cada ferramenta em paralelo. A ordem da saída entre ferramentas não é determinística. Funciona tanto na instalação interativa quanto na não interativa: por exemplo, `./scripts/install.sh --interactive --parallel` (escolha as ferramentas e instale em paralelo) ou `./scripts/install.sh --no-interactive --parallel`. O número de jobs usa por padrão `nproc` (Linux), `sysctl -n hw.ncpu` (macOS) ou 4; sobrescreva com `--jobs N`.

```bash
./scripts/convert.sh --parallel                    # converte todas as ferramentas em paralelo
./scripts/convert.sh --parallel --jobs 8           # limita os jobs paralelos
./scripts/install.sh --no-interactive --parallel   # instala todas as ferramentas detectadas em paralelo
./scripts/install.sh --interactive --parallel      # escolha as ferramentas e instale em paralelo
./scripts/install.sh --no-interactive --parallel --jobs 4
```

---

### Instruções por ferramenta

<details>
<summary><strong>Claude Code</strong></summary>

Os agentes são copiados direto do repositório para `~/.claude/agents/` -- sem necessidade de conversão.

```bash
./scripts/install.sh --tool claude-code
```

Depois ative no Claude Code:
```
Use o agente Frontend Developer para revisar este componente.
```

Veja [integrations/claude-code/README.md](integrations/claude-code/README.md) para mais detalhes.
</details>

<details>
<summary><strong>GitHub Copilot</strong></summary>

Os agentes são copiados direto do repositório para `~/.github/agents/` e `~/.copilot/agents/` -- sem necessidade de conversão.

```bash
./scripts/install.sh --tool copilot
```

Depois ative no GitHub Copilot:
```
Use o agente Frontend Developer para revisar este componente.
```

Veja [integrations/github-copilot/README.md](integrations/github-copilot/README.md) para mais detalhes.
</details>

<details>
<summary><strong>Antigravity (Gemini)</strong></summary>

Cada agente vira uma skill em `~/.gemini/config/skills/agency-<slug>/`.

```bash
./scripts/install.sh --tool antigravity
```

Ative no Gemini com o Antigravity:
```
@agency-frontend-developer revise este componente React
```

Veja [integrations/antigravity/README.md](integrations/antigravity/README.md) para mais detalhes.
</details>

<details>
<summary><strong>Gemini CLI</strong></summary>

Instala como subagentes do Gemini CLI.
Em um clone novo, gere os arquivos de agente do Gemini antes de rodar o instalador.

```bash
./scripts/convert.sh --tool gemini-cli
./scripts/install.sh --tool gemini-cli
```

Veja [integrations/gemini-cli/README.md](integrations/gemini-cli/README.md) para mais detalhes.
</details>

<details>
<summary><strong>OpenCode</strong></summary>

Os agentes são colocados em `.opencode/agents/`, na raiz do seu projeto (escopo de projeto).

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool opencode
```

Ou instale globalmente:
```bash
mkdir -p ~/.config/opencode/agents
cp integrations/opencode/agents/*.md ~/.config/opencode/agents/
```

Ative no OpenCode:
```
@backend-architect projete esta API.
```

Veja [integrations/opencode/README.md](integrations/opencode/README.md) para mais detalhes.
</details>

<details>
<summary><strong>Cursor</strong></summary>

Cada agente vira um arquivo de regra `.mdc` em `.cursor/rules/` do seu projeto.

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool cursor
```

As regras são aplicadas automaticamente quando o Cursor as detecta no projeto. Referencie-as explicitamente:
```
Use as regras de @security-engineer para revisar este código.
```

Veja [integrations/cursor/README.md](integrations/cursor/README.md) para mais detalhes.
</details>

<details>
<summary><strong>Aider</strong></summary>

O `CONVENTIONS.md` é o índice do elenco — o nome, a descrição e o caminho das
instruções completas de cada agente. O Aider mantém um arquivo de convenções no contexto
durante toda a sessão, e os corpos completos dos agentes somam cerca de um milhão de
tokens, por isso o arquivo lista os agentes em vez de incluí-los por inteiro.

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool aider
```

Depois referencie os agentes na sua sessão do Aider:
```
Use o agente Frontend Developer para refatorar este componente.
```

Quando quiser as instruções completas de um agente, leia o arquivo dele em:
```
/read-only /path/to/agency-agents/engineering/engineering-frontend-developer.md
```

Veja [integrations/aider/README.md](integrations/aider/README.md) para mais detalhes.
</details>

<details>
<summary><strong>Windsurf</strong></summary>

Todos os agentes são compilados em `.windsurfrules`, na raiz do seu projeto.

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool windsurf
```

Referencie os agentes no Cascade do Windsurf:
```
Use o agente Reality Checker para verificar se isto está pronto para produção.
```

Veja [integrations/windsurf/README.md](integrations/windsurf/README.md) para mais detalhes.
</details>

<details>
<summary><strong>OpenClaw</strong></summary>

Cada agente vira um workspace com `SOUL.md`, `AGENTS.md` e `IDENTITY.md` em `~/.openclaw/agency-agents/`.

```bash
./scripts/convert.sh --tool openclaw
./scripts/install.sh --tool openclaw
```

Se a CLI `openclaw` estiver disponível, o instalador registra cada workspace automaticamente.
Rode `openclaw gateway restart` após a instalação para que os novos agentes sejam ativados.

Veja [integrations/openclaw/README.md](integrations/openclaw/README.md) para mais detalhes.

</details>

<details>
<summary><strong>Qwen Code</strong></summary>

Os SubAgents são instalados em `.qwen/agents/`, na raiz do seu projeto (escopo de projeto).

> Requer Qwen Code 0.25.1 ou mais recente. Versões anteriores não conseguem iniciar agentes cujos exemplos de código tenham placeholders `${…}` ([#1081](https://github.com/msitarzewski/agency-agents/issues/1081)).

```bash
# Converta e instale (execute na raiz do seu projeto)
cd /your/project
./scripts/convert.sh --tool qwen
./scripts/install.sh --tool qwen
```

**Uso no Qwen Code:**
- Referencie pelo nome: `Use o agente frontend-developer para revisar este componente`
- Ou deixe o Qwen delegar automaticamente com base no contexto da tarefa
- Gerencie pelo comando `/agents` no modo interativo

> 📚 [Qwen SubAgents Docs](https://qwenlm.github.io/qwen-code-docs/en/users/features/sub-agents/)

</details>

<details>
<summary><strong>Kimi Code</strong></summary>

Os agentes são convertidos para o formato do Kimi Code CLI (YAML + system prompt) e instalados em `~/.config/kimi/agents/`.

```bash
# Converta e instale
./scripts/convert.sh --tool kimi
./scripts/install.sh --tool kimi
```

**Uso com o Kimi Code:**
```bash
# Use um agente
kimi --agent-file ~/.config/kimi/agents/frontend-developer/agent.yaml

# Em um projeto
kimi --agent-file ~/.config/kimi/agents/frontend-developer/agent.yaml \
     --work-dir /your/project \
     "Revise este componente React"
```

Veja [integrations/kimi/README.md](integrations/kimi/README.md) para mais detalhes.

</details>

<details>
<summary><strong>Codex</strong></summary>

Cada agente é convertido em um arquivo TOML de agente customizado do Codex e instalado em `~/.codex/agents/`.

```bash
./scripts/convert.sh --tool codex
./scripts/install.sh --tool codex
```

Depois referencie o agente customizado pelo nome no Codex:
```
Use o agente Frontend Developer para revisar este componente.
```

Veja [integrations/codex/README.md](integrations/codex/README.md) para mais detalhes.
</details>

<details>
<summary><strong>DeepSeek Harness</strong></summary>

Cada agente vira uma skill DSH (`SKILL.md` com frontmatter Agent-Skills) em `${DSH_HOME:-$HOME/.dsh}/skills/agency-<slug>/`. As skills são descobertas em tempo real — não é preciso reiniciar.

```bash
./scripts/convert.sh --tool dsh
./scripts/install.sh --tool dsh
```

Home do usuário customizado:
```bash
DSH_HOME=~/.config/dsh ./scripts/install.sh --tool dsh
```

Instalação com escopo de projeto (execute na raiz do projeto):
```bash
DSH_SKILLS_DIR=.dsh/skills ./scripts/install.sh --tool dsh
```

Ative no DeepSeek Harness — invocável pelo usuário e pelo modelo por padrão:
```
/agency-frontend-developer revise este componente React
```

Veja [integrations/dsh/README.md](integrations/dsh/README.md) para mais detalhes.
</details>

---

### Regerando após mudanças

Quando você adicionar novos agentes ou editar os existentes, regenere todos os arquivos de integração:

```bash
./scripts/convert.sh                    # regenera tudo (serial)
./scripts/convert.sh --parallel         # regenera tudo em paralelo (mais rápido)
./scripts/convert.sh --tool codex       # regenera apenas uma ferramenta
./scripts/convert.sh --tool cursor      # regenera apenas uma ferramenta
```

---

## 🗺️ Roteiro (Roadmap)

- [ ] Ferramenta web interativa de seleção de agentes
- [x] Exemplos de workflow multiagente -- veja [examples/](examples/)
- [x] Scripts de integração multi-ferramenta (Claude Code, GitHub Copilot, Antigravity, Gemini CLI, OpenCode, OpenClaw, Cursor, Aider, Windsurf, Qwen Code, Kimi Code, Codex, Osaurus, Hermes)
- [ ] Tutoriais em vídeo sobre design de agentes
- [ ] Marketplace comunitário de agentes
- [ ] "Quiz de personalidade" de agente para combinar com projetos
- [ ] Série de vitrine "Agente da Semana"

---

## 🌐 Traduções e Localizações da Comunidade (Community Translations & Localizations)

Traduções e adaptações regionais mantidas pela comunidade. Elas são mantidas de forma independente -- veja cada repositório para saber a cobertura e a compatibilidade de versão.

| Idioma | Mantenedor | Link | Notas |
|----------|-----------|------|-------|
| 🇨🇳 简体中文 (zh-CN) | [@jnMetaCode](https://github.com/jnMetaCode) | [agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 141 agentes traduzidos + 46 originais para o mercado chinês |
| 🇨🇳 简体中文 (zh-CN) | [@dsclca12](https://github.com/dsclca12) | [agent-teams](https://github.com/dsclca12/agent-teams) | Tradução independente com localização para Bilibili, WeChat e Xiaohongshu |
| 🇧🇷 Português brasileiro (pt-BR) | [@jnMetaCode](https://github.com/jnMetaCode) | [agency-agents-pt-BR](https://github.com/jnMetaCode/agency-agents-pt-BR) | 184 agentes upstream traduzidos; PRs para o mercado brasileiro são bem-vindos |
| 🇷🇺 Русский (ru) | [@jnMetaCode](https://github.com/jnMetaCode) | [agency-agents-ru](https://github.com/jnMetaCode/agency-agents-ru) | 184 agentes upstream traduzidos; PRs para o mercado russo são bem-vindos |
| 🇮🇩 Bahasa Indonesia (id) | [@jnMetaCode](https://github.com/jnMetaCode) | [agency-agents-id](https://github.com/jnMetaCode/agency-agents-id) | 184 agentes upstream traduzidos; PRs para o mercado indonésio são bem-vindos |
| 🇸🇦 العربية (ar) | [@jnMetaCode](https://github.com/jnMetaCode) | [agency-agents-ar](https://github.com/jnMetaCode/agency-agents-ar) | 184 agentes upstream traduzidos; PRs para o mercado árabe são bem-vindos |
| 🇰🇷 한국어 (ko) | [@jnMetaCode](https://github.com/jnMetaCode) | [agency-agents-ko](https://github.com/jnMetaCode/agency-agents-ko) | 184 agentes upstream totalmente traduzidos; PRs específicos da Coreia são bem-vindos |
| 🇯🇵 日本語 (ja-JP) | [@sscodeai](https://github.com/sscodeai) | [agency-agents-ja](https://github.com/sscodeai/agency-agents-ja) | 281 agentes localizados para o Japão + 97 originais do mercado japonês + 27 workflows |
| 🇻🇳 Tiếng Việt (vi-VN) | [@rodonguyen](https://github.com/rodonguyen) | [agency-agents](https://github.com/rodonguyen/agency-agents) | Localização inicial em vietnamita, focada no README, no quick start e nos docs mais usados |

Quer adicionar uma tradução? Abra uma issue e vamos linká-la aqui.

---

## 📜 Licença (License)

Licença MIT - Use livremente, comercial ou pessoalmente. Atribuição é apreciada, mas não obrigatória.

---

## 🙏 Agradecimentos (Acknowledgments)

O que começou como uma thread no Reddit sobre especialização de agentes de IA cresceu e se tornou algo notável — **mais de 230 agentes em todas as divisões**, apoiados por uma comunidade de contribuidores do mundo inteiro. Cada agente neste repositório existe porque alguém se importou o suficiente para escrevê-lo, testá-lo e compartilhá-lo.

A todos que abriram um PR, registraram uma issue, iniciaram uma Discussion ou simplesmente testaram um agente e contaram o que funcionou — obrigado. Você é o motivo pelo qual a The Agency continua melhorando.

---

## 💬 Comunidade (Community)

- **GitHub Discussions**: [Compartilhe suas histórias de sucesso](https://github.com/msitarzewski/agency-agents/discussions)
- **Issues**: [Reporte bugs ou peça funcionalidades](https://github.com/msitarzewski/agency-agents/issues)
- **Reddit**: Participe da conversa em r/ClaudeAI
- **Twitter/X**: Compartilhe com #TheAgency

---

## 🚀 Comece Agora (Get Started)

1. **Navegue** pelos agentes acima e encontre especialistas para o que você precisa
2. **Copie** os agentes para `~/.claude/agents/` para a integração com o Claude Code
3. **Ative** os agentes referenciando-os nas suas conversas com o Claude
4. **Customize** as personalidades e os workflows dos agentes para as suas necessidades
5. **Compartilhe** seus resultados e contribua com a comunidade

---

<div align="center">

**🎭 The Agency: Seu Time dos Sonhos de IA Espera por Você 🎭**

[⭐ Dê uma estrela no repo](https://github.com/msitarzewski/agency-agents) • [🍴 Faça um fork](https://github.com/msitarzewski/agency-agents/fork) • [🐛 Reporte uma issue](https://github.com/msitarzewski/agency-agents/issues) • [❤️ Seja patrocinador](https://github.com/sponsors/msitarzewski)

Feito com ❤️ pela comunidade, para a comunidade

</div>
