# GitHub MCP Server — `chaitu0608/github-mcp-server`

GitHub's official MCP server: code, issues, PRs and Actions for your agents.

**Layer:** Hands · **Upstream:** https://github.com/github/github-mcp-server (GitHub) · **License:** MIT

## Get it

```bash
gh repo clone chaitu0608/github-mcp-server
cd github-mcp-server
```

## Use it

**Install**

```bash
docker pull ghcr.io/github/github-mcp-server
```

**Quick start**

```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "-e", "GITHUB_PERSONAL_ACCESS_TOKEN",
               "-e", "GITHUB_TOOLSETS=repos,issues,pull_requests,actions",
               "ghcr.io/github/github-mcp-server"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "<fine-grained token>" }
    }
  }
}
```

**Step by step**

1. Create a fine-grained token with only the repos and scopes the agent needs.
2. Add the server to your MCP client config (or use the remote URL).
3. Limit toolsets with GITHUB_TOOLSETS.
4. Use read-only mode for review agents.

**Its job in a swarm:** The code hands. Agents open issues, push branches, review PRs and read CI logs through one scoped token.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| go-test | PASS | `go test ./... 2>&1 \| tail -25` |

**Result:** `go test ./...` passes: all 22 Go test packages report ok, including tool validation, tool discovery and the skills catalog.

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/github-mcp-server/SKILL.md` — Claude Code skill (installed as `agentstack-github-mcp-server`)
- Official docs: https://github.com/github/github-mcp-server

[← All repos](../README.md)
