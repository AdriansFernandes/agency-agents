# Plugin Router Agency Agents do Hermes

Gerado por `scripts/convert.sh --tool hermes`.

Esta integração instala um único plugin do Hermes chamado `agency-agents-router` em vez
de adicionar centenas de skills geradas em `skills.external_dirs`. O Hermes enxerga uma
superfície de ferramentas pequena e fixa na inicialização, enquanto o roster completo da Agency
fica armazenado em disco em `data/agents.json` e é buscado/carregado de forma lazy.

Quantidade de agentes gerados: 282

## Ferramentas Expostas ao Hermes (Tools exposed to Hermes)

- `agency_agents_search` — encontra especialistas compatíveis por query/divisão.
- `agency_agents_inspect` — inspeciona os metadados ou o corpo completo de um especialista.
- `agency_agents_load` — monta o prompt de um especialista para a tarefa atual.
- `agency_agents_delegate` — delega pelo ciclo de vida público de subagente do Hermes.

Cada ferramenta é registrada com o schema completo de function-tool do Hermes, incluindo
seu nome, a descrição e os `parameters` em JSON. Os argumentos disponíveis são:

| Ferramenta | Argumentos |
| --- | --- |
| `agency_agents_search` | `query` (obrigatório), `division` e `limit` opcionais |
| `agency_agents_inspect` | `agent` ou `slug`, `include_body` opcional |
| `agency_agents_load` | `agent` ou `slug`, `task` opcional |
| `agency_agents_delegate` | `agent` ou `slug`, `task` (obrigatório) |

O fluxo normal é: buscar por capacidade, pegar um `slug` retornado e então inspecionar,
carregar ou delegar para esse especialista. Você pode pedir isso ao Hermes em linguagem
natural; chamadas diretas de ferramenta não são obrigatórias.

## Instrução de Uso de Especialistas para o Hermes (Specialist usage instruction for Hermes)

Quando um projeto no Hermes precisa de especialistas da Agency, peça explicitamente ao Hermes para usar
o plugin/router `agency-agents-router` e carregar apenas os especialistas necessários para
a fase atual. Não peça ao Hermes para instalar ou pré-carregar todo o roster da Agency
como skills.

Instrução recomendada para o projeto:

```text
Use o plugin agency-agents-router. Busque no roster da Agency os especialistas
adequados, depois carregue ou delegue apenas os agentes específicos necessários
para cada parte do projeto. Em projetos multidisciplinares, use vários
especialistas selecionados ao longo do projeto, mas mantenha o roteamento lazy:
não pré-carregue o roster completo da Agency e não adicione agency-agents a skills.external_dirs.
```

Exemplo:

```text
Para este build do Data Swami, use o plugin agency-agents-router para escolher
os especialistas relevantes da Agency. Busque primeiro, depois delegue aos
agentes selecionados, como frontend, backend, UX, QA, engenharia de dados e
estratégia de produto conforme necessário. Carregue/delegue cada especialista
sob demanda em vez de carregar todos os agentes da Agency na inicialização.
```

## Instalação (Install)

```bash
./scripts/convert.sh --tool hermes
./scripts/install.sh --tool hermes
```

O instalador copia o plugin gerado para:

```text
${HERMES_HOME:-~/.hermes}/plugins/agency-agents-router
```

Ele então habilita o `agency-agents-router` em `plugins.enabled` na config
do Hermes. Ele **não** escreve em `skills.external_dirs`.

Reinicie o Hermes ou inicie uma nova sessão depois de instalar para que o plugin e seus
schemas de ferramentas sejam carregados. Se o Hermes exibir essas ferramentas sem os
argumentos documentados, regenere e reinstale o plugin a partir do checkout mais recente do
Agency Agents e então reinicie o Hermes.
