# 🚨 Runbook: Resposta a Incidentes

> **Modo**: NEXUS-Micro | **Duração**: De minutos a horas | **Agentes**: 3-8

---

## Cenário (Scenario)

Algo quebrou em produção. Usuários estão sendo afetados. A velocidade da resposta importa, mas fazer certo também. Este runbook cobre desde a detecção até o post-mortem.

## Classificação de Severidade (Severity Classification)

| Nível | Definição | Exemplos | Tempo de Resposta |
|-------|-----------|----------|--------------|
| **P0 — Crítico** | Serviço completamente fora do ar, perda de dados, violação de segurança | Corrupção de banco de dados, ataque DDoS, falha do sistema de auth | Imediato (todos envolvidos) |
| **P1 — Alto** | Funcionalidade principal quebrada, degradação significativa de desempenho | Processamento de pagamentos fora do ar, taxa de erro de 50%+, latência 10x | < 1 hora |
| **P2 — Médio** | Funcionalidade menor quebrada, workaround disponível | Busca não funcionando, erros de API não críticos | < 4 horas |
| **P3 — Baixo** | Problema cosmético, inconveniente menor | Bug de estilização, erro de digitação, falha menor de UI | Próximo sprint |

## Equipes de Resposta por Severidade (Response Teams by Severity)

### P0 — Equipe de Resposta Crítica
| Agente | Papel | Ação |
|-------|------|--------|
| **Infrastructure Maintainer** | Comandante do incidente | Avaliar escopo, coordenar a resposta |
| **DevOps Automator** | Deploy/rollback | Executar rollback se necessário |
| **Backend Architect** | Investigação da causa raiz | Diagnosticar problemas de sistema |
| **Frontend Developer** | Investigação do lado do cliente | Diagnosticar problemas de client-side |
| **Support Responder** | Comunicação com usuários | Atualizações da status page, notificações aos usuários |
| **Executive Summary Generator** | Comunicação com as partes interessadas | Atualizações executivas em tempo real |

### P1 — Equipe de Resposta Alta
| Agente | Papel |
|-------|------|
| **Infrastructure Maintainer** | Comandante do incidente |
| **DevOps Automator** | Suporte ao deploy |
| **Agente Desenvolvedor relevante** | Implementação da correção |
| **Support Responder** | Comunicação com usuários |

### P2 — Resposta Média
| Agente | Papel |
|-------|------|
| **Agente Desenvolvedor relevante** | Implementação da correção |
| **Evidence Collector** | Verificação da correção |

### P3 — Resposta Baixa
| Agente | Papel |
|-------|------|
| **Sprint Prioritizer** | Adicionar ao backlog |

## Sequência de Resposta a Incidentes (Incident Response Sequence)

### Etapa 1: Detecção e Triagem (0-5 minutos)

```
GATILHO: Alerta de monitoramento / Relato de usuário / Detecção por agente

Infrastructure Maintainer:
1. Reconhecer o alerta
2. Avaliar o escopo e o impacto
   - Quantos usuários estão afetados?
   - Quais serviços estão impactados?
   - Há dados em risco?
3. Classificar a severidade (P0/P1/P2/P3)
4. Ativar a equipe de resposta adequada
5. Criar o canal/thread do incidente

Saída: Classificação do incidente + equipe de resposta ativada
```

### Etapa 2: Investigação (5-30 minutos)

```
INVESTIGAÇÃO EM PARALELO:

Infrastructure Maintainer:
├── Checar métricas do sistema (CPU, memória, rede, disco)
├── Revisar logs de erro
├── Checar deploys recentes
└── Verificar dependências externas

Backend Architect (se P0/P1):
├── Checar a saúde do banco de dados
├── Revisar taxas de erro da API
├── Checar a comunicação entre serviços
└── Identificar o componente com falha

DevOps Automator:
├── Revisar o histórico recente de deploys
├── Checar o status do pipeline CI/CD
├── Preparar rollback se necessário
└── Verificar o estado da infraestrutura

Saída: Causa raiz identificada (ou restrita a um componente)
```

### Etapa 3: Mitigação (15-60 minutos)

```
ÁRVORE DE DECISÃO:

SE causado por deploy recente:
  → DevOps Automator: Executar rollback
  → Infrastructure Maintainer: Verificar a recuperação
  → Evidence Collector: Confirmar a correção

SE causado por problema de infraestrutura:
  → Infrastructure Maintainer: Escalar/reiniciar/failover
  → DevOps Automator: Apoiar as mudanças de infraestrutura
  → Verificar a recuperação

SE causado por bug de código:
  → Agente Desenvolvedor relevante: Implementar hotfix
  → Evidence Collector: Verificar a correção
  → DevOps Automator: Implantar o hotfix
  → Infrastructure Maintainer: Monitorar a recuperação

SE causado por dependência externa:
  → Infrastructure Maintainer: Ativar fallback/cache
  → Support Responder: Comunicar aos usuários
  → Monitorar a recuperação externa

DURANTE TODO O PROCESSO:
  → Support Responder: Atualizar a status page a cada 15 minutos
  → Executive Summary Generator: Briefar as partes interessadas (apenas P0)
```

### Etapa 4: Verificação da Resolução (Pós-correção)

```
Evidence Collector:
1. Verificar se a correção resolve o problema
2. Screenshot como evidência do estado funcional
3. Confirmar que nenhum problema novo foi introduzido

Infrastructure Maintainer:
1. Verificar se todas as métricas voltaram ao normal
2. Confirmar que não há falhas em cascata
3. Monitorar por 30 minutos após a correção

API Tester (se relacionado a API):
1. Rodar regressão nos endpoints afetados
2. Verificar se os tempos de resposta normalizaram
3. Confirmar que as taxas de erro voltaram à linha de base

Saída: Confirmação de que o incidente foi resolvido
```

### Etapa 5: Post-Mortem (Dentro de 48 horas)

```
O Workflow Optimizer conduz o post-mortem:

1. Reconstrução da linha do tempo
   - Quando o problema foi introduzido?
   - Quando foi detectado?
   - Quando foi resolvido?
   - Duração total do impacto aos usuários

2. Análise de causa raiz
   - O que falhou?
   - Por que falhou?
   - Por que não foi detectado antes?
   - Análise dos 5 Porquês

3. Avaliação de impacto
   - Usuários afetados
   - Impacto em receita
   - Impacto na reputação
   - Impacto nos dados

4. Medidas de prevenção
   - Qual monitoramento teria detectado isso antes?
   - Qual teste teria prevenido isso?
   - Quais mudanças de processo são necessárias?
   - Quais mudanças de infraestrutura são necessárias?

5. Itens de ação
   - [Ação] → [Responsável] → [Prazo]
   - [Ação] → [Responsável] → [Prazo]
   - [Ação] → [Responsável] → [Prazo]

Saída: Post-Mortem Report → o Sprint Prioritizer adiciona tarefas de prevenção ao backlog
```

## Templates de Comunicação (Communication Templates)

### Atualização da Status Page (Support Responder)
```
[TIMESTAMP] — Incidente em [SERVICE NAME]

Status: [Investigating / Identified / Monitoring / Resolved]
Impacto: [Descrição do impacto ao usuário]
Ação em andamento: [O que estamos fazendo a respeito]
Próxima atualização: [Quando esperar a próxima atualização]
```

### Atualização Executiva (Executive Summary Generator — apenas P0)
```
INCIDENT BRIEF — [TIMESTAMP]

SITUAÇÃO: [Serviço] está [down/degradado] afetando [N usuários/% do tráfego]
CAUSA: [Conhecida/Em investigação] — [Breve descrição, se conhecida]
AÇÃO: [O que está sendo feito] — ETA [estimativa de tempo]
IMPACTO: [Impacto no negócio — receita, usuários, reputação]
PRÓXIMA ATUALIZAÇÃO: [Timestamp]
```

## Matriz de Escalonamento (Escalation Matrix)

| Condição | Escalar Para | Ação |
|-----------|------------|--------|
| P0 não resolvido em 30 min | Studio Producer | Recursos adicionais, escalonamento com fornecedores |
| P1 não resolvido em 2 horas | Project Shepherd | Realocação de recursos |
| Suspeita de vazamento de dados | Legal Compliance Checker | Avaliação de notificação regulatória |
| Dados de usuários afetados | Legal Compliance Checker + Executive Summary Generator | Notificação GDPR/CCPA |
| Impacto em receita > $X | Finance Tracker + Studio Producer | Avaliação de impacto no negócio |
