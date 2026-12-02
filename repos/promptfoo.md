# promptfoo — `chaitu0608/promptfoo`

Tests and red-teams your prompts and agents before your users do.

**Layer:** Guards · **Upstream:** https://github.com/promptfoo/promptfoo (Promptfoo) · **License:** MIT

## Get it

```bash
git clone https://github.com/promptfoo/promptfoo.git   # the official repository
```

## Use it

**Install**

```bash
npx promptfoo@latest init
```

**Quick start**

```yaml
# promptfooconfig.yaml
prompts: ["Summarise for a CTO: {{text}}"]
providers: ["google:gemini-flash-latest"]
tests:
  - vars: { text: "Our p95 latency doubled after the deploy." }
    assert:
      - type: icontains
        value: latency
      - type: llm-rubric
        value: "Is concise and actionable"
# run: npx promptfoo@latest eval && npx promptfoo@latest view
```

**Step by step**

1. npx promptfoo@latest init in your project.
2. Add prompts, providers and tests with assertions.
3. Run eval and view; add to CI.
4. Run `promptfoo redteam setup` for security scans.

**Its job in a swarm:** The test gate. No agent prompt or tool change ships until its promptfoo suite passes.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| install | PASS | `npm_config_engine_strict=false npm ci --no-audit --no-fund --ignore-scripts 2>&1 \| tail -3` |
| test-subset | PASS | `npx vitest run test/assertions 2>&1 \| tail -20` |

**Result:** `npm ci` and the assertions test suite pass: 70 test files, 2,356 tests, 0 failures. Assertions are what promptfoo evals are built on (contains, JSON, LLM rubric and the rest).

**Not tested here:** Only the assertions suite was run. The full suite is very large and includes provider integration tests that need API keys. Note: promptfoo asks for Node 24.15 or newer; this machine has 24.14, so the engine check was relaxed for the install.

## In the repo

> My copy of this one is private. Use the official repository above; the guide and skill below are also on the Agent Stack site.

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/promptfoo/SKILL.md` — Claude Code skill (installed as `agentstack-promptfoo`)
- Official docs: https://www.promptfoo.dev/docs/intro/

[← All repos](../README.md)
