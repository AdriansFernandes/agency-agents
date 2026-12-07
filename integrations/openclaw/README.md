# Integração com o OpenClaw

Os agentes do OpenClaw são instalados como workspaces contendo os arquivos `SOUL.md`,
`AGENTS.md` e `IDENTITY.md`. O instalador copia cada workspace para
`~/.openclaw/agency-agents/` e o registra quando a CLI `openclaw` está
disponível.

Antes de instalar, gere os workspaces do OpenClaw:

```bash
./scripts/convert.sh --tool openclaw
```

## Instalação (Install)

```bash
./scripts/install.sh --tool openclaw
```

## Ativar um Agente (Activate an Agent)

Depois da instalação, os agentes ficam disponíveis por `agentId` nas sessões do OpenClaw.

Se o gateway do OpenClaw já está rodando, reinicie-o após a instalação:

```bash
openclaw gateway restart
```

## Regerar (Regenerate)

```bash
./scripts/convert.sh --tool openclaw
```
