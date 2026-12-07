# Integração com o Cursor

Converte o roster completo da Agency em arquivos de regra `.mdc` do Cursor. As regras têm
**escopo de projeto** — instale-as a partir da raiz do seu projeto.

## Instalação (Install)

```bash
# Rode a partir da raiz do seu projeto
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool cursor
```

Isto cria os arquivos `.cursor/rules/<agent-slug>.mdc` no seu projeto.

## Ativar uma Regra (Activate a Rule)

No Cursor, referencie um agente no seu prompt:

```
@frontend-developer Review this React component for performance issues.
```

Ou habilite uma regra como sempre ativa editando o frontmatter dela:

```yaml
---
description: Desenvolvedor frontend especialista...
globs: "**/*.tsx,**/*.ts"
alwaysApply: true
---
```

## Regerar (Regenerate)

```bash
./scripts/convert.sh --tool cursor
```
