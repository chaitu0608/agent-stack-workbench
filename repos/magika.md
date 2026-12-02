# Magika — `chaitu0608/magika`

AI file-type detection that knows what a file really is, even when the name lies.

**Layer:** Eyes · **Upstream:** https://github.com/google/magika (Google) · **License:** Apache-2.0

## Get it

```bash
git clone https://github.com/google/magika.git   # the official repository
```

## Use it

**Install**

```bash
brew install magika   # or: pip install magika
```

**Quick start**

```bash
magika -r ./uploads

# Python
python - <<'PY'
from magika import Magika
print(Magika().identify_path("invoice.pdf").output.label)
PY
```

**Step by step**

1. Install the CLI or the Python/JS package.
2. Identify each upload before processing.
3. Route by label (pdf → MarkItDown, code → reviewer agent).
4. Block unexpected types (e.g. executables named .pdf).

**Its job in a swarm:** The triage eye. Before any agent opens an upload, Magika decides what it is and routes it — or rejects a disguised executable.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| install | PASS | `uv pip install -q magika pytest && python -c 'import magika; print(magika.__version__)' && grep -m1 ^version python/pyproject.toml` |
| test | FAIL | `cd python && python -m pytest tests -q -p no:cacheprovider 2>&1 \| tail -15` |

**Result:** This copy is Magika 2.0.0rc0, whose Python package is built from Rust with maturin, and that build needs a newer Rust than the 1.89 on this machine. The repo's Python tests were therefore run against the released 1.0.3 package: 32 passed, 10 failed, and the failures are features added after 1.0.3 (custom rules, explicit model folders, new result fields). The released package's CLI and Python API work as the guide describes.

**Not tested here:** The 2.0.0rc0 source build. To test it: update Rust (`rustup update` or `brew upgrade rust`), then `cd python && uv pip install -e . && pytest tests`.

## In the repo

> My copy of this one is private. Use the official repository above; the guide and skill below are also on the Agent Stack site.

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/magika/SKILL.md` — Claude Code skill (installed as `agentstack-magika`)
- Official docs: https://securityresearch.google/magika/

[← All repos](../README.md)
