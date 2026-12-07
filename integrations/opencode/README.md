# Integração com o OpenCode

> **❌ Não faça isso:**
>
> ```bash
> # ERRADO — vai falhar com erros de validação de schema
> cp agency-agents/engineering/*.md .opencode/agents/
> ```
>
> **✅ Faça isto em vez disso:**
>
> ```bash
> /path/to/agency-agents/scripts/install.sh --tool opencode
> ```
>
> Os arquivos de origem usam cores nomeadas e um campo `tools` que o OpenCode rejeita.
> O instalador os converte para hex `#RRGGBB` e remove os campos incompatíveis
> automaticamente.

Os agentes do OpenCode são arquivos `.md` com frontmatter YAML armazenados em
`.opencode/agents/`. O conversor mapeia cores nomeadas para códigos hex e adiciona
`mode: subagent` para que os agentes sejam invocados sob demanda via `@agent-name` em vez
de poluir o seletor de agente principal.

## Instalação (Install)

```bash
# Rode a partir da raiz do seu projeto
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool opencode
```

Isto cria os arquivos `.opencode/agents/<slug>.md` no diretório do seu projeto.

## Ativar um Agente (Activate an Agent)

No OpenCode, invoque um subagente com o prefixo `@`:

```
@frontend-developer me ajude a construir este componente.
```

```
@reality-checker revise este PR.
```

Você também pode selecionar agentes no seletor de agentes da UI do OpenCode.

## Formato do Agente (Agent Format)

Cada arquivo de agente gerado contém:

```yaml
---
name: Frontend Developer
description: Desenvolvedor frontend especialista em tecnologias web modernas...
mode: subagent
color: "#00FFFF"
---
```

- **mode: subagent** — o agente fica disponível sob demanda, não aparece na lista principal de alternância por Tab
- **color** — código hex (cores nomeadas dos arquivos de origem são convertidas automaticamente)

## Projeto vs Global (Project vs Global)

Os agentes em `.opencode/agents/` têm **escopo de projeto**. Para deixá-los disponíveis
globalmente em todos os projetos, gere primeiro os arquivos de agente e depois instale
com `--path`:

```bash
./scripts/convert.sh --tool opencode
./scripts/install.sh --tool opencode --path ~/.config/opencode/agents
```

## Regerar (Regenerate)

```bash
./scripts/convert.sh --tool opencode
```
