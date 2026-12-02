# Cloud Run MCP — `chaitu0608/cloud-run-mcp`

Lets agents deploy what they build straight to Cloud Run.

**Layer:** Hands · **Upstream:** https://github.com/GoogleCloudPlatform/cloud-run-mcp (Google Cloud) · **License:** Apache-2.0

## Get it

```bash
gh repo clone chaitu0608/cloud-run-mcp
cd cloud-run-mcp
```

## Use it

**Install**

```bash
gemini extensions install https://github.com/GoogleCloudPlatform/cloud-run-mcp
```

**Quick start**

```json
{
  "mcpServers": {
    "cloud-run": { "command": "npx", "args": ["-y", "@google-cloud/cloud-run-mcp"] }
  }
}
```

**Step by step**

1. Install gcloud and run gcloud auth application-default login.
2. Add the MCP server (Gemini CLI extension or npx).
3. Ask the agent to deploy a folder; confirm project and region.
4. Use get_service_log to verify.

**Its job in a swarm:** The ship hands. A builder agent finishes code, then deploys and checks logs without leaving the loop.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| install | PASS | `npm ci --no-audit --no-fund` |
| test | PASS | `npm test 2>&1 \| tail -20` |

**Result:** `npm ci` and `npm test` pass; the suite finishes with its coverage report (tools, middleware, utilities).

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/cloud-run-mcp/SKILL.md` — Claude Code skill (installed as `agentstack-cloud-run-mcp`)
- Official docs: https://github.com/GoogleCloudPlatform/cloud-run-mcp

[← All repos](../README.md)
