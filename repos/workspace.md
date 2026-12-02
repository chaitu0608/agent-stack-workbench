# Google Workspace extension — `chaitu0608/workspace`

Gmail, Docs, Sheets, Slides, Chat and Calendar for your agents, from the terminal.

**Layer:** Hands · **Upstream:** https://github.com/gemini-cli-extensions/workspace (Google (Gemini CLI extensions)) · **License:** Apache-2.0

## Get it

```bash
gh repo clone chaitu0608/workspace
cd workspace
```

## Use it

**Install**

```bash
gemini extensions install https://github.com/gemini-cli-extensions/workspace
```

**Quick start**

```bash
gemini extensions install https://github.com/gemini-cli-extensions/workspace
gemini
> summarise my unread mail from today and draft replies (don't send)
```

**Step by step**

1. Install Gemini CLI and the extension.
2. Sign in when prompted (OAuth).
3. Ask for drafts, never auto-send.
4. Scope what the agent can touch.

**Its job in a swarm:** The office hands. A reporting agent writes the weekly summary to Docs and drafts the email — you approve and send.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| install | PASS | `npm ci --no-audit --no-fund` |
| build | PASS | `npm run build 2>&1 \| tail -5` |
| test | PASS | `npm test 2>&1 \| tail -20` |

**Result:** `npm ci`, `npm run build` and `npm test` pass: 619 tests in 29 suites, 0 failures.

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/workspace/SKILL.md` — Claude Code skill (installed as `agentstack-workspace`)
- Official docs: https://github.com/gemini-cli-extensions/workspace

[← All repos](../README.md)
