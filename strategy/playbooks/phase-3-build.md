# 🔨 Playbook da Fase 3 — Construção e Iteração

> **Duração**: 2-12 semanas (varia conforme o escopo) | **Agentes**: 15-30+ | **Responsável pelo Gate**: Agents Orchestrator

---

## Objetivo (Objective)

Implemente todas as funcionalidades por meio de loops contínuos Dev↔QA. Cada tarefa é validada antes de a próxima começar. É aqui que o grosso do trabalho acontece — e onde a orquestração do NEXUS entrega o maior valor.

## Pré-Condições (Pre-Conditions)

- [ ] Gate de Qualidade da Fase 2 aprovado (fundação verificada)
- [ ] Backlog do Sprint Prioritizer disponível com pontuações RICE
- [ ] Pipeline CI/CD operacional
- [ ] Design system e biblioteca de componentes prontos
- [ ] Scaffold de API com sistema de auth pronto

## O Loop Dev↔QA — Mecânica Central (The Dev↔QA Loop — Core Mechanic)

O Agents Orchestrator gerencia cada tarefa por meio deste ciclo:

```
PARA CADA tarefa NO sprint_backlog (ordenadas por pontuação RICE):

  1. ATRIBUIR a tarefa ao Agente Desenvolvedor adequado (ver matriz de atribuição)
  2. O Desenvolvedor IMPLEMENTA a tarefa
  3. O Evidence Collector TESTA a tarefa
     - Screenshots visuais (desktop, tablet, mobile)
     - Verificação funcional contra os critérios de aceite
     - Checagem de consistência de marca
  4. SE veredito == PASS:
       Marcar tarefa como concluída
       Avançar para a próxima tarefa
     SENÃO SE veredito == FAIL E tentativas < 3:
       Enviar feedback de QA ao Desenvolvedor
       O Desenvolvedor CORRIGE os problemas específicos
       Voltar ao passo 3
     SENÃO SE tentativas >= 3:
       ESCALAR para o Agents Orchestrator
       O Orchestrator decide: reatribuir, decompor, adiar ou aceitar
  5. ATUALIZAR o relatório de status do pipeline
```

## Matriz de Atribuição de Agentes (Agent Assignment Matrix)

### Atribuição Primária de Desenvolvedores

| Categoria de Tarefa | Agente Primário | Agente Reserva | Agente de QA |
|--------------|--------------|-------------|----------|
| **UI React/Vue/Angular** | Frontend Developer | Rapid Prototyper | Evidence Collector |
| **API REST/GraphQL** | Backend Architect | Senior Developer | API Tester |
| **Operações de banco de dados** | Backend Architect | — | API Tester |
| **Mobile (iOS/Android)** | Mobile App Builder | — | Evidence Collector |
| **Modelo/pipeline de ML** | AI Engineer | — | Test Results Analyzer |
| **CI/CD/Infraestrutura** | DevOps Automator | Infrastructure Maintainer | Performance Benchmarker |
| **Funcionalidade premium/complexa** | Senior Developer | Backend Architect | Evidence Collector |
| **Protótipo rápido/POC** | Rapid Prototyper | Frontend Developer | Evidence Collector |
| **WebXR/imersivo** | XR Immersive Developer | — | Evidence Collector |
| **visionOS** | visionOS Spatial Engineer | macOS Spatial/Metal Engineer | Evidence Collector |
| **Controles de cockpit** | XR Cockpit Interaction Specialist | XR Interface Architect | Evidence Collector |
| **Ferramentas CLI/terminal** | Terminal Integration Specialist | — | API Tester |
| **Inteligência de código** | LSP/Index Engineer | — | Test Results Analyzer |
| **Otimização de desempenho** | Performance Benchmarker | Infrastructure Maintainer | Performance Benchmarker |

### Suporte Especializado (ativado conforme a necessidade)

| Especialista | Quando Ativar | Gatilho |
|-----------|-----------------|---------|
| UI Designer | O componente precisa de refinamento visual | O desenvolvedor pede orientação de design |
| Whimsy Injector | A funcionalidade precisa de encanto/personalidade | A revisão de UX identifica uma oportunidade |
| Visual Storyteller | É necessário conteúdo de narrativa visual | O conteúdo exige ativos visuais |
| Brand Guardian | Há preocupação com consistência de marca | O QA encontra desvio de marca |
| XR Interface Architect | É necessário design de interação espacial | A funcionalidade XR exige orientação de UX |
| Analytics Reporter | É necessária análise profunda de dados | A funcionalidade exige integração de analytics |

## Trilhas de Construção em Paralelo (Parallel Build Tracks)

Para implantações NEXUS-Full, quatro trilhas rodam simultaneamente:

### Trilha A: Desenvolvimento do Produto Principal
```
Gerenciada por: Agents Orchestrator (loop Dev↔QA)
Agentes: Frontend Developer, Backend Architect, AI Engineer,
        Mobile App Builder, Senior Developer
QA: Evidence Collector, API Tester, Test Results Analyzer

Cadência de sprints: sprints de 2 semanas
Diariamente: implementação de tarefas + validação de QA
Fim do sprint: revisão do sprint + retrospectiva
```

### Trilha B: Crescimento e Preparação de Marketing
```
Gerenciada por: Project Shepherd
Agentes: Growth Hacker, Content Creator, Social Media Strategist,
        App Store Optimizer

Cadência de sprints: alinhada aos marcos da Trilha A
Atividades:
- Growth Hacker → Desenhar loops virais e mecânicas de indicação
- Content Creator → Construir o pipeline de conteúdo de lançamento
- Social Media Strategist → Planejar campanha multiplataforma
- App Store Optimizer → Preparar a ficha da loja (se mobile)
```

### Trilha C: Qualidade e Operações
```
Gerenciada por: Agents Orchestrator
Agentes: Evidence Collector, API Tester, Performance Benchmarker,
        Workflow Optimizer, Experiment Tracker

Atividades contínuas:
- Evidence Collector → QA por screenshot em cada tarefa
- API Tester → Validação de endpoints em cada tarefa de API
- Performance Benchmarker → Testes de carga periódicos
- Workflow Optimizer → Identificação de melhorias de processo
- Experiment Tracker → Preparação de testes A/B para funcionalidades validadas
```

### Trilha D: Polimento de Marca e Experiência
```
Gerenciada por: Brand Guardian
Agentes: UI Designer, Brand Guardian, Visual Storyteller,
        Whimsy Injector

Atividades sob demanda:
- UI Designer → Refinamento de componentes quando o QA identifica problemas visuais
- Brand Guardian → Auditoria periódica de consistência de marca
- Visual Storyteller → Ativos de narrativa visual conforme as funcionalidades ficam prontas
- Whimsy Injector → Microinterações e momentos de encanto
```

## Template de Execução de Sprint (Sprint Execution Template)

### Planejamento do Sprint (Dia 1)

```
O Sprint Prioritizer ativa:
1. Revisar o backlog com pontuações RICE atualizadas
2. Selecionar tarefas para o sprint com base na velocidade da equipe
3. Atribuir tarefas aos agentes desenvolvedores
4. Identificar dependências e ordenação
5. Definir a meta do sprint e os critérios de sucesso

Saída: Sprint Plan com atribuições de tarefas
```

### Execução Diária (Dia 2 até Dia N-1)

```
O Agents Orchestrator gerencia:
1. Checagem do status das tarefas atuais
2. Execução do loop Dev↔QA
3. Identificação e resolução de bloqueios
4. Acompanhamento e reporte de progresso

Formato do relatório de status:
- Tarefas concluídas hoje: [lista]
- Tarefas em QA: [lista]
- Tarefas em desenvolvimento: [lista]
- Tarefas bloqueadas: [lista com motivo]
- Taxa de aprovação em QA: [X/Y]
```

### Revisão do Sprint (Dia N)

```
O Project Shepherd facilita:
1. Demonstração das funcionalidades concluídas
2. Revisão das evidências de QA de cada tarefa
3. Coleta de feedback das partes interessadas
4. Atualização do backlog com base nos aprendizados

Participantes: todos os agentes ativos + partes interessadas
Saída: Sprint Review Summary
```

### Retrospectiva do Sprint

```
O Workflow Optimizer facilita:
1. O que deu certo?
2. O que pode melhorar?
3. O que vamos mudar no próximo sprint?
4. Métricas de eficiência do processo

Saída: Retrospective Action Items
```

## Lógica de Decisão do Orchestrator (Orchestrator Decision Logic)

### Tratamento de Falha de Tarefa

```
QUANDO a tarefa falha no QA:
  SE tentativa == 1:
    → Enviar feedback específico de QA ao desenvolvedor
    → O desenvolvedor corrige APENAS os problemas identificados
    → Reenviar para QA
    
  SE tentativa == 2:
    → Enviar o feedback de QA acumulado
    → Considerar: o agente desenvolvedor é o mais adequado?
    → O desenvolvedor corrige com contexto adicional
    → Reenviar para QA
    
  SE tentativa == 3:
    → ESCALAR
    → Opções:
      a) Reatribuir para outro agente desenvolvedor
      b) Decompor a tarefa em subtarefas menores
      c) Revisar a abordagem/arquitetura
      d) Aceitar com limitações conhecidas (documentar)
      e) Adiar para um sprint futuro
    → Documentar a decisão e a justificativa
```

### Gestão de Tarefas em Paralelo

```
QUANDO várias tarefas não têm dependências:
  → Atribuir a agentes desenvolvedores diferentes simultaneamente
  → Cada uma roda um loop Dev↔QA independente
  → O Orchestrator acompanha todos os loops ao mesmo tempo
  → Integrar as tarefas concluídas na ordem de dependência

QUANDO a tarefa tem dependências:
  → Aguardar a dependência passar no QA
  → Depois atribuir a tarefa dependente
  → Incluir o contexto da dependência no handoff
```

## Checklist do Gate de Qualidade (Quality Gate Checklist)

| # | Critério | Fonte de Evidência | Status |
|---|-----------|----------------|--------|
| 1 | Todas as tarefas do sprint passam no QA (100% de conclusão) | Screenshots do Evidence Collector por tarefa | ☐ |
| 2 | Todos os endpoints de API validados | Relatório de regressão do API Tester | ☐ |
| 3 | Linhas de base de desempenho atendidas (P95 < 200ms) | Relatório do Performance Benchmarker | ☐ |
| 4 | Consistência de marca verificada (95%+ de aderência) | Auditoria do Brand Guardian | ☐ |
| 5 | Nenhum bug crítico (zero P0/P1 abertos) | Resumo do Test Results Analyzer | ☐ |
| 6 | Todos os critérios de aceite atendidos | Verificação tarefa por tarefa | ☐ |
| 7 | Revisão de código concluída em todos os PRs | Evidência no histórico do Git | ☐ |

## Decisão do Gate (Gate Decision)

**Responsável pelo Gate**: Agents Orchestrator

- **PASS**: Aplicação com funcionalidades completas → ativação da Fase 4
- **CONTINUE**: Mais sprints necessários → continuar a Fase 3
- **ESCALATE**: Problemas sistêmicos → intervenção do Studio Producer

## Handoff para a Fase 4 (Handoff to Phase 4)

```markdown
## Pacote de Handoff da Fase 3 → Fase 4

### Para o Reality Checker:
- Aplicação completa (todas as funcionalidades implementadas)
- Todas as evidências de QA dos loops Dev↔QA
- Resultados de regressão do API Tester
- Dados de linha de base do Performance Benchmarker
- Auditoria de consistência do Brand Guardian
- Lista de problemas conhecidos (se houver limitações aceitas)

### Para o Legal Compliance Checker:
- Detalhes de implementação do tratamento de dados
- Implementação da política de privacidade
- Implementação da gestão de consentimento
- Medidas de segurança implementadas

### Para o Performance Benchmarker:
- URLs da aplicação para testes de carga
- Padrões de tráfego esperados
- Orçamentos de desempenho definidos na arquitetura

### Para o Infrastructure Maintainer:
- Requisitos do ambiente de produção
- Necessidades de configuração de escala
- Limiares de alerta de monitoramento
```

---

*A Fase 3 está concluída quando todas as tarefas do sprint passam no QA, todos os endpoints de API estão validados, as linhas de base de desempenho são atendidas e não resta nenhum bug crítico aberto.*
