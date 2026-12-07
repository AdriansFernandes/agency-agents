# Integração com o Antigravity

Instala o roster completo da Agency como skills do Antigravity. Cada agente recebe o
prefixo `agency-` para evitar conflitos com skills já existentes.

## Instalação (Install)

```bash
./scripts/install.sh --tool antigravity
```

Isto copia os arquivos de `integrations/antigravity/` para
`~/.gemini/config/skills/` (global). Para skills com escopo de projeto, o Antigravity
também lê `<project>/.agents/skills/`.

## Ativar uma Skill (Activate a Skill)

No Antigravity, ative um agente pelo slug dele:

```
Use a skill agency-frontend-developer para revisar este componente.
```

Os slugs disponíveis seguem o padrão `agency-<agent-name>`, por exemplo:
- `agency-frontend-developer`
- `agency-backend-architect`
- `agency-reality-checker`
- `agency-growth-hacker`

## Regerar (Regenerate)

Depois de modificar agentes, regenere os arquivos de skill:

```bash
./scripts/convert.sh --tool antigravity
```

## Formato do Arquivo (File Format)

Cada skill é um arquivo `SKILL.md` com frontmatter compatível com o Antigravity:

```yaml
---
name: agency-frontend-developer
description: Desenvolvedor frontend especialista em...
risk: low
source: community
date_added: '2026-03-08'
---
```
