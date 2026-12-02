# MarkItDown — `chaitu0608/markitdown`

Turns PDF, Word, Excel, PowerPoint, HTML, images and audio into clean Markdown.

**Layer:** Eyes · **Upstream:** https://github.com/microsoft/markitdown (Microsoft) · **License:** MIT

## Get it

```bash
gh repo clone chaitu0608/markitdown
cd markitdown
```

## Use it

**Install**

```bash
pip install 'markitdown[all]'
```

**Quick start**

```bash
markitdown report.pdf -o report.md

# or from Python
python - <<'PY'
from markitdown import MarkItDown
print(MarkItDown().convert("deck.pptx").text_content[:500])
PY
```

**Step by step**

1. pip install 'markitdown[all]'.
2. Convert with the CLI or MarkItDown().convert().
3. Optionally run markitdown-mcp so agents can call it as a tool.
4. Feed the Markdown into LangExtract or your RAG index.

**Its job in a swarm:** The reading eye. Every file a user drops into the swarm goes through MarkItDown first, so agents get compact, structured text instead of binary blobs.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| test | FAIL | `cd packages/markitdown && python -m pytest tests -q -p no:cacheprovider 2>&1 \| tail -15` |

**Result:** The test suite ran 1,256 tests: 1,255 passed, 16 skipped. The 1 failure is speech transcription, which calls an online speech-recognition service.

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/markitdown/SKILL.md` — Claude Code skill (installed as `agentstack-markitdown`)
- Official docs: https://github.com/microsoft/markitdown

[← All repos](../README.md)
