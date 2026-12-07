# Integração com o Kimi Code CLI

Converte todos os agentes da Agency em especificações de agente do Kimi Code CLI. Cada agente
vira um diretório contendo `agent.yaml` (especificação do agente) e `system.md` (prompt
de sistema).

## Instalação (Installation)

### Pré-requisitos

- [Kimi Code CLI](https://github.com/MoonshotAI/kimi-cli) instalado

### Instalar

```bash
# Gere os arquivos de integração (necessário em um clone novo)
./scripts/convert.sh --tool kimi

# Instale os agentes
./scripts/install.sh --tool kimi
```

Isto copia os agentes para `~/.config/kimi/agents/`.

## Uso (Usage)

### Ativar um Agente

Use a flag `--agent-file` para carregar um agente específico:

```bash
kimi --agent-file ~/.config/kimi/agents/frontend-developer/agent.yaml
```

### Em um Projeto

```bash
cd /your/project
kimi --agent-file ~/.config/kimi/agents/frontend-developer/agent.yaml \
     --work-dir /your/project \
     "Review this React component for performance issues"
```

### Listar Agentes Instalados

```bash
ls ~/.config/kimi/agents/
```

## Estrutura do Agente (Agent Structure)

Cada diretório de agente contém:

```
~/.config/kimi/agents/frontend-developer/
├── agent.yaml    # Especificação do agente (tools, subagents)
└── system.md     # Prompt de sistema com personalidade e instruções
```

### Formato do agent.yaml

```yaml
version: 1
agent:
  name: frontend-developer
  extend: default  # Herda do agente default nativo do Kimi
  system_prompt_path: ./system.md
  tools:
    - "kimi_cli.tools.shell:Shell"
    - "kimi_cli.tools.file:ReadFile"
    # ... todas as ferramentas padrão
```

## Regerar (Regenerate)

Depois de modificar os agentes de origem:

```bash
./scripts/convert.sh --tool kimi
./scripts/install.sh --tool kimi
```

## Solução de Problemas (Troubleshooting)

### Arquivo de agente não encontrado

Garanta que você rodou `convert.sh` antes de `install.sh`:

```bash
./scripts/convert.sh --tool kimi
```

### Kimi CLI não detectado

Verifique se `kimi` está no seu PATH:

```bash
which kimi
kimi --version
```

### YAML inválido

Valide os arquivos gerados:

```bash
python3 -c "import yaml; yaml.safe_load(open('integrations/kimi/frontend-developer/agent.yaml'))"
```
