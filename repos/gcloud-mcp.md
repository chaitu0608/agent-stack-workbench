# gcloud MCP — `chaitu0608/gcloud-mcp`

Agents drive Google Cloud through the gcloud CLI in plain language.

**Layer:** Hands · **Upstream:** https://github.com/googleapis/gcloud-mcp (Google Cloud) · **License:** Apache-2.0

## Get it

```bash
gh repo clone chaitu0608/gcloud-mcp
cd gcloud-mcp
```

## Use it

**Install**

```bash
npx -y @google-cloud/gcloud-mcp init --agent=gemini-cli
```

**Quick start**

```json
{
  "mcpServers": {
    "gcloud": { "command": "npx", "args": ["-y", "@google-cloud/gcloud-mcp"] }
  }
}
```

**Step by step**

1. Install and authenticate gcloud.
2. Run the init command for your agent or add the server config.
3. Review and extend the command deny list.
4. Start with read-only questions (list, describe, logs).

**Its job in a swarm:** The ops hands. Inspect projects, IAM, logs and resources by asking, with guardrails on destructive commands.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| install | PASS | `npm ci --no-audit --no-fund` |
| build | PASS | `npm run build 2>&1 \| tail -5` |
| test | PASS | `npm test 2>&1 \| tail -20` |

**Result:** `npm ci`, `npm run build` and `npm test` pass, and the post-test lint (Prettier and ESLint with zero warnings allowed) is clean.

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/gcloud-mcp/SKILL.md` — Claude Code skill (installed as `agentstack-gcloud-mcp`)
- Official docs: https://github.com/googleapis/gcloud-mcp

[← All repos](../README.md)
