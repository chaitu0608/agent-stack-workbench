# A2UI — `chaitu0608/A2UI`

Generative UI: agents answer with real widgets instead of walls of text.

**Layer:** Faces · **Upstream:** https://github.com/google/A2UI (Google) · **License:** Apache-2.0

## Get it

```bash
gh repo clone chaitu0608/A2UI
cd A2UI
```

## Use it

**Install**

```bash
git clone https://github.com/google/A2UI  # then see samples/
```

**Quick start**

```json
{
  "version": "1.0",
  "updateComponents": {
    "surfaceId": "main",
    "components": [
      { "id": "root", "component": "Column", "children": ["title", "deploy"] },
      { "id": "title", "component": "Text", "text": "Deploy to production?" },
      { "id": "deploy", "component": "Button", "child": "deploy_label",
        "action": { "event": { "name": "deploy" } } },
      { "id": "deploy_label", "component": "Text", "text": "Deploy" }
    ]
  }
}
```

**Step by step**

1. Pick a renderer for your client (Lit/web, Angular, Flutter…).
2. Give your agent the A2UI v1.0 schema and component catalogue (specification/v1_0).
3. Stream surface updates from the agent.
4. Handle user actions back in the agent.

**Its job in a swarm:** The output face. Agents return forms, cards, tables and charts that the user can act on.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| spec-tests | PASS | `cd specification/v1_0/test && mkdir -p /tmp/ajvbin && npm i -s --prefix /tmp/ajvdeps ajv-cli@5 ajv-formats@3 >/dev/null 2>&1; printf '#!/bin/sh\nshift 4\nexec /tmp/ajvdep` |

**Result:** The repository's own v1.0 specification test runner validated every schema test case: 200 passed, 0 failed. (It runs through `yarn ajv`; here `ajv-cli` 5 was used directly with the same arguments.)

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/a2ui/SKILL.md` — Claude Code skill (installed as `agentstack-a2ui`)
- Official docs: https://a2ui.org

[← All repos](../README.md)
