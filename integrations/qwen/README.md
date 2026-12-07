# Integração com o Qwen Code

O Qwen Code usa arquivos SubAgent `.md` com escopo de projeto em `.qwen/agents/`.

Os arquivos gerados vêm de `scripts/convert.sh --tool qwen`, que escreve um
arquivo Markdown de SubAgent por agente da agency em `integrations/qwen/agents/`.

## Requisitos (Requirements)

Qwen Code **0.25.1 ou posterior**. Versões anteriores tratam cada `${name}` no
prompt de um SubAgent como um valor a preencher e se recusam a iniciar o agente quando
não há valor ("Missing context values for the following keys: …"). Vários agentes
mostram `${name}` nos exemplos de código, então nessas versões eles não podem ser
iniciados. A partir da 0.25.1, o Qwen mantém qualquer `${name}` que não preenche como escrito
([#1081](https://github.com/msitarzewski/agency-agents/issues/1081)).

O Qwen preenche três nomes: `${task_prompt}`, `${hook_context}` e
`${external_inputs_override}`. O `scripts/lint-agents.sh` os rejeita nos corpos dos
agentes, então nenhum texto de agente é substituído no lançamento.

## Gerar (Generate)

A partir da raiz do repositório:

```bash
./scripts/convert.sh --tool qwen
```

## Instalação (Install)

Rode o instalador a partir da raiz do seu projeto de destino:

```bash
cd /your/project && /path/to/agency-agents/scripts/install.sh --tool qwen
```

Isto copia os arquivos de SubAgent gerados para:

```text
.qwen/agents/
```

## Atualizar no Qwen Code (Refresh in Qwen Code)

Depois da instalação:

- rode `/agents manage` no Qwen Code para atualizar a lista de agentes, ou
- reinicie a sessão atual do Qwen Code

## Notas (Notes)

- O Qwen Code tem escopo de projeto, não de home
- Os arquivos Qwen gerados usam frontmatter mínimo: `name`, `description` e
  `tools` opcional
- Se você atualizar agentes neste repositório, regenere a saída do Qwen antes de
  reinstalar
