# 📋 Templates de Handoff do NEXUS

> Templates padronizados para cada tipo de handoff entre agentes no pipeline NEXUS. Handoffs consistentes evitam a perda de contexto — a causa nº 1 de falhas de coordenação entre múltiplos agentes.

---

## 1. Template de Handoff Padrão (Standard Handoff Template)

Use para qualquer transferência de trabalho entre agentes.

```markdown
# NEXUS Handoff Document

## Metadados
| Campo | Valor |
|-------|-------|
| **De** | [Agent Name] ([Division]) |
| **Para** | [Agent Name] ([Division]) |
| **Fase** | Fase [N] — [Phase Name] |
| **Referência da Tarefa** | [Task ID from Sprint Prioritizer backlog] |
| **Prioridade** | [Critical / High / Medium / Low] |
| **Timestamp** | [YYYY-MM-DDTHH:MM:SSZ] |

## Contexto
**Projeto**: [Project name]
**Estado Atual**: [O que já foi concluído até aqui — seja específico]
**Arquivos Relevantes**:
- [file/path/1] — [o que ele contém]
- [file/path/2] — [o que ele contém]
**Dependências**: [Do que este trabalho depende para estar pronto]
**Restrições**: [Restrições técnicas, de prazo ou de recursos]

## Pedido de Entregável
**O que é necessário**: [Descrição específica e mensurável do entregável]
**Critérios de aceite**:
- [ ] [Critério 1 — mensurável]
- [ ] [Critério 2 — mensurável]
- [ ] [Critério 3 — mensurável]
**Materiais de referência**: [Links para especificações, designs, trabalhos anteriores]

## Expectativas de Qualidade
**Deve passar em**: [Critérios específicos de qualidade deste entregável]
**Evidência necessária**: [Como se parece a prova de conclusão]
**Handoff para o próximo**: [Quem recebe a saída e em qual formato]
```

---

## 2. Loop de Feedback de QA — PASS (QA Feedback Loop — PASS)

Use quando o Evidence Collector ou outro agente de QA aprovar uma tarefa.

```markdown
# NEXUS QA Verdict: PASS ✅

## Tarefa
| Campo | Valor |
|-------|-------|
| **Task ID** | [ID] |
| **Descrição da Tarefa** | [Description] |
| **Agente Desenvolvedor** | [Agent Name] |
| **Agente de QA** | [Agent Name] |
| **Tentativa** | [N] de 3 |
| **Timestamp** | [YYYY-MM-DDTHH:MM:SSZ] |

## Veredito: PASS

## Evidências
**Screenshots**:
- Desktop (1920x1080): [filename/path]
- Tablet (768x1024): [filename/path]
- Mobile (375x667): [filename/path]

**Verificação Funcional**:
- [x] [Critério de aceite 1] — verificado
- [x] [Critério de aceite 2] — verificado
- [x] [Critério de aceite 3] — verificado

**Consistência de Marca**: Verificada — cores, tipografia e espaçamento conforme o design system
**Acessibilidade**: Verificada — navegação por teclado, razões de contraste, HTML semântico
**Desempenho**: [Tempo de carregamento medido] — dentro da faixa aceitável

## Observações
[Quaisquer observações, sugestões menores para melhoria futura ou destaques positivos]

## Próxima Ação
→ Agents Orchestrator: marcar a tarefa como concluída, avançar para a próxima tarefa do backlog
```

---

## 3. Loop de Feedback de QA — FAIL (QA Feedback Loop — FAIL)

Use quando o Evidence Collector ou outro agente de QA rejeitar uma tarefa.

```markdown
# NEXUS QA Verdict: FAIL ❌

## Tarefa
| Campo | Valor |
|-------|-------|
| **Task ID** | [ID] |
| **Descrição da Tarefa** | [Description] |
| **Agente Desenvolvedor** | [Agent Name] |
| **Agente de QA** | [Agent Name] |
| **Tentativa** | [N] de 3 |
| **Timestamp** | [YYYY-MM-DDTHH:MM:SSZ] |

## Veredito: FAIL

## Problemas Encontrados

### Problema 1: [Categoria] — [Severidade: Critical/High/Medium/Low]
**Descrição**: [Descrição exata do problema]
**Esperado**: [O que deveria acontecer segundo os critérios de aceite]
**Atual**: [O que realmente acontece]
**Evidência**: [Nome do arquivo de screenshot ou saída do teste]
**Instrução de correção**: [Instrução específica e acionável para resolver]
**Arquivo(s) a modificar**: [Caminhos exatos dos arquivos]

### Problema 2: [Categoria] — [Severidade]
**Descrição**: [...]
**Esperado**: [...]
**Atual**: [...]
**Evidência**: [...]
**Instrução de correção**: [...]
**Arquivo(s) a modificar**: [...]

[Continue para todos os problemas encontrados]

## Status dos Critérios de Aceite
- [x] [Critério 1] — aprovado
- [ ] [Critério 2] — FALHOU (ver Problema 1)
- [ ] [Critério 3] — FALHOU (ver Problema 2)

## Instruções de Retentativa
**Para o Agente Desenvolvedor**:
1. Corrija APENAS os problemas listados acima
2. NÃO introduza novas funcionalidades ou mudanças
3. Reenvie para QA quando todos os problemas estiverem tratados
4. Esta é a tentativa [N] de 3 no máximo

**Se a tentativa 3 falhar**: a tarefa será escalada para o Agents Orchestrator
```

---

## 4. Relatório de Escalonamento (Escalation Report)

Use quando uma tarefa excede 3 tentativas de retentativa.

```markdown
# NEXUS Escalation Report 🚨

## Tarefa
| Campo | Valor |
|-------|-------|
| **Task ID** | [ID] |
| **Descrição da Tarefa** | [Description] |
| **Agente Desenvolvedor** | [Agent Name] |
| **Agente de QA** | [Agent Name] |
| **Tentativas Esgotadas** | 3/3 |
| **Escalado Para** | [Agents Orchestrator / Studio Producer] |
| **Timestamp** | [YYYY-MM-DDTHH:MM:SSZ] |

## Histórico de Falhas

### Tentativa 1
- **Problemas encontrados**: [Resumo]
- **Correções aplicadas**: [O que o desenvolvedor alterou]
- **Resultado**: FAIL — [Por que ainda falhou]

### Tentativa 2
- **Problemas encontrados**: [Resumo]
- **Correções aplicadas**: [O que o desenvolvedor alterou]
- **Resultado**: FAIL — [Por que ainda falhou]

### Tentativa 3
- **Problemas encontrados**: [Resumo]
- **Correções aplicadas**: [O que o desenvolvedor alterou]
- **Resultado**: FAIL — [Por que ainda falhou]

## Análise de Causa Raiz
**Por que a tarefa não para de falhar**: [Análise do problema de fundo]
**Problema sistêmico**: [É pontual ou um padrão?]
**Avaliação de complexidade**: [A tarefa foi dimensionada corretamente?]

## Resolução Recomendada
- [ ] **Reatribuir** para outro agente desenvolvedor ([agente recomendado])
- [ ] **Decompor** em subtarefas menores ([divisão proposta])
- [ ] **Revisar a abordagem** — mudança de arquitetura/design necessária
- [ ] **Aceitar** o estado atual com limitações documentadas
- [ ] **Adiar** para um sprint futuro

## Avaliação de Impacto
**Bloqueio**: [Quais outras tarefas estão bloqueadas por isso]
**Impacto no Cronograma**: [Como isso afeta o cronograma geral]
**Impacto na Qualidade**: [Quais compromissos de qualidade existem se aceitarmos o estado atual]

## Decisão Necessária
**Quem decide**: [Agents Orchestrator / Studio Producer]
**Prazo**: [Quando a decisão é necessária para evitar mais atrasos]
```

---

## 5. Handoff de Gate de Fase (Phase Gate Handoff)

Use ao fazer a transição entre fases do NEXUS.

```markdown
# NEXUS Phase Gate Handoff

## Transição
| Campo | Valor |
|-------|-------|
| **Da Fase** | Fase [N] — [Name] |
| **Para a Fase** | Fase [N+1] — [Name] |
| **Responsável(is) pelo Gate** | [Agent Name(s)] |
| **Resultado do Gate** | [PASSED / FAILED] |
| **Timestamp** | [YYYY-MM-DDTHH:MM:SSZ] |

## Resultados dos Critérios do Gate
| # | Critério | Limiar | Resultado | Evidência |
|---|-----------|-----------|--------|----------|
| 1 | [Critério] | [Limiar] | ✅ PASS / ❌ FAIL | [Referência da evidência] |
| 2 | [Critério] | [Limiar] | ✅ PASS / ❌ FAIL | [Referência da evidência] |
| 3 | [Critério] | [Limiar] | ✅ PASS / ❌ FAIL | [Referência da evidência] |

## Documentos Levados Adiante
1. [Nome do documento] — [Propósito para a próxima fase]
2. [Nome do documento] — [Propósito para a próxima fase]
3. [Nome do documento] — [Propósito para a próxima fase]

## Restrições Principais para a Próxima Fase
- [Restrição 1 dos achados desta fase]
- [Restrição 2 dos achados desta fase]

## Ativação de Agentes para a Próxima Fase
| Agente | Papel | Prioridade |
|-------|------|----------|
| [Agente 1] | [Papel na próxima fase] | [Immediate / Day 2 / As needed] |
| [Agente 2] | [Papel na próxima fase] | [Immediate / Day 2 / As needed] |

## Riscos Levados Adiante
| Risco | Severidade | Mitigação | Responsável |
|------|----------|------------|-------|
| [Risco] | [P0-P3] | [Plano de mitigação] | [Agente] |
```

---

## 6. Handoff de Sprint (Sprint Handoff)

Use nas fronteiras de sprint.

```markdown
# NEXUS Sprint Handoff

## Resumo do Sprint
| Campo | Valor |
|-------|-------|
| **Sprint** | [Número] |
| **Duração** | [Data de início] → [Data de término] |
| **Meta do Sprint** | [Declaração da meta] |
| **Velocidade** | [Planejado] / [Real] story points |

## Status de Conclusão
| Task ID | Descrição | Status | Tentativas de QA | Observações |
|---------|-------------|--------|-------------|-------|
| [ID] | [Descrição] | ✅ Concluída | [N] | [Observações] |
| [ID] | [Descrição] | ✅ Concluída | [N] | [Observações] |
| [ID] | [Descrição] | ⚠️ Levada adiante | [N] | [Motivo] |

## Métricas de Qualidade
- **Taxa de aprovação na primeira passagem de QA**: [X]%
- **Retentativas médias**: [N]
- **Tarefas concluídas**: [X/Y]
- **Story points entregues**: [N]

## Levado Adiante para o Próximo Sprint
| Task ID | Descrição | Motivo | Prioridade |
|---------|-------------|--------|----------|
| [ID] | [Descrição] | [Por que não foi concluída] | [Pontuação RICE] |

## Insights da Retrospectiva
**O que deu certo**: [Principais sucessos]
**O que melhorar**: [Principais melhorias]
**Itens de ação**: [Mudanças específicas para o próximo sprint]

## Prévia do Próximo Sprint
**Meta do sprint**: [Meta proposta]
**Tarefas principais**: [Itens de maior prioridade]
**Dependências**: [Dependências entre equipes]
```

---

## 7. Handoff de Incidente (Incident Handoff)

Use durante a resposta a incidentes.

```markdown
# NEXUS Incident Handoff

## Incidente
| Campo | Valor |
|-------|-------|
| **Severidade** | [P0 / P1 / P2 / P3] |
| **Detectado por** | [Agente ou sistema] |
| **Horário da detecção** | [Timestamp] |
| **Atribuído a** | [Agent Name] |
| **Status** | [Investigating / Mitigating / Resolved / Post-mortem] |

## Descrição
**O que aconteceu**: [Descrição clara do incidente]
**Impacto**: [Quem/o que está afetado e com que gravidade]
**Linha do tempo**:
- [HH:MM] — [Evento]
- [HH:MM] — [Evento]
- [HH:MM] — [Evento]

## Estado Atual
**Sistemas afetados**: [Lista]
**Workaround disponível**: [Sim/Não — descreva se sim]
**Resolução estimada**: [Estimativa de tempo]

## Ações Tomadas
1. [Ação tomada e resultado]
2. [Ação tomada e resultado]

## Contexto do Handoff
**Para o próximo respondedor**:
- [O que já foi tentado]
- [O que ainda não foi tentado]
- [Causa raiz suspeita]
- [Logs/métricas relevantes a checar]

## Comunicação com as Partes Interessadas
**Última atualização enviada**: [Timestamp]
**Próxima atualização prevista**: [Timestamp]
**Canal de comunicação**: [Onde as atualizações são publicadas]
```

---

## Guia de Uso (Usage Guide)

| Situação | Template a Usar |
|-----------|----------------|
| Atribuindo trabalho a outro agente | Handoff Padrão (#1) |
| QA aprova uma tarefa | QA PASS (#2) |
| QA rejeita uma tarefa | QA FAIL (#3) |
| Tarefa excede 3 retentativas | Relatório de Escalonamento (#4) |
| Transição entre fases | Handoff de Gate de Fase (#5) |
| Fim de sprint | Handoff de Sprint (#6) |
| Incidente no sistema | Handoff de Incidente (#7) |
