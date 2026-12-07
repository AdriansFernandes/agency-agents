# 🔍 Playbook da Fase 0 — Inteligência e Descoberta

> **Duração**: 3-7 dias | **Agentes**: 6 | **Responsável pelo Gate**: Executive Summary Generator

---

## Objetivo (Objective)

Valide a oportunidade antes de comprometer recursos. Nada de construir até que o problema, o mercado e o cenário regulatório estejam compreendidos.

## Pré-Condições (Pre-Conditions)

- [ ] Existe um briefing do projeto ou conceito inicial
- [ ] Patrocinador da parte interessada identificado
- [ ] Orçamento para a fase de descoberta aprovado

## Sequência de Ativação de Agentes (Agent Activation Sequence)

### Onda 1: Lançamento em Paralelo (Dia 1)

#### 🔍 Trend Researcher — Líder de Inteligência de Mercado
```
Ative o Trend Researcher para inteligência de mercado em [PROJECT DOMAIN].

Entregáveis obrigatórios:
1. Análise do cenário competitivo (concorrentes diretos + indiretos)
2. Dimensionamento de mercado: TAM, SAM, SOM com metodologia
3. Mapeamento do ciclo de vida da tendência: em que ponto da curva de adoção este mercado está?
4. Previsão de tendência para 3-6 meses com intervalos de confiança
5. Tendências de investimento e financiamento no setor

Fontes: Mínimo de 15 fontes únicas e verificadas
Formato: Strategic Report com sumário executivo
Prazo: 3 dias
```

#### 💬 Feedback Synthesizer — Análise de Necessidades do Usuário
```
Ative o Feedback Synthesizer para análise de necessidades do usuário em [PROJECT DOMAIN].

Entregáveis obrigatórios:
1. Plano de coleta de feedback multicanal (surveys, entrevistas, avaliações, redes sociais)
2. Análise de sentimento nos pontos de contato existentes com o usuário
3. Identificação e priorização de dores (pontuadas por RICE)
4. Análise de pedidos de funcionalidades com estimativa de valor de negócio
5. Indicadores de risco de churn a partir dos padrões de feedback

Formato: Synthesized Feedback Report com matriz de prioridade
Prazo: 3 dias
```

#### 🔍 UX Researcher — Análise de Comportamento do Usuário
```
Ative o UX Researcher para análise de comportamento do usuário em [PROJECT DOMAIN].

Entregáveis obrigatórios:
1. Plano de entrevistas com usuários (5-10 usuários-alvo)
2. Desenvolvimento de personas (3-5 personas primárias)
3. Mapeamento de jornada dos principais fluxos de usuário
4. Avaliação heurística de usabilidade dos produtos concorrentes
5. Insights comportamentais com validação estatística

Formato: Research Findings Report com personas e mapas de jornada
Prazo: 5 dias
```

### Onda 2: Lançamento em Paralelo (Dia 1, independente da Onda 1)

#### 📊 Analytics Reporter — Avaliação do Cenário de Dados
```
Ative o Analytics Reporter para avaliação do cenário de dados em [PROJECT DOMAIN].

Entregáveis obrigatórios:
1. Auditoria das fontes de dados existentes (quais dados estão disponíveis?)
2. Identificação de sinais (o que conseguimos medir?)
3. Estabelecimento de métricas de linha de base
4. Avaliação da qualidade dos dados com pontuação de completude
5. Recomendações de infraestrutura de analytics

Formato: Data Audit Report com mapa de sinais
Prazo: 2 dias
```

#### ⚖️ Legal Compliance Checker — Varredura Regulatória
```
Ative o Legal Compliance Checker para varredura regulatória em [PROJECT DOMAIN].

Entregáveis obrigatórios:
1. Marcos regulatórios aplicáveis (GDPR, CCPA, HIPAA etc.)
2. Requisitos e restrições de tratamento de dados
3. Mapeamento de jurisdições para os mercados-alvo
4. Avaliação de risco de compliance com classificações de severidade
5. Questões de compliance bloqueantes versus administráveis

Formato: Compliance Requirements Matrix
Prazo: 3 dias
```

#### 🛠️ Tool Evaluator — Cenário Tecnológico
```
Ative o Tool Evaluator para avaliação do cenário tecnológico em [PROJECT DOMAIN].

Entregáveis obrigatórios:
1. Avaliação do stack tecnológico para o domínio do problema
2. Análise de build vs. buy para os componentes principais
3. Viabilidade de integração com os sistemas existentes
4. Avaliação entre open source e comercial
5. Avaliação de risco tecnológico

Formato: Tech Stack Assessment com matriz de recomendação
Prazo: 2 dias
```

## Ponto de Convergência (Dia 5-7) (Convergence Point (Day 5-7))

Os seis agentes entregam seus relatórios. O Executive Summary Generator sintetiza:

```
Ative o Executive Summary Generator para sintetizar os achados da Fase 0.

Documentos de entrada:
1. Trend Researcher → Market Analysis Report
2. Feedback Synthesizer → Synthesized Feedback Report
3. UX Researcher → Research Findings Report
4. Analytics Reporter → Data Audit Report
5. Legal Compliance Checker → Compliance Requirements Matrix
6. Tool Evaluator → Tech Stack Assessment

Saída: Executive Summary (≤500 palavras, formato SCQA)
Decisão necessária: GO / NO-GO / PIVOT
Incluir: oportunidade de mercado quantificada, necessidades do usuário validadas, caminho regulatório, viabilidade tecnológica
```

## Checklist do Gate de Qualidade (Quality Gate Checklist)

| # | Critério | Fonte de Evidência | Status |
|---|-----------|----------------|--------|
| 1 | Oportunidade de mercado validada com TAM > limite mínimo viável | Relatório do Trend Researcher | ☐ |
| 2 | ≥3 dores do usuário validadas com dados de suporte | Feedback Synthesizer + UX Researcher | ☐ |
| 3 | Nenhuma questão de compliance bloqueante identificada | Matriz do Legal Compliance Checker | ☐ |
| 4 | Métricas e fontes de dados principais identificadas | Auditoria do Analytics Reporter | ☐ |
| 5 | Stack tecnológico viável e avaliado | Avaliação do Tool Evaluator | ☐ |
| 6 | Sumário executivo entregue com recomendação GO/NO-GO | Executive Summary Generator | ☐ |

## Decisão do Gate (Gate Decision)

- **GO**: Prosseguir para a Fase 1 — Estratégia e Arquitetura
- **NO-GO**: Arquivar achados, documentar aprendizados, redirecionar recursos
- **PIVOT**: Ajustar escopo/direção com base nos achados, refazer a descoberta de forma direcionada

## Handoff para a Fase 1 (Handoff to Phase 1)

```markdown
## Pacote de Handoff da Fase 0 → Fase 1

### Documentos a levar adiante:
1. Market Analysis Report (Trend Researcher)
2. Synthesized Feedback Report (Feedback Synthesizer)
3. Personas e Mapas de Jornada do Usuário (UX Researcher)
4. Data Audit Report (Analytics Reporter)
5. Compliance Requirements Matrix (Legal Compliance Checker)
6. Tech Stack Assessment (Tool Evaluator)
7. Executive Summary com decisão GO (Executive Summary Generator)

### Restrições principais identificadas:
- [Restrições regulatórias do Legal Compliance Checker]
- [Restrições técnicas do Tool Evaluator]
- [Restrições de timing de mercado do Trend Researcher]

### Necessidades prioritárias do usuário (para o Sprint Prioritizer):
1. [Dor 1 — do Feedback Synthesizer]
2. [Dor 2 — do UX Researcher]
3. [Dor 3 — do Feedback Synthesizer]
```

---

*A Fase 0 está concluída quando o Executive Summary Generator entrega uma decisão GO com evidências de suporte dos seis agentes de descoberta.*
