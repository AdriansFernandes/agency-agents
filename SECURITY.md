# Política de Segurança

## Como relatar uma vulnerabilidade (Reporting a Vulnerability)

Se você descobrir uma vulnerabilidade de segurança neste projeto, relate de forma responsável. **Não** abra uma issue pública no GitHub para vulnerabilidades de segurança. Abra um aviso de segurança privado pela aba Security do GitHub.

## Prazo de resposta (Response Timeline)

- Confirmação de recebimento: em até 48 horas
- Avaliação inicial: em até 7 dias
- Correção ou mitigação: depende da gravidade

## Escopo (Scope)

Este repositório contém definições de agentes em Markdown e scripts shell de instalação e conversão.

### Arquivos de agente (.md)
- Definições de prompt não executáveis
- Nenhuma chave de API, segredo ou credencial deve ser armazenada em arquivos de agente

### Scripts shell (scripts/)
- install.sh, convert.sh e lint-agents.sh são executáveis
- Contribuidores devem revisar os scripts em busca de comportamento não intencional antes de executá-los

## Boas práticas para contribuidores (Best Practices for Contributors)

- Nunca faça commit de chaves de API, tokens ou credenciais
- Nunca adicione código executável dentro de arquivos Markdown de agente
- Scripts shell precisam ser revisados antes do merge
- Relate definições de agente suspeitas que tentem injeção de prompt
