# 🚀 Runbook: Construção de MVP de Startup

> **Modo**: NEXUS-Sprint | **Duração**: 4-6 semanas | **Agentes**: 18-22

---

## Cenário (Scenario)

Você está construindo um MVP de startup — um produto novo que precisa validar product-market fit rapidamente. Velocidade importa, mas qualidade também. Você precisa ir da ideia ao produto no ar, com usuários reais, em 4-6 semanas.

## Equipe de Agentes (Agent Roster)

### Equipe Principal (Sempre Ativa)
| Agente | Papel |
|-------|------|
| Agents Orchestrator | Controlador do pipeline |
| Senior Project Manager | Conversão de especificação em tarefas |
| Sprint Prioritizer | Gestão do backlog |
| UX Architect | Fundação técnica |
| Frontend Developer | Implementação de UI |
| Backend Architect | API e banco de dados |
| DevOps Automator | CI/CD e deploy |
| Evidence Collector | QA em cada tarefa |
| Reality Checker | Gate final de qualidade |

### Equipe de Crescimento (Ativada na Semana 3+)
| Agente | Papel |
|-------|------|
| Growth Hacker | Estratégia de aquisição |
| Content Creator | Conteúdo de lançamento |
| Social Media Strategist | Campanha social |

### Equipe de Suporte (Conforme a Necessidade)
| Agente | Papel |
|-------|------|
| Brand Guardian | Identidade de marca |
| Analytics Reporter | Métricas e dashboards |
| Rapid Prototyper | Experimentos rápidos de validação |
| AI Engineer | Se o produto incluir funcionalidades de IA |
| Performance Benchmarker | Testes de carga antes do lançamento |
| Infrastructure Maintainer | Configuração de produção |

## Execução Semana a Semana (Week-by-Week Execution)

### Semana 1: Descoberta + Arquitetura (Fases 0 + 1 compactadas)

```
Dia 1-2: Descoberta Compactada
├── Trend Researcher → Varredura competitiva rápida (1 dia, sem relatório completo)
├── UX Architect → Wireframes dos principais fluxos de usuário
└── Senior Project Manager → Converter a especificação em lista de tarefas

Dia 3-4: Arquitetura
├── UX Architect → CSS design system + arquitetura de componentes
├── Backend Architect → Arquitetura de sistemas + schema de banco de dados
├── Brand Guardian → Fundação de marca rápida (cores, tipografia, voz)
└── Sprint Prioritizer → Backlog pontuado por RICE + plano de sprint

Dia 5: Configuração da Fundação
├── DevOps Automator → Pipeline CI/CD + ambientes
├── Frontend Developer → Estruturação do projeto
├── Backend Architect → Banco de dados + scaffold de API
└── Gate de Qualidade: Architecture Package aprovado
```

### Semana 2-3: Construção do Núcleo (Fases 2 + 3)

```
Sprint 1 (Semana 2):
├── Agents Orchestrator gerencia o loop Dev↔QA
├── Frontend Developer → UI principal (auth, telas principais, navegação)
├── Backend Architect → API principal (auth, CRUD, lógica de negócio)
├── Evidence Collector → QA em cada tarefa concluída
├── AI Engineer → Funcionalidades de ML, se aplicável
└── Revisão de sprint no fim da semana

Sprint 2 (Semana 3):
├── Continuar o loop Dev↔QA para as funcionalidades restantes
├── Growth Hacker → Desenhar mecânicas virais + sistema de indicação
├── Content Creator → Iniciar a criação do conteúdo de lançamento
├── Analytics Reporter → Configurar acompanhamento e dashboards
└── Revisão de sprint no fim da semana
```

### Semana 4: Polimento + Hardening (Fase 4)

```
Dia 1-2: Sprint de Qualidade
├── Evidence Collector → Conjunto completo de screenshots
├── Performance Benchmarker → Testes de carga
├── Frontend Developer → Corrigir problemas de QA
├── Backend Architect → Corrigir problemas de API
└── Brand Guardian → Auditoria de consistência de marca

Dia 3-4: Checagem da Realidade
├── Reality Checker → Teste final de integração
├── Infrastructure Maintainer → Prontidão para produção
└── DevOps Automator → Preparação do deploy em produção

Dia 5: Decisão do Gate
├── Veredito do Reality Checker
├── SE NEEDS WORK: ciclo rápido de correções (2-3 dias)
├── SE READY: prosseguir para o lançamento
└── Executive Summary Generator → Briefing para as partes interessadas
```

### Semana 5-6: Lançamento + Crescimento (Fase 5)

```
Semana 5: Lançamento
├── DevOps Automator → Deploy em produção
├── Growth Hacker → Ativar canais de aquisição
├── Content Creator → Publicar o conteúdo de lançamento
├── Social Media Strategist → Campanha multiplataforma
├── Analytics Reporter → Monitoramento em tempo real
└── Support Responder → Suporte aos usuários ativo

Semana 6: Otimização
├── Growth Hacker → Analisar e otimizar os canais
├── Feedback Synthesizer → Coletar feedback inicial dos usuários
├── Experiment Tracker → Iniciar testes A/B
├── Analytics Reporter → Análise da Semana 1
└── Sprint Prioritizer → Planejar o sprint de iteração
```

## Decisões-Chave (Key Decisions)

| Ponto de Decisão | Quando | Quem Decide |
|---------------|------|-------------|
| Go/No-Go do conceito | Fim do Dia 2 | Studio Producer |
| Aprovação da arquitetura | Fim do Dia 4 | Senior Project Manager |
| Escopo de funcionalidades do MVP | Planejamento de sprint | Sprint Prioritizer |
| Prontidão para produção | Semana 4, Dia 5 | Reality Checker |
| Timing do lançamento | Após READY do Reality Checker | Studio Producer |

## Critérios de Sucesso (Success Criteria)

| Métrica | Meta |
|--------|--------|
| Tempo até o produto no ar | ≤ 6 semanas |
| Funcionalidades principais concluídas | 100% do escopo do MVP |
| Primeiros usuários integrados | Dentro de 48 horas após o lançamento |
| Uptime do sistema | > 99% na primeira semana |
| Feedback de usuários coletado | ≥ 50 respostas nas primeiras 2 semanas |

## Armadilhas Comuns e Mitigações (Common Pitfalls & Mitigations)

| Armadilha | Mitigação |
|---------|-----------|
| Scope creep durante a construção | O Sprint Prioritizer aplica MoSCoW — "Won't" significa que não entra |
| Over-engineering para escala | Mentalidade de Rapid Prototyper — validar primeiro, escalar depois |
| Pular o QA por velocidade | O Evidence Collector roda em TODAS as tarefas — sem exceções |
| Lançar sem monitoramento | O Infrastructure Maintainer configura o monitoramento na Semana 1 |
| Nenhum mecanismo de feedback | Analytics + coleta de feedback já no Sprint 1 |
