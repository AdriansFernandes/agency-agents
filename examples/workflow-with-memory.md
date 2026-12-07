# Workflow Multiagente: MVP de Startup com Memória Persistente

> O mesmo workflow de MVP de startup de [workflow-startup-mvp.md](workflow-startup-mvp.md), mas com um servidor de memória MCP cuidando do estado entre os agentes. Chega de handoffs por copiar e colar.

## O Problema dos Handoffs Manuais (The Problem with Manual Handoffs)

No workflow padrão, cada transição de agente para agente se parece com isto:

```
Activate Backend Architect.

Here's our sprint plan: [paste Sprint Prioritizer output]
Here's our research brief: [paste UX Researcher output]

Design the API and database schema for RetroBoard.
...
```

Você é a cola. Você copia e cola saídas entre os agentes, controla o que já foi feito e torce para não perder contexto no caminho. Funciona em projetos pequenos, mas desmorona quando:

- As sessões expiram e você perde a saída
- Vários agentes precisam do mesmo contexto
- O QA falha e você precisa voltar a um estado anterior
- O projeto se estende por dias ou semanas em muitas sessões

## A Solução (The Fix)

Com um servidor de memória MCP instalado, os agentes guardam suas entregas na memória e recuperam automaticamente o que precisam. Os handoffs passam a ser:

```
Activate Backend Architect.

Project: RetroBoard. Recall previous context for this project
and design the API and database schema.
```

O agente busca na memória o contexto do RetroBoard, encontra o plano de sprint e o brief de pesquisa guardados pelos agentes anteriores e continua a partir dali.

## Configuração (Setup)

Instale qualquer servidor de memória compatível com MCP que suporte as operações `remember`, `recall` e `rollback`. Veja [integrations/mcp-memory/README.md](../integrations/mcp-memory/README.md) para a configuração.

## O Cenário (The Scenario)

O mesmo do workflow padrão: uma ferramenta SaaS de retrospectiva de equipe (RetroBoard), 4 semanas até o MVP, um desenvolvedor solo.

## Equipe de Agentes (Agent Team)

| Agent | Role in this workflow |
|-------|---------------------|
| Sprint Prioritizer | Break the project into weekly sprints |
| UX Researcher | Validate the idea with quick user interviews |
| Backend Architect | Design the API and data model |
| Frontend Developer | Build the React app |
| Rapid Prototyper | Get the first version running fast |
| Growth Hacker | Plan launch strategy while building |
| Reality Checker | Gate each milestone before moving on |

Cada agente tem uma seção Memory Integration no seu prompt (veja [integrations/mcp-memory/README.md](../integrations/mcp-memory/README.md) para saber como adicioná-la).

## O Workflow (The Workflow)

### Semana 1: descoberta + arquitetura

**Passo 1 — Ative o Sprint Prioritizer**

```
Activate Sprint Prioritizer.

Project: RetroBoard — a real-time team retrospective tool for remote teams.
Timeline: 4 weeks to MVP launch.
Core features: user auth, create retro boards, add cards, vote, action items.
Constraints: solo developer, React + Node.js stack, deploy to Vercel + Railway.

Break this into 4 weekly sprints with clear deliverables and acceptance criteria.
Remember your sprint plan tagged for this project when done.
```

O Sprint Prioritizer produz o plano de sprint e o guarda na memória com as tags `sprint-prioritizer`, `retroboard` e `sprint-plan`.

**Passo 2 — Ative o UX Researcher (em paralelo)**

```
Activate UX Researcher.

I'm building a team retrospective tool for remote teams (5-20 people).
Competitors: EasyRetro, Retrium, Parabol.

Run a quick competitive analysis and identify:
1. What features are table stakes
2. Where competitors fall short
3. One differentiator we could own

Output a 1-page research brief. Remember it tagged for this project when done.
```

O UX Researcher guarda o brief de pesquisa com as tags `ux-researcher`, `retroboard` e `research-brief`.

**Passo 3 — Repasse para o Backend Architect**

```
Activate Backend Architect.

Project: RetroBoard. Recall the sprint plan and research brief from previous agents.
Stack: Node.js, Express, PostgreSQL, Socket.io for real-time.

Design:
1. Database schema (SQL)
2. REST API endpoints list
3. WebSocket events for real-time board updates
4. Auth strategy recommendation

Remember each deliverable tagged for this project and for the frontend-developer.
```

O Backend Architect recupera automaticamente da memória o plano de sprint e o brief de pesquisa. Sem copiar e colar. Ele guarda o schema e a especificação da API com as tags `backend-architect`, `retroboard`, `api-spec` e `frontend-developer`.

### Semana 2: construir as features centrais

**Passo 4 — Ative o Frontend Developer + Rapid Prototyper**

```
Activate Frontend Developer.

Project: RetroBoard. Recall the API spec and schema from the Backend Architect.

Build the RetroBoard React app:
- Stack: React, TypeScript, Tailwind, Socket.io-client
- Pages: Login, Dashboard, Board view
- Components: RetroCard, VoteButton, ActionItem, BoardColumn

Start with the Board view — it's the core experience.
Focus on real-time: when one user adds a card, everyone sees it.
Remember your progress tagged for this project.
```

O Frontend Developer puxa a especificação da API da memória e constrói sobre ela.

**Passo 5 — Reality Check no meio do caminho**

```
Activate Reality Checker.

Project: RetroBoard. We're at week 2 of a 4-week MVP build.

Recall all deliverables from previous agents for this project.

Evaluate:
1. Can we realistically ship in 2 more weeks?
2. What should we cut to make the deadline?
3. Any technical debt that will bite us at launch?

Remember your verdict tagged for this project.
```

O Reality Checker tem visibilidade completa de tudo o que foi produzido até aqui — plano de sprint, brief de pesquisa, schema, especificação da API e progresso do frontend — sem que você precise coletar e colar tudo.

### Semana 3: polimento + landing page

**Passo 6 — O Frontend Developer continua, o Growth Hacker começa**

```
Activate Growth Hacker.

Product: RetroBoard — team retrospective tool, launching in 1 week.
Target: Engineering managers and scrum masters at remote-first companies.
Budget: $0 (organic launch only).

Recall the project context and Reality Checker's verdict.

Create a launch plan:
1. Landing page copy (hero, features, CTA)
2. Launch channels (Product Hunt, Reddit, Hacker News, Twitter)
3. Day-by-day launch sequence
4. Metrics to track in week 1

Remember the launch plan tagged for this project.
```

### Semana 4: lançamento

**Passo 7 — Reality Check final**

```
Activate Reality Checker.

Project: RetroBoard, ready to launch.

Recall all project context, previous verdicts, and the launch plan.

Evaluate production readiness:
- Live URL: [url]
- Test accounts created: yes
- Error monitoring: Sentry configured
- Database backups: daily automated

Run through the launch checklist and give a GO / NO-GO decision.
Require evidence for each criterion.
```

### Quando o QA falha: rollback

No workflow padrão, quando o Reality Checker rejeita uma entrega, você volta ao agente responsável e tenta explicar o que deu errado. Com memória, o ciclo de recuperação é mais enxuto:

```
Activate Backend Architect.

Project: RetroBoard. The Reality Checker flagged issues with the API design.
Recall the Reality Checker's feedback and your previous API spec.
Roll back to your last known-good schema and address the specific issues raised.
Remember the updated deliverables when done.
```

O Backend Architect consegue ver exatamente o que o Reality Checker apontou, recuperar seu próprio trabalho anterior, voltar a um checkpoint e produzir uma correção — tudo sem que você controle versões manualmente.

## Antes e Depois (Before and After)

| Aspect | Standard Workflow | With Memory |
|--------|------------------|-------------|
| **Handoffs** | Copy-paste full output between agents | Agents recall what they need automatically |
| **Context loss** | Session timeouts lose everything | Memories persist across sessions |
| **Multi-agent context** | Manually compile context from N agents | Agent searches memory for project tag |
| **QA failure recovery** | Manually describe what went wrong | Agent recalls feedback + rolls back |
| **Multi-day projects** | Re-establish context every session | Agent picks up where it left off |
| **Setup required** | None | Install an MCP memory server |

## Padrões-Chave (Key Patterns)

1. **Marque tudo com o nome do projeto**: é isso que faz o recall funcionar. Toda memória recebe a tag `retroboard` (ou o que for o seu projeto).
2. **Marque as entregas para o agente receptor**: quando o Backend Architect termina uma especificação de API, ele marca a memória com `frontend-developer` para que o Frontend Developer a encontre no recall.
3. **O Reality Checker ganha visibilidade completa**: como todos os agentes guardam seu trabalho na memória, o Reality Checker consegue recuperar tudo do projeto sem que você compile nada.
4. **O rollback substitui o desfazer manual**: quando algo falha, volte ao último checkpoint em vez de tentar descobrir o que mudou.

## Dicas (Tips)

- Você não precisa modificar todos os agentes de uma vez. Comece adicionando Memory Integration aos agentes que mais usa e expanda a partir daí.
- As instruções de memória são prompts, não código. O LLM as interpreta e chama as ferramentas MCP conforme necessário. Você pode ajustar o texto ao seu estilo.
- Qualquer servidor de memória compatível com MCP que suporte as ferramentas `remember`, `recall`, `rollback` e `search` funciona com este workflow.
