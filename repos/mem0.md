# Mem0 — `chaitu0608/mem0`

A memory layer so agents remember users, decisions and past runs.

**Layer:** Memory · **Upstream:** https://github.com/mem0ai/mem0 (Mem0) · **License:** Apache-2.0

## Get it

```bash
gh repo clone chaitu0608/mem0
cd mem0
```

## Use it

**Install**

```bash
pip install mem0ai   # or: npm install mem0ai
```

**Quick start**

```python
from mem0 import Memory

m = Memory()
m.add([{"role": "user", "content": "I deploy everything on Vercel."}], user_id="chaitanya")

hits = m.search("Where do I deploy?", filters={"user_id": "chaitanya"})
print(hits)
```

**Step by step**

1. pip install mem0ai (Python 3.10–3.13) and set OPENAI_API_KEY (the default model; configurable to Gemini).
2. Call add() with messages and user_id / agent_id / run_id.
3. Call search(query, filters={"user_id": ...}) before generating and inject hits into the prompt. Passing user_id directly to search() is rejected in current versions.
4. Choose a vector store (Qdrant, pgvector, Chroma…) for production.

**Its job in a swarm:** Episodic and user memory. Agents call add() after a run and search() before the next one, so preferences and decisions carry across sessions and across agents.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| install | PASS | `uv pip install -q -e '.[test]' litellm langchain-core` |
| test | FAIL | `python -m pytest tests -q -p no:cacheprovider --ignore=tests/vector_stores --ignore=tests/llms --ignore=tests/embeddings 2>&1 \| tail -15` |

**Result:** The test suite ran 899 tests outside the provider-specific folders: 897 passed, 22 skipped. The 2 failures are reranker fallback tests that need the optional sentence-transformers / Hugging Face extras.

**Not tested here:** Vector store, LLM and embedding provider tests (they call external services or need their client libraries).

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/mem0/SKILL.md` — Claude Code skill (installed as `agentstack-mem0`)
- Official docs: https://docs.mem0.ai

[← All repos](../README.md)
