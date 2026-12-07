# Integração com o ZCode

[ZCode](https://z.ai) é o harness de agente de código baseado em GLM da Z.ai. Cada agente
da agency é renderizado como um arquivo Markdown de agente independente com frontmatter
`name` e `description`, que o ZCode descobre no seu diretório de agentes.

Os arquivos gerados vêm de `scripts/convert.sh --tool zcode`, que escreve
um arquivo Markdown por agente da agency em `integrations/zcode/agents/`. Esses
arquivos gerados não são versionados (veja `.gitignore`); regenere-os localmente.

## Gerar (Generate)

A partir da raiz do repositório:

```bash
./scripts/convert.sh --tool zcode
```

## Instalação (Install)

Rode o instalador a partir do seu diretório de destino:

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool zcode
```

Os agentes são instalados em `~/.zcode/agents/<slug>.md` (escopo de usuário) — o diretório
de onde o ZCode lê subagentes. Use `--division` / `--agent` para instalar um subconjunto,
ou defina `ZCODE_AGENTS_DIR` para sobrescrever o destino.
