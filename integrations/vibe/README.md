# Integração com o Mistral Vibe

O Mistral Vibe usa dois arquivos por agente:
- Um arquivo de configuração TOML (`~/.vibe/agents/<slug>.toml`)
- Um arquivo de prompt Markdown (`~/.vibe/prompts/<slug>.md`)

Os arquivos gerados vêm de `scripts/convert.sh --tool vibe`, que escreve
uma configuração de agente TOML e um arquivo de prompt Markdown por agente da agency
em `integrations/vibe/agents/` e `integrations/vibe/prompts/`, respectivamente.

## Gerar (Generate)

A partir da raiz do repositório:

```bash
./scripts/convert.sh --tool vibe
```

## Instalação (Install)

Rode o instalador a partir do seu diretório de destino:

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool vibe
```

Isto copia os arquivos gerados para:

```text
~/.vibe/agents/<slug>.toml
~/.vibe/prompts/<slug>.md
```

Você pode sobrescrever o destino usando a variável de ambiente `VIBE_HOME`:

```bash
VIBE_HOME=~/.config/vibe ./scripts/install.sh --tool vibe
```

## Formato Gerado (Generated Format)

Cada par de agente gerado fica em:

```text
integrations/vibe/agents/<slug>.toml
integrations/vibe/prompts/<slug>.md
```

### Arquivo TOML do Agente

A configuração mínima de agente do Vibe:

```toml
agent_type = "agent"
system_prompt_id = "<slug>"
```

Os usuários podem especificar `active_model` nos seus arquivos TOML de agente ou confiar no
modelo default da configuração do Vibe.

### Arquivo Markdown de Prompt

O arquivo de prompt contém:
- Um cabeçalho de título com o nome do agente
- A descrição do agente
- O corpo Markdown completo do agente de origem

## Uso (Usage)

Depois da instalação, referencie os agentes no Mistral Vibe pelo ID do prompt de sistema
(que corresponde ao slug do nome do arquivo).

Exemplo:
```text
Use o agente Code Reviewer para analisar este pull request.
```

## Filtragem (Filtering)

Instale apenas divisões ou agentes específicos:

```bash
# Instale apenas a divisão de engenharia
./scripts/install.sh --tool vibe --division engineering

# Instale apenas o agente code-reviewer
./scripts/install.sh --tool vibe --agent code-reviewer
```

## Regerar (Regenerate)

Depois de modificar os agentes de origem:

```bash
./scripts/convert.sh --tool vibe
./scripts/install.sh --tool vibe
```

## Solução de Problemas (Troubleshooting)

### Mistral Vibe não detectado

Verifique se `vibe` está no seu PATH ou se `~/.vibe/` já existe:

```bash
which vibe
vibe --version
```

### Arquivos de integração não gerados

Gere os artefatos do Vibe antes de instalar:

```bash
./scripts/convert.sh --tool vibe
```
