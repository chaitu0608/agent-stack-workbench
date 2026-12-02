# LLM Wiki (Karpathy) — `chaitu0608/llm-wiki`

An idea file: an AI builds and maintains a personal wiki from everything you save.

**Layer:** Second Brain · **Upstream:** https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f (Andrej Karpathy) · **License:** No license (idea file)

## Get it

```bash
git clone https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f.git llm-wiki   # the original idea file
```

## Use it

**Install**

```bash
# give the idea file to your agent along with your vault rules
```

**Quick start**

```markdown
vault/
  raw/        # sources: clipped articles, PDFs, notes. Nobody edits these.
  wiki/       # written only by the AI
  index.md    # every page, one line each
  log.md      # "## [2026-12-02] ingest | Article title"
  AGENTS.md   # the schema: structure, conventions, ingest/query/lint steps
```

**Step by step**

1. Create raw/ and wiki/ in an Obsidian vault.
2. Write AGENTS.md (or CLAUDE.md) describing the structure and the ingest, query and lint steps.
3. Give your agent the idea file and AGENTS.md together.
4. Clip a few articles into raw/ and ask for one ingest.

**Its job in a swarm:** The method behind the Second Brain. Instead of re-reading your files on every question, the AI compiles knowledge once and keeps it current, so the wiki compounds.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| check | PASS | `test -s llm-wiki.md && grep -c '^## ' llm-wiki.md` |

**Result:** This repository is a single idea file (no code). The check confirms the file is present and complete, with all 8 of its sections.

## In the repo

> My copy of this one is private. Use the official repository above; the guide and skill below are also on the Agent Stack site.

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/llm-wiki/SKILL.md` — Claude Code skill (installed as `agentstack-llm-wiki`)
- Official docs: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

[← All repos](../README.md)
