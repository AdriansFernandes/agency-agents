# Integração com o GitHub Copilot

A Agency funciona com o GitHub Copilot sem nenhuma configuração extra. Nenhuma
conversão é necessária — os agentes usam o formato existente de `.md` + frontmatter YAML.

## Instalação (Install)

```bash
# Copie todos os agentes para os seus diretórios de agentes do GitHub Copilot
./scripts/install.sh --tool copilot

# Ou copie manualmente uma categoria
cp engineering/*.md ~/.github/agents/
cp engineering/*.md ~/.copilot/agents/
```

## Ativar um Agente (Activate an Agent)

Em qualquer sessão do GitHub Copilot, referencie um agente pelo nome:

```
Ative o Frontend Developer e me ajude a construir um componente React.
```

```
Use o agente Reality Checker para verificar se esta feature está pronta para produção.
```

## Diretório de Agentes (Agent Directory)

Os agentes são organizados em divisões. Veja o [README principal](../../README.md) para
o roster atual completo.
