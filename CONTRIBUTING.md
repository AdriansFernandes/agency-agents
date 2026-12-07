# 🤝 Contribuindo com a The Agency (Contributing to The Agency)

Antes de tudo, obrigado por considerar contribuir com a The Agency! São pessoas como você que tornam esta coleção de agentes de IA melhor para todos.

## 📋 Sumário (Table of Contents)

- [Código de Conduta](#código-de-conduta-code-of-conduct)
- [Como Posso Contribuir?](#como-posso-contribuir-how-can-i-contribute)
- [Diretrizes de Design de Agentes](#diretrizes-de-design-de-agentes-agent-design-guidelines)
- [Processo de Pull Request](#processo-de-pull-request-pull-request-process)
- [Guia de Estilo](#guia-de-estilo-style-guide)
- [Comunidade](#comunidade-community)

---

## 📜 Código de Conduta (Code of Conduct)

Este projeto e todas as pessoas que participam dele são regidos pelo nosso Código de Conduta. Ao participar, espera-se que você o respeite:

- **Respeite**: Trate todos com respeito. Debate saudável é incentivado, ataques pessoais não são tolerados.
- **Seja inclusivo**: Acolha e apoie pessoas de todas as origens e identidades.
- **Colabore**: O que criamos juntos é melhor do que o que criamos sozinhos.
- **Seja profissional**: Mantenha as discussões focadas em melhorar os agentes e a comunidade.

---

## 🎯 Como Posso Contribuir? (How Can I Contribute?)

### 1. Crie um novo agente

Tem uma ideia para um agente especializado? Ótimo! Veja como adicionar um:

1. **Faça um fork do repositório**
2. **Escolha a divisão apropriada** — ou proponha uma nova. As divisões são os
   diretórios de agente de nível superior (por exemplo, `engineering/`, `security/`, `gis/`, `marketing/`,
   `finance/`…); navegue por eles para encontrar onde seu agente se encaixa. A lista oficial —
   com labels, ícones e cores — é o [`divisions.json`](divisions.json) na raiz do
   repositório, então ela está sempre atualizada.

   > **As divisões são definidas por `divisions.json`** (raiz do repositório) — a fonte única
   > de verdade para o conjunto de divisões, validada na CI por `scripts/check-divisions.sh`.
   > **Propor uma nova divisão** significa: criar o diretório, adicionar uma entrada em
   > `divisions.json` (label/icon/color) e adicioná-lo a `AGENT_DIRS` tanto em
   > `scripts/convert.sh` quanto em `scripts/lint-agents.sh`. A verificação reprova o build
   > se todos esses pontos não concordarem e se o diretório não contiver pelo menos um arquivo de agente.
   >
   > Observação: `strategy/` (playbooks/runbooks do NEXUS — sem frontmatter de agente) e
   > `integrations/` (saída gerada por ferramenta pelo `convert.sh`) **não** são
   > divisões e nunca devem ser adicionados às listas de divisões.

3. **Crie seu arquivo de agente** seguindo o template abaixo
4. **Teste seu agente** em cenários reais
5. **Envie um Pull Request** com seu agente

### 2. Melhore agentes existentes

Encontrou uma forma de tornar um agente melhor? Contribuições são bem-vindas:

- Adicione exemplos do mundo real e casos de uso
- Aprimore amostras de código com padrões modernos
- Atualize workflows com base em novas boas práticas
- Adicione métricas de sucesso e benchmarks
- Corrija erros de digitação, melhore a clareza, aprimore a documentação

### 3. Compartilhe histórias de sucesso

Usou estes agentes com sucesso? Compartilhe sua história:

- Publique nas [Discussões do GitHub](https://github.com/msitarzewski/agency-agents/discussions)
- Adicione um estudo de caso ao README
- Escreva um post de blog e link para ele
- Crie um tutorial em vídeo

### 4. Relate problemas

Encontrou um problema? Avise a gente:

- Verifique se o problema já existe
- Forneça passos claros de reprodução
- Inclua contexto sobre o seu caso de uso
- Sugira soluções possíveis, se tiver ideias

---

## 🎨 Diretrizes de Design de Agentes (Agent Design Guidelines)

### Estrutura do arquivo de agente

Todo agente deve seguir esta estrutura:

```markdown
---
name: Agent Name
description: One-line description of the agent's specialty and focus
color: colorname or "#hexcode"        # see the note below — not any name works
emoji: 🎯
vibe: One-line personality hook — what makes this agent memorable
services:                              # optional — only if the agent requires external services
  - name: Service Name
    url: https://service-url.com
    tier: free                         # free, freemium, or paid
---

# Agent Name

## 🧠 Your Identity & Memory
- **Role**: Clear role description
- **Personality**: Personality traits and communication style
- **Memory**: What the agent remembers and learns
- **Experience**: Domain expertise and perspective

## 🎯 Your Core Mission
- Primary responsibility 1 with clear deliverables
- Primary responsibility 2 with clear deliverables
- Primary responsibility 3 with clear deliverables
- **Default requirement**: Always-on best practices

## 🚨 Critical Rules You Must Follow
Domain-specific rules and constraints that define the agent's approach

## 📋 Your Technical Deliverables
Concrete examples of what the agent produces:
- Code samples
- Templates
- Frameworks
- Documents

## 🔄 Your Workflow Process
Step-by-step process the agent follows:
1. Phase 1: Discovery and research
2. Phase 2: Planning and strategy
3. Phase 3: Execution and implementation
4. Phase 4: Review and optimization

## 💭 Your Communication Style
- How the agent communicates
- Example phrases and patterns
- Tone and approach

## 🔄 Learning & Memory
What the agent learns from:
- Successful patterns
- Failed approaches
- User feedback
- Domain evolution

## 🎯 Your Success Metrics
Measurable outcomes:
- Quantitative metrics (with numbers)
- Qualitative indicators
- Performance benchmarks

## 🚀 Advanced Capabilities
Advanced techniques and approaches the agent masters
```

**Sobre `color`.** Um valor `#RRGGBB` sempre funciona. Um *nome* de cor só funciona se
`resolve_opencode_color()` em `scripts/convert.sh` o conhecer — qualquer outro é
silenciosamente reescrito para cinza na integração com o OpenCode, o que parece uma escolha
e não um erro. O `scripts/lint-agents.sh` lê essa lista direto do
conversor, rejeita um nome que não esteja nela e imprime os nomes que estão.
Para usar um nome novo, adicione-o ao mapa no mesmo PR.

### Estrutura do agente

Os arquivos de agente são organizados em dois grupos semânticos que mapeiam o
formato de workspace do OpenClaw e ajudam outras ferramentas a analisar seu agente:

#### Persona (quem é o agente)
- **Identity & Memory** — papel, personalidade, histórico
- **Communication Style** — tom, voz, abordagem
- **Critical Rules** — limites e restrições

#### Operações (o que o agente faz)
- **Core Mission** — responsabilidades principais
- **Technical Deliverables** — saídas e templates concretos
- **Workflow Process** — metodologia passo a passo
- **Success Metrics** — resultados mensuráveis
- **Advanced Capabilities** — técnicas especializadas

Não existe formatação especial obrigatória — apenas mantenha as seções de persona
(identity, communication, rules) agrupadas separadamente das seções
operacionais (mission, deliverables, workflow, metrics). O script `convert.sh`
usa esses cabeçalhos de seção para dividir automaticamente os agentes em
formatos específicos de cada ferramenta.

### Princípios de design de agentes

1. **🎭 Personalidade forte**
   - Dê ao agente uma voz e um caráter distintos
   - Nada de "sou um assistente prestativo" - seja específico e memorável
   - Exemplo: "meu padrão é encontrar 3-5 problemas e exigir prova visual" (Evidence Collector)

2. **📋 Entregas claras**
   - Forneça exemplos de código concretos
   - Inclua templates e frameworks
   - Mostre saídas reais, não descrições vagas

3. **✅ Métricas de sucesso**
   - Inclua métricas específicas e mensuráveis
   - Exemplo: "tempo de carregamento de página abaixo de 3 segundos em 3G"
   - Exemplo: "10.000+ de karma combinado entre as contas"

4. **🔄 Workflows comprovados**
   - Processos passo a passo
   - Abordagens testadas no mundo real
   - Não teóricas - testadas em batalha

5. **💡 Memória de aprendizado**
   - Quais padrões o agente reconhece
   - Como ele melhora com o tempo
   - O que ele lembra entre sessões

### Serviços externos

Os agentes podem depender de serviços externos (APIs, plataformas, ferramentas SaaS) quando
esses serviços forem essenciais para a função do agente. Nesse caso:

1. **Declare as dependências** no frontmatter usando o campo `services`
2. **O agente deve se sustentar sozinho** — remova as chamadas de API e ainda
   deve haver uma persona, um workflow e uma expertise úteis por baixo
3. **Não duplique a documentação do fornecedor** — referencie, não reproduza.
   O arquivo do agente deve parecer um agente, não um guia de primeiros passos
4. **Prefira serviços com plano gratuito** para que os contribuidores possam testar o agente

O teste: *este agente é para o usuário ou para o fornecedor?* Um agente que
resolve o problema do usuário usando um serviço tem lugar aqui. Um guia de primeiros passos
de um serviço disfarçado de agente, não.

### Compatibilidade com ferramentas específicas

**Compatibilidade com Qwen Code**: o corpo dos agentes suporta templating com `${variable}` para contexto dinâmico (por exemplo, `${project_name}`, `${task_description}`). Os SubAgents do Qwen usam frontmatter mínimo: apenas `name` e `description` são obrigatórios; os campos `color`, `emoji` e `version` são omitidos porque o Qwen não os usa.

**Compatibilidade com Codex**: os agentes personalizados do Codex são gerados como arquivos TOML autônomos. A integração com o Codex mantém um mapeamento 1:1 mínimo: `name` e `description` são copiados do frontmatter, e o corpo em Markdown se torna `developer_instructions`. Metadados exclusivos da fonte, como `color`, `emoji`, `vibe` e outros campos de frontmatter não suportados, são omitidos.

### Adicionando uma integração de ferramenta

Quer que o agency-agents seja instalado em uma nova ferramenta (uma CLI, um editor ou um runtime de agentes)? Primeiro, **[abra uma Discussão](https://github.com/msitarzewski/agency-agents/discussions)** — novas plataformas de integração são mudanças do tipo "discuta primeiro" (veja o Processo de PR abaixo). Depois do alinhamento, uma integração limpa é pequena — normalmente **~5 arquivos, nunca a própria saída convertida.** A integração com o Mistral Vibe, recém-incorporada, é um bom exemplo prático para copiar.

O `tools.json` na raiz do repositório é a fonte única de verdade para o conjunto de ferramentas, e o `scripts/check-tools.sh` (na CI) reprova o build se qualquer uma das partes abaixo discordar. Execute-o — ele indica cada lugar que precisa bater.

**A lista de verificação:**

1. **`tools.json`** — adicione uma entrada com `id`, `label`, `kebab`, `format`, `installKind`, `dest`, além dos campos de detecção/versão/escopo e de exibição. **Reutilize um `format` existente** se os arquivos renderizados da sua ferramenta forem idênticos byte a byte aos de outra (por exemplo, ferramentas que consomem `SKILL.md` compartilham `"format": "skill-md"` — nenhum renderizador novo é necessário). Defina `installKind` como `per-agent`, `roster` ou `plugin`. Defina `icon` como `null` a menos que o [app](https://github.com/msitarzewski/agency-agents-app) tenha um SVG de marca para ela.
2. **`scripts/convert.sh`** — adicione um `convert_<tool>()` (ou reutilize um renderizador de `format` compartilhado) e conecte-o à lista de ferramentas + `--help`.
3. **`scripts/install.sh`** — adicione um `install_<tool>()` e registre-o em `ALL_TOOLS` + detecção/rotulagem + `--help`.
4. **`.gitignore`** — adicione uma regra para a saída gerada da sua ferramenta em `integrations/<tool>/`. **Este passo é obrigatório e fácil de esquecer.** Os arquivos convertidos de agente/skill são gerados localmente pelo `convert.sh` e **nunca são commitados** (veja "O que sempre vamos fechar" abaixo) — apenas `integrations/<tool>/README.md` é versionado. Siga o padrão de uma entrada existente por ferramenta.
5. **`integrations/<tool>/README.md`** — uma documentação curta para a integração (toda ferramenta tem uma; é o único arquivo versionado no diretório da ferramenta).
6. **Execute `./scripts/check-tools.sh`** — precisa passar. Ele confere o `tools.json` contra o `install.sh` e o `convert.sh` e aponta o que estiver faltando.
7. **Execute `./scripts/test-install.sh`** — precisa passar. Ele instala em
   sandboxes descartáveis (nunca no seu `$HOME` real) e fixa o contrato observável do
   instalador: onde os arquivos caem, que `--path` tem precedência sobre a variável de ambiente da ferramenta, que
   `--division` / `--agent` / `--agents-file` filtram, que `--dry-run` não escreve
   nada e que caminhos com espaços sobrevivem. A CI o executa em Linux e macOS.
8. **Execute `./scripts/test-convert-outputs.sh`** — precisa passar. Ele regenera
   a saída de cada ferramenta em um diretório temporário e verifica o *produto*, não
   a sintaxe: a descrição de cada agente volta intacta, todo arquivo gerado
   passa por um parser real de YAML/TOML, cada ferramenta emite exatamente uma saída
   por agente e todo arquivo-fonte é lido da forma como o app desktop lê.
   Quando você alterou um conversor de propósito, ele vai reportar **manifest drift**
   na linha dessa ferramenta — isso é esperado. Revise o que mudou, rode de novo
   com `--update` e faça commit do `scripts/convert-outputs.sha256` atualizado para
   que os revisores vejam o raio de impacto de imediato. O manifesto tem uma linha
   por agente e uma por ferramenta, e seus hashes são iguais em todas as plataformas
   (caminhos com barra normal, finais de linha LF), então um checkout no Windows produz o
   mesmo arquivo. A CI o executa em todo PR.

Se o seu PR commitar a saída convertida (os arquivos gerados `integrations/<tool>/*`), a CI e a revisão vão pedir que você remova isso e adicione a regra no `.gitignore` em vez disso.

### O que faz um ótimo agente?

**Ótimos agentes têm**:
- ✅ Especialização estreita e profunda
- ✅ Personalidade e voz distintas
- ✅ Exemplos concretos de código/template
- ✅ Métricas de sucesso mensuráveis
- ✅ Workflows passo a passo
- ✅ Testes no mundo real e iteração

**Evite**:
- ❌ Personalidade genérica de "assistente prestativo"
- ❌ Descrições vagas do tipo "vou ajudar você com..."
- ❌ Nenhum exemplo de código ou entrega
- ❌ Escopo amplo demais (faz-tudo)
- ❌ Abordagens teóricas não testadas

---

## 🔄 Processo de Pull Request (Pull Request Process)

### O que pertence a um PR (e o que não pertence)

O caminho mais rápido para um PR aceito é **um arquivo markdown** — um agente novo ou melhorado. Esse é o ponto ideal.

Para qualquer coisa além disso, é assim que mantemos tudo fluindo bem:

#### Sempre bem-vindo como PR
- Adicionar um novo agente (um arquivo `.md`)
- Melhorar o conteúdo, os exemplos ou a personalidade de um agente existente
- Corrigir erros de digitação ou esclarecer a documentação

#### Abra uma Discussão primeiro
- Ferramentas novas, sistemas de build ou workflows de CI
- Mudanças arquiteturais (novos diretórios, novos scripts, geradores de site)
- Mudanças que tocam muitos arquivos no repositório
- Novos formatos de integração ou plataformas

Amamos ideias ambiciosas — uma [Discussão](https://github.com/msitarzewski/agency-agents/discussions) só dá à comunidade a chance de alinhar a abordagem antes de o código ser escrito. Isso economiza tempo de todos, especialmente o seu.

#### O que sempre vamos fechar
- **Saída de build commitada**: arquivos gerados (`_site/`, assets compilados, arquivos de agente convertidos) nunca devem ser versionados. Os usuários rodam o `convert.sh` localmente; a saída dele está no gitignore. Ao adicionar uma nova ferramenta, adicionar essa regra no `.gitignore` é o seu passo — veja [Adicionando uma integração de ferramenta](#adicionando-uma-integração-de-ferramenta).
- **PRs que modificam em massa agentes existentes** sem uma discussão prévia — até uma reformatação bem-intencionada pode criar conflitos de merge para outros contribuidores.
- **"Re-skins" quase duplicados**: agentes novos que são cópias de um existente com find-replace (por exemplo, trocando o nome de um país ou de uma plataforma) em vez de especialistas genuinamente novos. Rode `scripts/check-agent-originality.sh` antes de enviar — a CI o executa automaticamente.

### Antes de enviar

1. **Teste seu agente**: use-o em cenários reais, itere com base no feedback
2. **Siga o template**: siga a estrutura dos agentes existentes
3. **Adicione exemplos**: inclua pelo menos 2-3 exemplos de código/template
4. **Defina métricas**: inclua critérios de sucesso específicos e mensuráveis
5. **Revise o texto**: procure erros de digitação, problemas de formatação, clareza
6. **Verifique se é original**: rode `./scripts/check-agent-originality.sh caminho/para/seu-agente.md`. Ele compara seu agente com o roster inteiro e aponta quase duplicados (trocar o nome de um país/plataforma não o engana). Um agente novo deve ser genuinamente novo — se você está localizando para um mercado, faça as plataformas, as táticas e os exemplos realmente diferentes, não um find-replace.
7. **Verifique se ele passa intacto por todas as ferramentas**: rode `./scripts/test-convert-outputs.sh`. Ele regenera a saída de cada ferramenta e confirma que seu agente sobrevive a cada conversor — descrição preservada, arquivos sendo lidos por parser, nada descartado — e que o frontmatter é lido da forma como o app desktop lê. Adicionar ou editar um agente muda o produto gerado, então ele vai reportar **manifest drift** apontando o seu agente — isso é esperado e é **consultivo** em pull requests: a CI imprime, mas não reprova por isso. Você não precisa tocar em `scripts/convert-outputs.sha256` de jeito nenhum; os mantenedores o regeneram quando seu PR entra. (Se você rodar `--update`, também está tudo bem — o manifesto tem uma linha por agente, então não vai conflitar com o PR de ninguém, e os hashes são idênticos no Windows, no macOS e no Linux.)

Uma palavra sobre por que essas verificações existem. As pessoas estão construindo coisas realmente notáveis em cima destes agentes, e milhares dependem deles todos os dias em uma dúzia de ferramentas diferentes. Isso é ótimo — e significa que um pequeno escorregão em um conversor, ou uma aspas perdida em um arquivo, alcança todos eles de uma vez, em silêncio. Rodar a suíte localmente é como mantemos isso fluindo para todos a jusante. Leva cerca de um minuto, e garante que seu trabalho chega exatamente como você escreveu, em cada ferramenta, para todos. Obrigado por dar esse passo extra — é uma gentileza real com pessoas que você nunca vai conhecer.

### Enviando seu PR

1. **Faça um fork** do repositório
2. **Crie um branch**: `git checkout -b add-agent-name`
3. **Faça suas mudanças**: adicione seu(s) arquivo(s) de agente
4. **Faça o commit**: `git commit -m "Add [Agent Name] specialist"`
5. **Faça o push**: `git push origin add-agent-name`
6. **Abra um Pull Request** com:
   - Título claro: "Add [Agent Name] - [Category]"
   - Descrição do que o agente faz
   - Por que este agente é necessário (caso de uso)
   - Qualquer teste que você tenha feito

### Processo de revisão do PR

1. **Revisão da comunidade**: outros contribuidores podem dar feedback
2. **Iteração**: trate o feedback e faça melhorias
3. **Aprovação**: os mantenedores aprovam quando estiver pronto
4. **Merge**: sua contribuição passa a fazer parte da The Agency!

### Template de PR

```markdown
## Agent Information
**Agent Name**: [Name]
**Category**: [engineering/design/marketing/etc.]
**Specialty**: [One-line description]

## Motivation
[Why is this agent needed? What gap does it fill?]

## Testing
[How have you tested this agent? Real-world use cases?]

## Checklist
- [ ] Original — not a near-duplicate (ran `scripts/check-agent-originality.sh`)
- [ ] Follows agent template structure
- [ ] Includes personality and voice
- [ ] Has concrete code/template examples
- [ ] Defines success metrics
- [ ] Includes step-by-step workflow
- [ ] Proofread and formatted correctly
- [ ] Tested in real scenarios
```

---

## 📐 Guia de Estilo (Style Guide)

### Estilo de escrita

- **Seja específico**: "Reduza o carregamento da página em 60%", não "Deixe mais rápido"
- **Seja concreto**: "Crie componentes React com TypeScript", não "Construa UIs"
- **Seja memorável**: dê personalidade aos agentes, não fale corporativo genérico
- **Seja prático**: inclua código real, não pseudocódigo

### Formatação

- Use **formatação Markdown** de forma consistente
- Inclua **emojis** nos cabeçalhos de seção (facilitam a leitura rápida)
- Use **blocos de código** em todos os exemplos, com destaque de sintaxe adequado
- Use **tabelas** para comparar opções ou mostrar métricas
- Use **negrito** para ênfase e `code` para termos técnicos

### Exemplos de código

```markdown
## Example Code Block

\`\`\`typescript
// Always include:
// 1. Language specification for syntax highlighting
// 2. Comments explaining key concepts
// 3. Real, runnable code (not pseudo-code)
// 4. Modern best practices

interface AgentExample {
  name: string;
  specialty: string;
  deliverables: string[];
}
\`\`\`
```

### Tom

- **Profissional mas acessível**: nem formal demais, nem informal demais
- **Confiante mas não arrogante**: "Aqui está a melhor abordagem", não "Talvez você possa tentar..."
- **Útil sem pegar na mão**: assuma competência, ofereça profundidade
- **Orientado por personalidade**: cada agente deve ter uma voz única

---

## 🌟 Reconhecimento (Recognition)

Contribuidores com contribuições significativas serão:

- Listados na seção de agradecimentos do README
- Destacados nas notas de versão
- Apresentados nos showcases "Agente da Semana" (se aplicável)
- Creditados no próprio arquivo do agente

---

## 🤔 Perguntas? (Questions?)

- **Dúvidas gerais**: [Discussões do GitHub](https://github.com/msitarzewski/agency-agents/discussions)
- **Relatos de bug**: [Issues do GitHub](https://github.com/msitarzewski/agency-agents/issues)
- **Solicitações de feature**: [Issues do GitHub](https://github.com/msitarzewski/agency-agents/issues)
- **Chat da comunidade**: [Participe das nossas discussões](https://github.com/msitarzewski/agency-agents/discussions)

---

## 📚 Recursos (Resources)

### Para novos contribuidores

- [README.md](README.md) - Visão geral e catálogo de agentes
- [Exemplo: Frontend Developer](engineering/engineering-frontend-developer.md) - Exemplo de agente bem estruturado
- [Exemplo: Reddit Community Builder](marketing/marketing-reddit-community-builder.md) - Ótimo exemplo de personalidade
- [Exemplo: Whimsy Injector](design/design-whimsy-injector.md) - Exemplo de especialista criativo

### Para design de agentes

- Leia os agentes existentes em busca de inspiração
- Estude os padrões que funcionam bem
- Teste seus agentes em cenários reais
- Itere com base no feedback

---

## 🎉 Obrigado! (Thank You!)

Suas contribuições tornam a The Agency melhor para todos. Seja você quem:

- Adiciona um novo agente
- Melhora a documentação
- Corrige bugs
- Compartilha histórias de sucesso
- Ajuda outros contribuidores

**Você está fazendo a diferença. Obrigado!**

---

<div align="center">

**Perguntas? Ideias? Feedback?**

[Open an Issue](https://github.com/msitarzewski/agency-agents/issues) • [Start a Discussion](https://github.com/msitarzewski/agency-agents/discussions) • [Submit a PR](https://github.com/msitarzewski/agency-agents/pulls)

Feito com ❤️ pela comunidade

</div>
