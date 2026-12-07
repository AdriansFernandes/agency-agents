# ⚙️ Playbook da Fase 2 — Fundação e Estruturação

> **Duração**: 3-5 dias | **Agentes**: 6 | **Responsáveis pelo Gate**: DevOps Automator + Evidence Collector

---

## Objetivo (Objective)

Construa a fundação técnica e operacional da qual todo o trabalho seguinte depende. Coloque o esqueleto de pé antes de adicionar músculo. Ao fim desta fase, todo desenvolvedor tem um ambiente funcional, um pipeline implantável e um design system para construir.

## Pré-Condições (Pre-Conditions)

- [ ] Gate de Qualidade da Fase 1 aprovado (Architecture Package aprovado)
- [ ] Pacote de Handoff da Fase 1 recebido
- [ ] Todos os documentos de arquitetura finalizados

## Sequência de Ativação de Agentes (Agent Activation Sequence)

### Frente A: Infraestrutura (Dia 1-3, em Paralelo)

#### 🚀 DevOps Automator — Pipeline CI/CD + Infraestrutura
```
Ative o DevOps Automator para configuração de infraestrutura em [PROJECT].

Entrada: arquitetura de sistemas do Backend Architect + requisitos de deploy
Entregáveis obrigatórios:
1. Pipeline CI/CD (GitHub Actions / GitLab CI)
   - Etapa de varredura de segurança
   - Etapa de testes automatizados
   - Etapa de build e conteinerização
   - Etapa de deploy (blue-green ou canary)
   - Capacidade de rollback automatizado
2. Infrastructure as Code
   - Provisionamento de ambientes (dev, staging, produção)
   - Configuração de orquestração de contêineres
   - Configuração de rede e segurança
3. Configuração de Ambientes
   - Gestão de segredos
   - Gestão de variáveis de ambiente
   - Paridade entre múltiplos ambientes

Arquivos a criar:
- .github/workflows/ci-cd.yml (ou equivalente)
- infrastructure/ (templates Terraform/CDK)
- docker-compose.yml
- Dockerfile(s)

Formato: Pipeline CI/CD funcional com templates de IaC
Prazo: 3 dias
```

#### 🏗️ Infrastructure Maintainer — Infraestrutura de Nuvem + Monitoramento
```
Ative o Infrastructure Maintainer para configuração de monitoramento em [PROJECT].

Entrada: infraestrutura do DevOps Automator + arquitetura do Backend Architect
Entregáveis obrigatórios:
1. Provisionamento de Recursos de Nuvem
   - Recursos de computação, armazenamento e rede
   - Configuração de auto-scaling
   - Configuração de load balancer
2. Stack de Monitoramento
   - Métricas da aplicação (Prometheus/DataDog)
   - Métricas de infraestrutura
   - Dashboards personalizados (Grafana)
3. Logging e Alertas
   - Agregação centralizada de logs
   - Regras de alerta para limites críticos
   - Configuração de notificação de plantão
4. Hardening de Segurança
   - Regras de firewall
   - Configuração de SSL/TLS
   - Políticas de controle de acesso

Formato: Infrastructure Readiness Report com acesso aos dashboards
Prazo: 3 dias
```

#### ⚙️ Studio Operations — Configuração de Processos
```
Ative o Studio Operations para configuração de processos em [PROJECT].

Entrada: plano do Sprint Prioritizer + necessidades de coordenação do Project Shepherd
Entregáveis obrigatórios:
1. Workflow Git
   - Estratégia de branches (GitFlow / trunk-based)
   - Processo de revisão de PR
   - Políticas de merge
2. Canais de Comunicação
   - Configuração dos canais da equipe
   - Roteamento de notificações
   - Cadência de atualizações de status
3. Templates de Documentação
   - Template de PR
   - Template de issue
   - Template de registro de decisões
4. Ferramentas de Colaboração
   - Configuração do quadro do projeto
   - Configuração de acompanhamento de sprints

Formato: Operations Playbook
Prazo: 2 dias
```

### Frente B: Fundação da Aplicação (Dia 1-4, em Paralelo)

#### 🎨 Frontend Developer — Estruturação do Projeto + Biblioteca de Componentes
```
Ative o Frontend Developer para estruturação do projeto em [PROJECT].

Entrada: CSS Design System do UX Architect + identidade do Brand Guardian
Entregáveis obrigatórios:
1. Estruturação do Projeto
   - Configuração do framework (React/Vue/Angular conforme a arquitetura)
   - Configuração de TypeScript
   - Ferramentas de build (Vite/Webpack/Next.js)
   - Framework de testes (Jest/Vitest + Testing Library)
2. Implementação do Design System
   - Tokens de design CSS do UX Architect
   - Biblioteca de componentes base (Button, Input, Card, Layout)
   - Sistema de temas (alternância claro/escuro/sistema)
   - Utilitários responsivos
3. Shell da Aplicação
   - Configuração de rotas
   - Componentes de layout (Header, Footer, Sidebar)
   - Implementação de error boundary
   - Estados de carregamento

Arquivos a criar:
- src/ (código-fonte da aplicação)
- src/components/ (biblioteca de componentes)
- src/styles/ (tokens de design)
- src/layouts/ (componentes de layout)

Formato: Esqueleto de aplicação funcional com biblioteca de componentes
Prazo: 3 dias
```

#### 🏗️ Backend Architect — Banco de Dados + Base de API
```
Ative o Backend Architect para a base de API em [PROJECT].

Entrada: System Architecture Specification + Database Schema Design
Entregáveis obrigatórios:
1. Configuração do Banco de Dados
   - Deploy do schema (migrations)
   - Criação de índices
   - Dados de seed para desenvolvimento
   - Configuração de connection pooling
2. Scaffold de API
   - Configuração do framework (Express/FastAPI/etc.)
   - Estrutura de rotas alinhada à arquitetura
   - Stack de middleware (auth, validação, tratamento de erros, CORS)
   - Endpoints de health check
3. Sistema de Autenticação
   - Integração com provedor de auth
   - Gestão de JWT/sessão
   - Scaffold de controle de acesso baseado em papéis
4. Comunicação entre Serviços
   - Configuração de versionamento de API
   - Serialização de requisição/resposta
   - Padronização de respostas de erro

Arquivos a criar:
- api/ ou server/ (código-fonte do backend)
- migrations/ (migrações de banco de dados)
- docs/api-spec.yaml (especificação OpenAPI)

Formato: Scaffold de API funcional com banco de dados e auth
Prazo: 4 dias
```

#### 🏛️ UX Architect — Implementação do Sistema CSS
```
Ative o UX Architect para implementação do sistema CSS em [PROJECT].

Entrada: identidade do Brand Guardian + própria especificação de CSS Design System da Fase 1
Entregáveis obrigatórios:
1. Implementação dos Design Tokens
   - Propriedades customizadas CSS (cores, tipografia, espaçamento)
   - Paleta de cores da marca com nomenclatura semântica
   - Escala tipográfica com ajustes responsivos
2. Sistema de Layout
   - Sistema de containers (breakpoints responsivos)
   - Padrões de grid (2 colunas, 3 colunas, sidebar)
   - Utilitários Flexbox
3. Sistema de Temas
   - Variáveis do tema claro
   - Variáveis do tema escuro
   - Detecção de preferência do sistema
   - Componente de alternância de tema
   - Transição suave entre temas

Arquivos a criar/atualizar:
- css/design-system.css (ou equivalente no framework)
- css/layout.css
- css/components.css
- js/theme-manager.js

Formato: CSS design system implementado com alternância de tema
Prazo: 2 dias
```

## Ponto de Verificação (Dia 4-5) (Verification Checkpoint (Day 4-5))

### Verificação do Evidence Collector
```
Ative o Evidence Collector para verificação da fundação da Fase 2.

Verifique o seguinte com evidências em screenshot:
1. O pipeline CI/CD executa com sucesso (mostre os logs do pipeline)
2. O esqueleto da aplicação carrega no navegador (screenshot desktop)
3. O esqueleto da aplicação carrega em mobile (screenshot mobile)
4. A alternância de tema funciona (screenshots claro + escuro)
5. O health check da API responde (saída do curl)
6. O banco de dados está acessível (status das migrações)
7. Os dashboards de monitoramento estão ativos (screenshot do dashboard)
8. A biblioteca de componentes renderiza (página de demonstração de componentes)

Formato: Evidence Package com screenshots
Veredito: PASS / FAIL com problemas específicos
```

## Checklist do Gate de Qualidade (Quality Gate Checklist)

| # | Critério | Fonte de Evidência | Status |
|---|-----------|----------------|--------|
| 1 | O pipeline CI/CD faz build, testes e deploy | Logs de execução do pipeline | ☐ |
| 2 | Schema do banco de dados implantado com todas as tabelas/índices | Saída de sucesso das migrações | ☐ |
| 3 | Scaffold da API respondendo ao health check | Evidência da resposta do curl | ☐ |
| 4 | Esqueleto do frontend renderiza no navegador | Screenshots do Evidence Collector | ☐ |
| 5 | Dashboards de monitoramento exibindo métricas | Screenshots dos dashboards | ☐ |
| 6 | Tokens do design system implementados | Demonstração da biblioteca de componentes | ☐ |
| 7 | Alternância de tema funcional (claro/escuro/sistema) | Screenshots de antes/depois | ☐ |
| 8 | Workflow Git e processos documentados | Playbook do Studio Operations | ☐ |

## Decisão do Gate (Gate Decision)

**Aprovação dupla obrigatória**: DevOps Automator (infraestrutura) + Evidence Collector (visual)

- **PASS**: Esqueleto funcional com pipeline de DevOps completo → ativação da Fase 3
- **FAIL**: Problemas específicos de infraestrutura ou aplicação → corrigir e reverificar

## Handoff para a Fase 3 (Handoff to Phase 3)

```markdown
## Pacote de Handoff da Fase 2 → Fase 3

### Para todos os Agentes Desenvolvedores:
- Pipeline CI/CD funcional (deploy automático no merge)
- Tokens do design system e biblioteca de componentes
- Scaffold de API com auth e health checks
- Banco de dados com schema e dados de seed
- Workflow Git e processo de PR

### Para o Evidence Collector (QA contínuo):
- URLs da aplicação (dev, staging)
- Metodologia de captura de screenshots
- Referência da biblioteca de componentes
- Diretrizes de marca para verificação visual

### Para o Agents Orchestrator (gestão do ciclo Dev↔QA):
- Backlog do Sprint Prioritizer (da Fase 1)
- Lista de tarefas com critérios de aceite (da Fase 1)
- Matriz de atribuição de agentes (da estratégia NEXUS)
- Limiares de qualidade para cada tipo de tarefa

### Acesso aos Ambientes:
- Ambiente dev: [URL]
- Ambiente de staging: [URL]
- Dashboard de monitoramento: [URL]
- Pipeline CI/CD: [URL]
- Documentação da API: [URL]
```

---

*A Fase 2 está concluída quando a aplicação esqueleto está rodando, o pipeline CI/CD está operacional e o Evidence Collector verificou todos os elementos da fundação com screenshots.*
