# 🛡️ Playbook da Fase 4 — Qualidade e Hardening

> **Duração**: 3-7 dias | **Agentes**: 8 | **Responsável pelo Gate**: Reality Checker (autoridade exclusiva)

---

## Objetivo (Objective)

A última prova de qualidade. O Reality Checker parte do princípio de "NEEDS WORK" — você precisa provar a prontidão para produção com evidências indiscutíveis. Esta fase existe porque as primeiras implementações normalmente precisam de 2-3 ciclos de revisão, e isso é saudável.

## Pré-Condições (Pre-Conditions)

- [ ] Gate de Qualidade da Fase 3 aprovado (todas as tarefas com QA)
- [ ] Pacote de Handoff da Fase 3 recebido
- [ ] Todas as funcionalidades implementadas e verificadas individualmente

## Mentalidade Crítica (Critical Mindset)

> **O veredito padrão do Reality Checker é NEEDS WORK.**
> 
> Isso não é pessimismo — é realismo. A prontidão para produção exige:
> - Jornadas completas de usuário funcionando de ponta a ponta
> - Consistência entre dispositivos (desktop, tablet, mobile)
> - Desempenho sob carga (não apenas o caminho feliz)
> - Validação de segurança (não apenas "adicionamos auth")
> - Aderência à especificação (todos os requisitos, não a maioria)
>
> Uma nota B/B+ na primeira passagem é normal e esperada.

## Sequência de Ativação de Agentes (Agent Activation Sequence)

### Etapa 1: Coleta de Evidências (Dia 1-2, Tudo em Paralelo)

#### 📸 Evidence Collector — Evidências Visuais Abrangentes
```
Ative o Evidence Collector para evidências abrangentes do sistema em [PROJECT].

Entregáveis obrigatórios:
1. Conjunto completo de screenshots:
   - Desktop (1920x1080) — cada página/tela
   - Tablet (768x1024) — cada página/tela
   - Mobile (375x667) — cada página/tela
2. Evidências de interação:
   - Fluxos de navegação (antes/depois dos cliques)
   - Interações de formulário (vazio, preenchido, enviado, estados de erro)
   - Interações de modal/diálogo
   - Conteúdo em accordion/expansível
3. Evidências de tema:
   - Modo claro — todas as páginas
   - Modo escuro — todas as páginas
   - Detecção de preferência do sistema
4. Evidências de estados de erro:
   - Páginas 404
   - Erros de validação de formulário
   - Tratamento de erro de rede
   - Estados vazios

Formato: Screenshot Evidence Package com test-results.json
Prazo: 2 dias
```

#### 🔌 API Tester — Regressão Completa de API
```
Ative o API Tester para regressão completa de API em [PROJECT].

Entregáveis obrigatórios:
1. Suíte de regressão de endpoints:
   - Todos os endpoints testados (GET, POST, PUT, DELETE)
   - Verificação de autenticação/autorização
   - Testes de validação de entrada
   - Verificação de respostas de erro
2. Testes de integração:
   - Comunicação entre serviços
   - Verificação de operações no banco de dados
   - Integração com APIs externas
3. Testes de casos extremos:
   - Comportamento de rate limiting
   - Tratamento de payloads grandes
   - Tratamento de requisições concorrentes
   - Tratamento de entradas malformadas

Formato: API Test Report com pass/fail por endpoint
Prazo: 2 dias
```

#### ⚡ Performance Benchmarker — Testes de Carga
```
Ative o Performance Benchmarker para testes de carga em [PROJECT].

Entregáveis obrigatórios:
1. Teste de carga com 10x o tráfego esperado:
   - Distribuição de tempo de resposta (P50, P95, P99)
   - Throughput sob carga
   - Taxa de erro sob carga
   - Utilização de recursos (CPU, memória, rede)
2. Medição de Core Web Vitals:
   - LCP (Largest Contentful Paint) < 2.5s
   - FID (First Input Delay) < 100ms
   - CLS (Cumulative Layout Shift) < 0.1
3. Desempenho do banco de dados:
   - Tempos de execução de queries
   - Utilização do connection pool
   - Efetividade dos índices
4. Resultados do teste de estresse:
   - Identificação do ponto de ruptura
   - Comportamento de degradação gradual
   - Tempo de recuperação após sobrecarga

Formato: Performance Certification Report
Prazo: 2 dias
```

#### ⚖️ Legal Compliance Checker — Auditoria Final de Compliance
```
Ative o Legal Compliance Checker para auditoria final de compliance em [PROJECT].

Entregáveis obrigatórios:
1. Verificação de conformidade com privacidade:
   - Precisão da política de privacidade
   - Funcionalidade de gestão de consentimento
   - Implementação dos direitos do titular dos dados
   - Implementação do consentimento de cookies
2. Conformidade de segurança:
   - Criptografia de dados (em repouso e em trânsito)
   - Segurança da autenticação
   - Sanitização de entradas
   - Verificação do OWASP Top 10
3. Conformidade regulatória:
   - Requisitos do GDPR (se aplicável)
   - Requisitos do CCPA (se aplicável)
   - Requisitos específicos do setor
4. Conformidade de acessibilidade:
   - Verificação WCAG 2.1 AA
   - Compatibilidade com leitor de tela
   - Navegação por teclado

Formato: Compliance Certification Report
Prazo: 2 dias
```

### Etapa 2: Análise (Dia 3-4, em Paralelo, após a Etapa 1)

#### 📊 Test Results Analyzer — Agregação de Métricas de Qualidade
```
Ative o Test Results Analyzer para agregação de métricas de qualidade em [PROJECT].

Entrada: TODOS os relatórios da Etapa 1
Entregáveis obrigatórios:
1. Dashboard agregado de qualidade:
   - Pontuação geral de qualidade
   - Detalhamento por categoria (visual, funcional, desempenho, segurança, compliance)
   - Distribuição de severidade dos problemas
   - Análise de tendência (se houver múltiplos ciclos de teste)
2. Priorização de problemas:
   - Problemas críticos (devem ser corrigidos antes da produção)
   - Problemas altos (devem ser corrigidos antes da produção)
   - Problemas médios (corrigir no próximo sprint)
   - Problemas baixos (backlog)
3. Avaliação de risco:
   - Probabilidade de prontidão para produção
   - Áreas de risco remanescentes
   - Mitigações recomendadas

Formato: Quality Metrics Dashboard
Prazo: 1 dia
```

#### 🔄 Workflow Optimizer — Revisão de Eficiência de Processo
```
Ative o Workflow Optimizer para revisão de eficiência de processo em [PROJECT].

Entrada: dados de execução da Fase 3 + achados da Etapa 1
Entregáveis obrigatórios:
1. Análise de eficiência do processo:
   - Eficiência do loop Dev↔QA (taxa de primeira passagem, retentativas médias)
   - Identificação de gargalos
   - Tempo de resolução para diferentes tipos de problema
2. Recomendações de melhoria:
   - Mudanças de processo para as operações da Fase 6
   - Oportunidades de automação
   - Sugestões de melhoria de qualidade

Formato: Optimization Recommendations Report
Prazo: 1 dia
```

#### 🏗️ Infrastructure Maintainer — Checagem de Prontidão para Produção
```
Ative o Infrastructure Maintainer para prontidão para produção em [PROJECT].

Entregáveis obrigatórios:
1. Validação do ambiente de produção:
   - Todos os serviços saudáveis e respondendo
   - Auto-scaling configurado e testado
   - Configuração do load balancer verificada
   - Certificados SSL/TLS válidos
2. Validação do monitoramento:
   - Todas as métricas críticas sendo coletadas
   - Regras de alerta configuradas e testadas
   - Acesso aos dashboards verificado
   - Agregação de logs funcionando
3. Validação de recuperação de desastres:
   - Sistemas de backup operacionais
   - Procedimentos de recuperação documentados e testados
   - Mecanismos de failover verificados
4. Validação de segurança:
   - Regras de firewall revisadas
   - Controles de acesso verificados
   - Gestão de segredos confirmada
   - Varredura de vulnerabilidades limpa

Formato: Infrastructure Readiness Report
Prazo: 1 dia
```

### Etapa 3: Julgamento Final (Dia 5-7, Sequencial)

#### 🔍 Reality Checker — O VEREDITO FINAL
```
Ative o Reality Checker para teste final de integração em [PROJECT].

PROCESSO OBRIGATÓRIO — NÃO PULE ETAPAS:

Etapa 1: Comandos de checagem da realidade
- Verifique o que foi realmente construído (ls, grep para as funcionalidades alegadas)
- Confira as funcionalidades alegadas contra a especificação
- Execute captura abrangente de screenshots
- Revise todas as evidências das Etapas 1 e 2

Etapa 2: Validação cruzada de QA
- Revise os achados do Evidence Collector
- Cruze com os resultados do API Tester
- Verifique os dados do Performance Benchmarker
- Confirme os achados do Legal Compliance Checker

Etapa 3: Validação ponta a ponta do sistema
- Teste jornadas COMPLETAS de usuário (não funcionalidades isoladas)
- Verifique o comportamento responsivo em TODOS os dispositivos
- Confira os fluxos de interação de ponta a ponta
- Revise os dados reais de desempenho

Etapa 4: Checagem da realidade da especificação
- Cite o texto EXATO da especificação original
- Compare com as evidências da implementação REAL
- Documente TODA lacuna entre especificação e realidade
- Nenhuma suposição — apenas evidências

OPÇÕES DE VEREDITO:
- READY: evidências indiscutíveis de prontidão para produção (raro na primeira passagem)
- NEEDS WORK: problemas específicos identificados com lista de correções (esperado)
- NOT READY: problemas arquiteturais graves que exigem retorno às Fases 1/2

Formato: Reality-Based Integration Report
Padrão: NEEDS WORK, a menos que se prove o contrário
```

## Gate de Qualidade — O GATE FINAL (Quality Gate — THE FINAL GATE)

| # | Critério | Limiar | Evidência Necessária |
|---|-----------|-----------|-------------------|
| 1 | Jornadas de usuário completas | Todos os caminhos críticos funcionando de ponta a ponta | Screenshots do Reality Checker |
| 2 | Consistência entre dispositivos | Desktop + Tablet + Mobile todos funcionando | Screenshots responsivos |
| 3 | Desempenho certificado | P95 < 200ms, LCP < 2.5s, uptime > 99,9% | Relatório do Performance Benchmarker |
| 4 | Segurança validada | Zero vulnerabilidades críticas | Varredura de segurança + relatório de compliance |
| 5 | Compliance certificado | Todos os requisitos regulatórios atendidos | Relatório do Legal Compliance Checker |
| 6 | Aderência à especificação | 100% dos requisitos da especificação implementados | Verificação ponto a ponto |
| 7 | Infraestrutura pronta | Ambiente de produção validado | Relatório do Infrastructure Maintainer |

## Decisão do Gate (Gate Decision)

**Autoridade exclusiva**: Reality Checker

### Se READY (prosseguir para a Fase 5):
```markdown
## Pacote de Handoff da Fase 4 → Fase 5

### Para a Equipe de Lançamento:
- Relatório de certificação do Reality Checker
- Certificação de desempenho
- Certificação de compliance
- Relatório de prontidão da infraestrutura
- Limitações conhecidas (se houver)

### Para o Growth Hacker:
- Produto pronto para usuários
- Lista de funcionalidades para a mensagem de marketing
- Dados de desempenho para credibilidade

### Para o DevOps Automator:
- Deploy em produção aprovado
- Plano de deploy blue-green
- Procedimentos de rollback confirmados
```

### Se NEEDS WORK (retornar à Fase 3):
```markdown
## Pacote de Retorno da Fase 4 → Fase 3

### Lista de Correções (do Reality Checker):
1. [Problema Crítico 1]: [Descrição + evidência + instrução de correção]
2. [Problema Crítico 2]: [Descrição + evidência + instrução de correção]
3. [Problema Alto 1]: [Descrição + evidência + instrução de correção]
...

### Processo:
- Os problemas entram no loop Dev↔QA (mecânica da Fase 3)
- Cada correção precisa passar pelo QA do Evidence Collector
- Quando todas as correções estiverem concluídas → volte para a Fase 4, Etapa 3
- O Reality Checker reavalia com as evidências atualizadas

### Esperado: 2-3 ciclos de revisão é normal
```

### Se NOT READY (retornar às Fases 1/2):
```markdown
## Pacote de Retorno da Fase 4 → Fases 1/2

### Problemas Arquiteturais Identificados:
1. [Problema Fundamental]: [Por que não pode ser corrigido na Fase 3]
2. [Problema Estrutural]: [O que precisa mudar no nível da arquitetura]

### Ação Recomendada:
- [ ] Revisar a arquitetura de sistemas (Fase 1)
- [ ] Reconstruir a fundação (Fase 2)
- [ ] Reduzir escopo e redefinir (Fase 1)

### Requer Decisão do Studio Producer
```

---

*A Fase 4 está concluída quando o Reality Checker emite um veredito READY com evidências indiscutíveis. NEEDS WORK é o resultado esperado na primeira passagem — significa que o sistema funciona, mas precisa de polimento.*
