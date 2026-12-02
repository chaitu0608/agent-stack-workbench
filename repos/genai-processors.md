# GenAI Processors — `chaitu0608/genai-processors`

Python library for async, parallel, streaming Gemini pipelines.

**Layer:** Brains · **Upstream:** https://github.com/google-gemini/genai-processors (Google) · **License:** Apache-2.0

## Get it

```bash
gh repo clone chaitu0608/genai-processors
cd genai-processors
```

## Use it

**Install**

```bash
pip install genai-processors 'mcp<2'   # mcp 2.x breaks its MCP tools
```

**Quick start**

```python
import asyncio, os
from genai_processors import content_api, processor, streams
from genai_processors.core import genai_model

@processor.part_processor_function
async def add_context(part: content_api.ProcessorPart):
    yield "Answer in one sentence. "
    yield part

model = genai_model.GenaiModel(api_key=os.environ["GEMINI_API_KEY"],
                               model_name="gemini-flash-latest")
pipeline = add_context + model      # + chains, // runs in parallel

async def main():
    async for part in pipeline(streams.stream_content(["What is an agent swarm?"])):
        print(part.text, end="")

asyncio.run(main())
```

**Step by step**

1. pip install genai-processors (Python 3.10–3.13) and set GEMINI_API_KEY.
2. Wrap each step as a Processor (or PartProcessor for per-part work).
3. Compose with + and //.
4. Feed a stream in and consume parts as they arrive.

**Its job in a swarm:** The pipeline brain. Use it when a swarm step must run sub-tasks in parallel or stream partial results between agents with low latency.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| install | PASS | `uv pip install -q -e '.[dev]' greenlet 'setuptools<81'` |
| test | FAIL | `python -m pytest -q genai_processors --ignore=genai_processors/contrib -p no:cacheprovider 2>&1 \| tail -15` |

**Result:** The core test suite ran 538 tests: 529 passed. All 9 failures were in the MCP tool tests and come from one real compatibility bug: `pyproject.toml` allows `mcp>=1.26.0`, so a fresh install gets `mcp` 2.x, which renamed `CallToolResult.isError` to `is_error`. With `mcp` below 2.0 all 11 MCP tests pass. This copy now pins `mcp>=1.26.0,<2` (see the "Pin mcp below 2.0" commit).

**Not tested here:** The optional `contrib` package (LangChain integration) was not tested. The voice-activity test needs `setuptools` older than 81, which still ships `pkg_resources`.

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/genai-processors/SKILL.md` — Claude Code skill (installed as `agentstack-genai-processors`)
- Official docs: https://github.com/google-gemini/genai-processors

[← All repos](../README.md)
