# Crawl4AI — `chaitu0608/crawl4ai`

Open-source crawler that turns any website into LLM-ready Markdown.

**Layer:** Eyes · **Upstream:** https://github.com/unclecode/crawl4ai (Crawl4AI community) · **License:** Apache-2.0

## Get it

```bash
gh repo clone chaitu0608/crawl4ai
cd crawl4ai
```

## Use it

**Install**

```bash
pip install -U crawl4ai && crawl4ai-setup
```

**Quick start**

```python
import asyncio
from crawl4ai import AsyncWebCrawler

async def main():
    async with AsyncWebCrawler() as crawler:
        r = await crawler.arun(url="https://example.com")
        print(r.markdown[:500])

asyncio.run(main())
```

**Step by step**

1. pip install crawl4ai, then run crawl4ai-setup (installs the browser).
2. Use AsyncWebCrawler.arun for one page, arun_many or deep crawl for sites.
3. Add an extraction strategy for JSON output.
4. Respect robots.txt and site terms.

**Its job in a swarm:** The web eye. A research agent hands it URLs and gets back clean Markdown or JSON to reason over.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| install | PASS | `uv pip install -q -e .` |
| browser-setup | PASS | `crawl4ai-setup 2>&1 \| tail -5` |
| real-crawl | PASS | `python -c "import asyncio
from crawl4ai import AsyncWebCrawler
async def m():
    async with AsyncWebCrawler() as c:
        r=await c.arun(url='https://example.com'); pr` |

**Result:** The package installed, `crawl4ai-setup` installed its browser, and a real crawl of example.com succeeded in about one second, returning clean Markdown of the page.

**Not tested here:** The repository's own pytest suite was not run: most of it drives a live browser against external sites. The real crawl above covers the core path the Agent Stack guide uses.

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/crawl4ai/SKILL.md` — Claude Code skill (installed as `agentstack-crawl4ai`)
- Official docs: https://docs.crawl4ai.com

[← All repos](../README.md)
