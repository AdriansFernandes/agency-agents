# Integração com o MCP Memory

> Dê a qualquer agente memória persistente entre sessões usando o Model Context Protocol (MCP).

## O Que Ela Faz (What It Does)

Por padrão, os agentes da The Agency começam cada sessão do zero. O contexto é passado manualmente via copiar e colar entre agentes e sessões. Um servidor de memória MCP muda isso:

- **Memória entre sessões**: Um agente lembra decisões, entregáveis e contexto de sessões anteriores
- **Continuidade nos handoffs**: Quando um agente passa o trabalho para outro, o agente que recebe consegue recuperar exatamente o que foi feito — sem copiar e colar
- **Rollback em caso de falha**: Quando uma checagem de QA falha ou uma decisão de arquitetura se mostra errada, volte para um estado comprovadamente bom em vez de começar de novo

## Configuração (Setup)

Você precisa de um servidor MCP que ofereça as ferramentas de memória: `remember`, `recall`, `rollback` e `search`. Adicione-o à config do seu cliente MCP (Claude Code, Cursor etc.):

```json
{
  "mcpServers": {
    "memory": {
      "command": "your-mcp-memory-server",
      "args": []
    }
  }
}
```

Qualquer servidor MCP que exponha as ferramentas `remember`, `recall`, `rollback` e `search` funciona. Veja o [ecossistema MCP](https://modelcontextprotocol.io) para implementações disponíveis.

## Como Adicionar Memória a Qualquer Agente (How to Add Memory to Any Agent)

Para turbinar um agente existente com memória persistente, adicione uma seção **Memory Integration** ao prompt do agente. Essa seção instrui o agente a usar as ferramentas de memória MCP nos momentos-chave.

### O Padrão (The Pattern)

```markdown
## Integração de Memória

Quando você inicia uma sessão:
- Recupere o contexto relevante de sessões anteriores usando seu papel e o projeto atual como termos de busca
- Revise as memórias marcadas com o nome do seu agente para continuar de onde você parou

Quando você toma decisões-chave ou conclui entregáveis:
- Registre a decisão ou o entregável com tags descritivas (o nome do seu agente, o projeto, o assunto)
- Inclua contexto suficiente para que uma sessão futura — ou um agente diferente — entenda o que foi feito e por quê

Quando você passa o trabalho para outro agente:
- Registre seus entregáveis com tags para o agente que vai receber
- Inclua os metadados do handoff: o que você concluiu, o que está pendente e o que o próximo agente precisa saber

Quando algo falha e você precisa se recuperar:
- Busque o último estado comprovadamente bom
- Use rollback para restaurar aquele ponto em vez de reconstruir do zero
```

### O Que o Agente Faz Com Isso (What the Agent Does With This)

O LLM vai usar as ferramentas de memória MCP automaticamente quando receber estas instruções:

- `remember` — armazena uma decisão, um entregável ou um snapshot de contexto com tags
- `recall` — busca memórias relevantes por palavra-chave, tag ou similaridade semântica
- `rollback` — reverte para um estado anterior quando algo dá errado
- `search` — encontra memórias específicas entre sessões e agentes

Nenhuma mudança de código nos arquivos dos agentes. Nenhuma chamada de API para escrever. As ferramentas MCP cuidam de tudo.

## Exemplo: Turbinando o Backend Architect (Example: Enhancing the Backend Architect)

Veja [backend-architect-with-memory.md](backend-architect-with-memory.md) para um exemplo completo — o agente Backend Architect padrão com uma seção de Integração de Memória adicionada.

## Exemplo: Workflow Potencializado por Memória (Example: Memory-Powered Workflow)

Veja [../../examples/workflow-with-memory.md](../../examples/workflow-with-memory.md) para o workflow Startup MVP turbinado com memória persistente, mostrando como os agentes passam contexto pela memória em vez de copiar e colar.

## Dicas (Tips)

- **Marque com tags de forma consistente**: Use o nome do agente e o nome do projeto como tags em toda memória. Isso torna o recall confiável.
- **Deixe o LLM decidir o que é importante**: As instruções de memória são orientação, não regras rígidas. O LLM vai perceber quando lembrar e o que recuperar.
- **O rollback é o recurso matador**: Quando um Reality Checker reprova um entregável, o agente original pode voltar ao seu último checkpoint em vez de tentar desfazer mudanças manualmente.
