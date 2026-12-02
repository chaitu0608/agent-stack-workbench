# Agent Client — `chaitu0608/obsidian-agent-client`

Chat with Claude Code, Codex, Gemini CLI, Grok Build and other agents right inside Obsidian.

**Layer:** Second Brain · **Upstream:** https://github.com/RAIT-09/obsidian-agent-client (RAIT-09) · **License:** Apache-2.0

## Get it

```bash
gh repo clone chaitu0608/obsidian-agent-client
cd obsidian-agent-client
```

## Use it

**Install**

```bash
Obsidian → Settings → Community plugins → Browse → "Agent Client" → Install → Enable
```

**Quick start**

```bash
# 1. install and log in to an agent first, for example Claude Code
npm install -g @anthropic-ai/claude-code && claude

# 2. in Obsidian: Settings → Community plugins → Browse → Agent Client
# 3. open the Agent Client panel, pick the agent, then:
@index.md ingest raw/new-article.md following AGENTS.md
```

**Step by step**

1. Install and authenticate an agent (Claude Code, Codex, Gemini CLI…).
2. Install Agent Client from Community plugins and enable it.
3. Pick the agent preset or use Auto-detect.
4. Mention notes with @ and give the ingest, query or lint instruction.

**Its job in a swarm:** The cockpit. The agent that ingests, lints and answers runs in a side panel next to the vault you are reading.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| install | PASS | `npm ci --no-audit --no-fund` |
| build | PASS | `npm run build 2>&1 \| tail -5` |
| test | PASS | `npm test 2>&1 \| tail -15` |

**Result:** `npm ci`, the plugin build and `npm test` pass: 267 tests in 14 files, 0 failures.

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/obsidian-agent-client/SKILL.md` — Claude Code skill (installed as `agentstack-obsidian-agent-client`)
- Official docs: https://rait-09.github.io/obsidian-agent-client/

[← All repos](../README.md)
