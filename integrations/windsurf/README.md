# Integração com o Windsurf

O roster completo da Agency é consolidado em um único arquivo `.windsurfrules`.
As regras têm **escopo de projeto** — instale-as a partir da raiz do seu projeto.

## Instalação (Install)

```bash
# Rode a partir da raiz do seu projeto
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool windsurf
```

## Ativar um Agente (Activate an Agent)

No Windsurf, referencie um agente pelo nome no seu prompt:

```
Use o agente Frontend Developer para construir este componente.
```

## Regerar (Regenerate)

```bash
./scripts/convert.sh --tool windsurf
```
