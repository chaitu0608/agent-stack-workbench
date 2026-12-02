# qmd — `chaitu0608/qmd`

On-device search for Markdown: keyword, semantic and hybrid with re-ranking, as a CLI and MCP server.

**Layer:** Second Brain · **Upstream:** https://github.com/tobi/qmd (Tobi Lütke) · **License:** MIT

## Get it

```bash
gh repo clone chaitu0608/qmd
cd qmd
```

## Use it

**Install**

```bash
npm install -g @tobilu/qmd
```

**Quick start**

```bash
qmd collection add ~/vault/wiki --name wiki
qmd search "sandbox generated code" -c wiki   # keyword, works at once
qmd embed                                      # build vectors for semantic search
qmd query "how do the bots hand off work?"     # hybrid + re-ranking

# as an MCP server for your agent: command "qmd", args ["mcp"]
```

**Step by step**

1. npm install -g @tobilu/qmd (or bun).
2. Add the wiki folder as a collection.
3. Run qmd embed once for semantic search.
4. Register qmd mcp with your agent so query uses it.

**Its job in a swarm:** The finder. When the wiki outgrows index.md, the query agent uses qmd to pull the right dozen pages instead of guessing.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| typecheck | PASS | `npm run test:types 2>&1 \| tail -10` |
| test | FAIL | `CI=true node ./node_modules/vitest/vitest.mjs run --testTimeout 60000 test/ 2>&1 \| tail -15` |

**Result:** `npm install`, the build, the TypeScript check and the CI test suite pass: 1,762 passed, 81 skipped. The 1 failure reads the current git commit, and the test copy had no `.git` folder; it passes in a real clone.

**Not tested here:** Model-based tests (embeddings and re-ranking download local models); the CI mode the project uses skips them. qmd ships a Bun lockfile, so `npm install` was used instead of `npm ci`.

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/qmd/SKILL.md` — Claude Code skill (installed as `agentstack-qmd`)
- Official docs: https://github.com/tobi/qmd

[← All repos](../README.md)
