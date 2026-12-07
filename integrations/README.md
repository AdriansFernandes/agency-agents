# 🔌 Integrações (Integrations)

Este diretório contém as integrações e os formatos convertidos da The Agency para
ferramentas de codificação agêntica compatíveis.

## Ferramentas Suportadas (Supported Tools)

- **[Claude Code](#claude-code)** — agentes `.md`, use o repositório diretamente
- **[GitHub Copilot](#github-copilot)** — agentes `.md`, use o repositório diretamente
- **[Antigravity](#antigravity)** — `SKILL.md` por agente em `antigravity/`
- **[Gemini CLI](#gemini-cli)** — arquivos de agente `.md` em `gemini-cli/agents/`
- **[OpenCode](#opencode)** — arquivos de agente `.md` em `opencode/`
- **[OpenClaw](#openclaw)** — workspaces `SOUL.md` + `AGENTS.md` + `IDENTITY.md`
- **[Cursor](#cursor)** — arquivos de regra `.mdc` em `cursor/`
- **[Aider](#aider)** — índice de roster em `CONVENTIONS.md` em `aider/`
- **[Windsurf](#windsurf)** — `.windsurfrules` em `windsurf/`
- **[Kimi Code](#kimi-code)** — especificações de agente em YAML em `kimi/`
- **[Qwen Code](#qwen-code)** — SubAgents `.md` com escopo de projeto em `.qwen/agents/`
- **[Codex](#codex)** — agentes personalizados `.toml` em `codex/`
- **[Mistral Vibe](vibe/README.md)** — agentes `.toml` + arquivos de prompt gerados em `vibe/`
- **Osaurus** -- skills `SKILL.md` geradas em `osaurus/`
- **[Hermes](hermes/README.md)** -- plugin lazy-router gerado em `hermes/`
- **[DeepSeek Harness](#deepseek-harness)** — skills `SKILL.md` em `dsh/`, instaladas em `~/.dsh/skills/`

## Instalação Rápida (Quick Install)

```bash
# Install for all detected tools automatically
./scripts/install.sh

# Install a specific home-scoped tool
./scripts/install.sh --tool antigravity
./scripts/install.sh --tool copilot
./scripts/install.sh --tool openclaw
./scripts/install.sh --tool claude-code
./scripts/install.sh --tool codex
./scripts/install.sh --tool osaurus
./scripts/install.sh --tool hermes

# Gemini CLI needs generated integration files on a fresh clone
./scripts/convert.sh --tool gemini-cli
./scripts/install.sh --tool gemini-cli

# Qwen Code also needs generated SubAgent files on a fresh clone
./scripts/convert.sh --tool qwen
./scripts/install.sh --tool qwen
```

Se você instalar o OpenClaw e o gateway já estiver em execução, reinicie-o depois da instalação:

```bash
openclaw gateway restart
```

Para ferramentas com escopo de projeto, como OpenCode, Cursor, Aider, Windsurf e Qwen
Code, execute
o instalador a partir da raiz do projeto de destino, como mostrado nas seções
específicas de cada ferramenta abaixo.

## Regerar os Arquivos de Integração (Regenerating Integration Files)

Se você adicionar ou modificar agentes, regenere todos os arquivos de integração:

```bash
./scripts/convert.sh
```

---

## Claude Code

A The Agency foi originalmente desenhada para o Claude Code. Os agentes funcionam nativamente
sem conversão.

```bash
cp -r <category>/*.md ~/.claude/agents/
# or install everything at once:
./scripts/install.sh --tool claude-code
```

Veja [claude-code/README.md](claude-code/README.md) para detalhes.

---

## GitHub Copilot

A The Agency também funciona nativamente com o GitHub Copilot. Os agentes podem ser copiados
diretamente para `~/.github/agents/` e `~/.copilot/agents/` sem conversão.

```bash
./scripts/install.sh --tool copilot
```

Veja [github-copilot/README.md](github-copilot/README.md) para detalhes.

---

## Antigravity

As skills são instaladas em `~/.gemini/config/skills/`. Cada agente se torna
uma skill separada com o prefixo `agency-`, para evitar conflitos de nome.

```bash
./scripts/install.sh --tool antigravity
```

Veja [antigravity/README.md](antigravity/README.md) para detalhes.

---

## Gemini CLI

Os agentes são empacotados como subagentes do Gemini CLI.
Os subagentes são instalados em `~/.gemini/agents/`.
Como os arquivos de agente são artefatos gerados, execute
`./scripts/convert.sh --tool gemini-cli` antes de instalar a partir de um clone novo.

```bash
./scripts/convert.sh --tool gemini-cli
./scripts/install.sh --tool gemini-cli
```

Veja [gemini-cli/README.md](gemini-cli/README.md) para detalhes.

---

## OpenCode

Cada agente se torna um arquivo `.md` com escopo de projeto em `.opencode/agents/`.

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool opencode
```

Veja [opencode/README.md](opencode/README.md) para detalhes.

---

## OpenClaw

Cada agente se torna um workspace do OpenClaw contendo `SOUL.md`, `AGENTS.md`
e `IDENTITY.md`.

Antes de instalar, gere os workspaces do OpenClaw:

```bash
./scripts/convert.sh --tool openclaw
```

Depois instale-os:

```bash
./scripts/install.sh --tool openclaw
```

Veja [openclaw/README.md](openclaw/README.md) para detalhes.

---

## Cursor

Cada agente se torna um arquivo de regra `.mdc`. As regras têm escopo de projeto — execute o
instalador a partir da raiz do seu projeto.

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool cursor
```

Veja [cursor/README.md](cursor/README.md) para detalhes.

---

## Aider

`CONVENTIONS.md` é o índice do roster — nome, descrição e o caminho para as
instruções completas de cada agente. O Aider mantém um arquivo de convenções no contexto durante
toda a sessão, então o arquivo lista os agentes em vez de embutir um milhão de
tokens deles.

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool aider
```

Veja [aider/README.md](aider/README.md) para detalhes.

---

## Windsurf

Todos os agentes são consolidados em um único arquivo `.windsurfrules` para a raiz
do seu projeto.

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool windsurf
```

Veja [windsurf/README.md](windsurf/README.md) para detalhes.

---

## Kimi Code

Cada agente é convertido em uma especificação de agente do Kimi Code CLI (formato YAML com
arquivos de system prompt separados). Os agentes são instalados em `~/.config/kimi/agents/`.

Como os arquivos de agente do Kimi são gerados a partir do Markdown-fonte, execute
`./scripts/convert.sh --tool kimi` antes de instalar a partir de um clone novo.

```bash
./scripts/convert.sh --tool kimi
./scripts/install.sh --tool kimi
```

### Uso

Depois da instalação, use um agente com a flag `--agent-file`:

```bash
kimi --agent-file ~/.config/kimi/agents/frontend-developer/agent.yaml
```

Ou em um projeto específico:

```bash
cd /your/project
kimi --agent-file ~/.config/kimi/agents/frontend-developer/agent.yaml \
     --work-dir /your/project
```

Veja [kimi/README.md](kimi/README.md) para detalhes.

---

## Qwen Code

Cada agente se torna um arquivo SubAgent `.md` com escopo de projeto em `.qwen/agents/`.

A partir de um clone novo, gere primeiro os arquivos do Qwen:

```bash
./scripts/convert.sh --tool qwen
```

Depois instale-os a partir da raiz do seu projeto:

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool qwen
```

Veja [qwen/README.md](qwen/README.md) para detalhes.

---

## Codex

Cada agente é convertido em um arquivo TOML de agente personalizado do Codex e
instalado em `~/.codex/agents/`.

Como o Codex usa arquivos TOML gerados em vez do Markdown-fonte
diretamente, execute o conversor antes de instalar a partir de um clone novo:

```bash
./scripts/convert.sh --tool codex
./scripts/install.sh --tool codex
```

Veja [codex/README.md](codex/README.md) para detalhes.

---

## DeepSeek Harness

Cada agente se torna uma skill do DeepSeek Harness (DSH) — um `SKILL.md` com o prefixo
`agency-` — instalada em `~/.dsh/skills/` (ajuste com `DSH_HOME`). Para
skills com escopo de projeto, execute o instalador a partir da raiz do seu projeto com
`DSH_SKILLS_DIR=.dsh/skills`.

```bash
./scripts/convert.sh --tool dsh
./scripts/install.sh --tool dsh
```

Veja [dsh/README.md](dsh/README.md) para detalhes.
