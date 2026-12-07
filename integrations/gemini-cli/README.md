# Integração com o Gemini CLI

Empacota todos os agentes da Agency como subagentes do Gemini CLI. Esses agentes
são instalados em `~/.gemini/agents/`.

## Instalação (Install)

```bash
# Gere primeiro os arquivos de agente do Gemini CLI
./scripts/convert.sh --tool gemini-cli

# Depois instale-os em ~/.gemini/agents/
./scripts/install.sh --tool gemini-cli
```

## Usar um Agente (Use an Agent)

No Gemini CLI, referencie um agente pelo nome no seu prompt:

```
Use o agente frontend-developer para me ajudar a construir esta UI.
```

Ou invoque o agente diretamente, se a sua versão do Gemini CLI suportar:

```bash
gemini --agent frontend-developer "How should I structure this React component?"
```

## Estrutura (Structure)

```
~/.gemini/agents/
  frontend-developer.md
  backend-architect.md
  reality-checker.md
  ...
```

## Regerar (Regenerate)

```bash
./scripts/convert.sh --tool gemini-cli
```
