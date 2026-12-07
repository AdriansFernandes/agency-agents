# Workflow Multiagente: MVP de Startup

> Um exemplo passo a passo de como coordenar vários agentes para ir da ideia ao MVP publicado.

## O Cenário (The Scenario)

Você está construindo um MVP SaaS — uma ferramenta de retrospectiva de equipe para times remotos. Você tem 4 semanas para publicar um produto funcional com cadastro de usuários, uma feature central e uma landing page.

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
```

**Passo 2 — Ative o UX Researcher (em paralelo)**

```
Activate UX Researcher.

I'm building a team retrospective tool for remote teams (5-20 people).
Competitors: EasyRetro, Retrium, Parabol.

Run a quick competitive analysis and identify:
1. What features are table stakes
2. Where competitors fall short
3. One differentiator we could own

Output a 1-page research brief.
```

**Passo 3 — Repasse para o Backend Architect**

```
Activate Backend Architect.

Here's our sprint plan: [paste Sprint Prioritizer output]
Here's our research brief: [paste UX Researcher output]

Design the API and database schema for RetroBoard.
Stack: Node.js, Express, PostgreSQL, Socket.io for real-time.

Deliver:
1. Database schema (SQL)
2. REST API endpoints list
3. WebSocket events for real-time board updates
4. Auth strategy recommendation
```

### Semana 2: construir as features centrais

**Passo 4 — Ative o Frontend Developer + Rapid Prototyper**

```
Activate Frontend Developer.

Here's the API spec: [paste Backend Architect output]

Build the RetroBoard React app:
- Stack: React, TypeScript, Tailwind, Socket.io-client
- Pages: Login, Dashboard, Board view
- Components: RetroCard, VoteButton, ActionItem, BoardColumn

Start with the Board view — it's the core experience.
Focus on real-time: when one user adds a card, everyone sees it.
```

**Passo 5 — Reality Check no meio do caminho**

```
Activate Reality Checker.

We're at week 2 of a 4-week MVP build for RetroBoard.

Here's what we have so far:
- Database schema: [paste]
- API endpoints: [paste]
- Frontend components: [paste]

Evaluate:
1. Can we realistically ship in 2 more weeks?
2. What should we cut to make the deadline?
3. Any technical debt that will bite us at launch?
```

### Semana 3: polimento + landing page

**Passo 6 — O Frontend Developer continua, o Growth Hacker começa**

```
Activate Growth Hacker.

Product: RetroBoard — team retrospective tool, launching in 1 week.
Target: Engineering managers and scrum masters at remote-first companies.
Budget: $0 (organic launch only).

Create a launch plan:
1. Landing page copy (hero, features, CTA)
2. Launch channels (Product Hunt, Reddit, Hacker News, Twitter)
3. Day-by-day launch sequence
4. Metrics to track in week 1
```

### Semana 4: lançamento

**Passo 7 — Reality Check final**

```
Activate Reality Checker.

RetroBoard is ready to launch. Evaluate production readiness:

- Live URL: [url]
- Test accounts created: yes
- Error monitoring: Sentry configured
- Database backups: daily automated

Run through the launch checklist and give a GO / NO-GO decision.
Require evidence for each criterion.
```

## Padrões-Chave (Key Patterns)

1. **Handoffs sequenciais**: a saída de cada agente vira a entrada do próximo
2. **Trabalho em paralelo**: UX Researcher e Sprint Prioritizer podem rodar simultaneamente na Semana 1
3. **Gates de qualidade**: Reality Checker no meio do caminho e antes do lançamento evita publicar código quebrado
4. **Passagem de contexto**: sempre cole as saídas dos agentes anteriores no próximo prompt — os agentes não compartilham memória

## Dicas (Tips)

- Copie e cole as saídas dos agentes entre os passos — não resuma, use a saída completa
- Se o Reality Checker apontar um problema, volte ao especialista relevante para corrigi-lo
- Tenha o agente Orchestrator em mente para automatizar este fluxo quando você estiver confortável com a versão manual
