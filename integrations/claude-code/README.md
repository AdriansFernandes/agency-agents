# Integração com o Claude Code

A Agency foi construída para o Claude Code. Nenhuma conversão é necessária — os agentes
funcionam nativamente com o formato existente de `.md` + frontmatter YAML.

## Instalação (Install)

```bash
# Copie todos os agentes para o seu diretório de agentes do Claude Code
./scripts/install.sh --tool claude-code

# Ou copie manualmente uma categoria
cp engineering/*.md ~/.claude/agents/
```

## Ativar um Agente (Activate an Agent)

Em qualquer sessão do Claude Code, referencie um agente pelo nome:

```
Ative o Frontend Developer e me ajude a construir um componente React.
```

```
Use o agente Reality Checker para verificar se esta feature está pronta para produção.
```

## Diretório de Agentes (Agent Directory)

Os agentes são organizados em divisões. Veja o [README principal](../../README.md) para
o roster completo da Agency.
