# Integração com o Codex

Converte todos os agentes da Agency em arquivos TOML de agentes personalizados do
Codex. Cada agente de origem vira um arquivo `.toml` independente contendo os campos
mínimos exigidos pelo Codex: `name`, `description` e `developer_instructions`.

## Instalação (Installation)

### Pré-requisitos

- [Codex](https://developers.openai.com/codex/overview) instalado

### Converter e instalar

```bash
# Gere os arquivos de integração (necessário em um clone novo)
./scripts/convert.sh --tool codex

# Instale os agentes
./scripts/install.sh --tool codex
```

Isto copia os arquivos de agente gerados para `~/.codex/agents/`.

## Formato Gerado (Generated Format)

Cada arquivo gerado fica em:

```text
integrations/codex/agents/<slug>.toml
```

O mapeamento é intencionalmente mínimo:

- `name` é copiado do frontmatter de origem sem alteração
- `description` é copiado do frontmatter de origem sem alteração
- `developer_instructions` contém o corpo Markdown completo sem alteração

Metadados que existem só na origem, como `color`, `emoji`, `vibe` e outros campos
de frontmatter não suportados, são omitidos.

## Uso (Usage)

Depois da instalação, referencie o agente personalizado pelo nome no Codex:

```text
Use o agente Frontend Developer para revisar este componente.
```

O Codex usa o campo `name` dentro do arquivo TOML como fonte de verdade, então o slug
do nome do arquivo gerado serve apenas para segurança no sistema de arquivos.

## Regerar (Regenerate)

Depois de modificar os agentes de origem:

```bash
./scripts/convert.sh --tool codex
./scripts/install.sh --tool codex
```

## Solução de Problemas (Troubleshooting)

### Integração com o Codex não encontrada

Gere os artefatos do Codex antes de instalar:

```bash
./scripts/convert.sh --tool codex
```

### Codex não detectado

Verifique se `codex` está no seu PATH ou se `~/.codex/` já existe:

```bash
which codex
codex --help
```
