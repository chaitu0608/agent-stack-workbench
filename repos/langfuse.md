# Langfuse — `chaitu0608/langfuse`

Open-source tracing for every step, token and dollar of every run.

**Layer:** Guards · **Upstream:** https://github.com/langfuse/langfuse (Langfuse (ClickHouse)) · **License:** MIT core + commercial ee/

## Get it

```bash
git clone https://github.com/langfuse/langfuse.git   # the official repository
```

## Use it

**Install**

```bash
git clone https://github.com/langfuse/langfuse && cd langfuse && docker compose up
```

**Quick start**

```python
from langfuse import observe

@observe()
def plan(task: str) -> str:
    return call_model(task)   # nested calls become child spans

plan("Write release notes")   # set LANGFUSE_PUBLIC_KEY / SECRET_KEY / HOST
```

**Step by step**

1. Run Langfuse (docker compose up) or create a cloud project.
2. Set LANGFUSE_PUBLIC_KEY, LANGFUSE_SECRET_KEY, LANGFUSE_HOST.
3. Decorate functions with @observe or use the OTel integration.
4. Build dashboards and evals from traces.

**Its job in a swarm:** The flight recorder. Every agent call in the swarm is a span, so you can see where time and money went and replay failures.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| install | PASS | `pnpm/node_modules/.bin/pnpm install --frozen-lockfile 2>&1 \| tail -8` |
| typecheck | FAIL | `cd web && pnpm/node_modules/.bin/pnpm run typecheck 2>&1 \| tail -30` |

**Result:** Dependencies install with the pinned pnpm 12.23. The web type check fails, for a known reason: this copy leaves out Langfuse's commercially licensed `ee/` folders (they may not be redistributed), and 150 source files import from them, so the app cannot build from this source. This does not affect the way the guide runs Langfuse: `docker compose up` pulls the official prebuilt images (`langfuse`, `langfuse-worker`, Postgres, ClickHouse, Redis, MinIO).

**Not tested here:** Database-backed tests and running the stack: Docker was not running on this machine. To build from source, clone the official repository, which includes `ee/`.

## In the repo

> My copy of this one is private. Use the official repository above; the guide and skill below are also on the Agent Stack site.

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/langfuse/SKILL.md` — Claude Code skill (installed as `agentstack-langfuse`)
- Official docs: https://langfuse.com/docs

[← All repos](../README.md)
