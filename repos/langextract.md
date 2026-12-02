# LangExtract — `chaitu0608/langextract`

Turns messy text into structured data and links every field to its exact source span.

**Layer:** Memory · **Upstream:** https://github.com/google/langextract (Google) · **License:** Apache-2.0

## Get it

```bash
gh repo clone chaitu0608/langextract
cd langextract
```

## Use it

**Install**

```bash
pip install langextract
```

**Quick start**

```python
import langextract as lx

result = lx.extract(
    text_or_documents=open("meeting.txt").read(),
    prompt_description="Extract decisions and owners.",
    examples=[lx.data.ExampleData(
        text="Ravi will ship the API by Friday.",
        extractions=[lx.data.Extraction("decision", "ship the API by Friday",
                                        attributes={"owner": "Ravi"})])],
    model_id="gemini-flash-latest",
)
lx.io.save_annotated_documents([result], output_name="out.jsonl")
```

**Step by step**

1. pip install langextract and set LANGEXTRACT_API_KEY (Gemini key).
2. Write a prompt description and 1–3 high-quality examples.
3. Run lx.extract over text, files or URLs.
4. Review with lx.visualize and store results (e.g. in Mem0).

**Its job in a swarm:** Structured memory. Converts reports, transcripts and pages into verifiable facts that other agents can trust and cite.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| install | PASS | `uv pip install -q -e '.[all,test]'` |
| test | FAIL | `python -m pytest tests -q -p no:cacheprovider --ignore=tests/pr_security_check_test.py 2>&1 \| tail -15` |

**Result:** The test suite ran 1,072 tests: 1,062 passed, 19 skipped. The 10 failures all need things outside this repository: 3 call a local Ollama server (not running here) and 7 build and install generated provider packages with pip, which needs network package builds. `tests/pr_security_check_test.py` was left out because it reads a GitHub workflow file that is not part of this copy.

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/langextract/SKILL.md` — Claude Code skill (installed as `agentstack-langextract`)
- Official docs: https://github.com/google/langextract

[← All repos](../README.md)
