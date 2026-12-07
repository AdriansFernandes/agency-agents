# Integração com o DeepSeek Harness

Instala o roster completo da Agency como skills do DeepSeek Harness (DSH). Cada agente
recebe o prefixo `agency-` para evitar conflitos com skills nativas.

## Instalação (Install)

```bash
./scripts/install.sh --tool dsh
```

Isto copia os arquivos de `integrations/dsh/` para `${DSH_HOME:-$HOME/.dsh}/skills/`
(escopo de usuário). Defina `DSH_HOME` se a configuração do seu Harness fica em outro
lugar. Para skills com escopo de projeto, rode o instalador com `DSH_SKILLS_DIR=.dsh/skills`
a partir da raiz do seu projeto — esse override específico tem precedência sobre
`DSH_HOME`, e o DSH lê `<project>/.dsh/skills/` automaticamente.

> O DSH descobre skills ao vivo (raízes observadas): skills novas, renomeadas ou
> removidas chegam ao próximo catálogo sem reiniciar. Nenhum arquivo de config a editar.

## Ativar uma Skill (Activate a Skill)

No DSH, as skills são invocáveis pelo usuário e pelo modelo por padrão. Ative um agente
pelo comando de barra ou pelo nome na conversa:

```
/agency-frontend-developer review this React component
```

ou:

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
./scripts/convert.sh --tool dsh
```

## Formato do Arquivo (File Format)

Cada skill é um arquivo `SKILL.md` com o frontmatter padrão do Agent-Skills
(`name` e `description` obrigatórios, nome estrito em kebab-case) e a persona do
agente como corpo:

```markdown
---
name: 'agency-frontend-developer'
description: 'Desenvolvedor frontend especialista em tecnologias web modernas, frameworks React/Vue/Angular, implementação de UI e otimização de performance'
---
...corpo do agente...
```

Isto é idêntico byte a byte à saída de skill do Antigravity e do Osaurus
(formato `skill-md`), então o app Agency Agents o renderiza nativamente.

## Raízes de Skill Varridas pelo DSH (Skill Roots Scanned by DSH)

| Prioridade | Origem | Caminho |
|---|---|---|
| 100 | projeto | `<project>/.dsh/skills` |
| 200 | projeto | `<project>/.agents/skills` |
| 300 | custom | configuração `customSkillDirs` |
| 400 | usuário | `${DSH_HOME:-$HOME/.dsh}/skills` (instalação padrão) |
| 500 | usuário | `~/.agents/skills` |

Skills de projeto (rank 100/200) sombreiam skills de usuário (rank 400/500) de mesmo
nome, então uma instalação de projeto sobrepõe a de escopo de usuário naquele projeto.
