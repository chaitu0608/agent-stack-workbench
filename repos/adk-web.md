# ADK Web — `chaitu0608/adk-web`

The Agent Development Kit developer UI: watch every agent, tool call and event live.

**Layer:** Faces · **Upstream:** https://github.com/google/adk-web (Google) · **License:** Apache-2.0

## Get it

```bash
gh repo clone chaitu0608/adk-web
cd adk-web
```

## Use it

**Install**

```bash
pip install google-adk
```

**Quick start**

```bash
pip install google-adk
adk create my_agent       # scaffold an agent
adk web                   # opens the developer UI
```

**Step by step**

1. pip install google-adk.
2. Create agents (adk create) in a folder.
3. Run adk web in the parent folder.
4. Use Events and Trace tabs to debug; save eval sets.

**Its job in a swarm:** The control-room face for ADK-based swarms: see which agent did what, in order, with inputs and outputs.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| install | PASS | `npm ci --no-audit --no-fund` |
| build | PASS | `npm run build 2>&1 \| tail -8` |
| test | PASS | `npx ng test --watch=false --browsers=ChromeHeadless 2>&1 \| tail -12` |

**Result:** `npm ci`, the production Angular build and the full Karma test suite in headless Chrome all pass: 807 of 844 tests executed, 37 skipped by the project itself, 0 failures.

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/adk-web/SKILL.md` — Claude Code skill (installed as `agentstack-adk-web`)
- Official docs: https://google.github.io/adk-docs/

[← All repos](../README.md)
