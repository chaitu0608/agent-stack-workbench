# Obsidian Skills — `chaitu0608/obsidian-skills`

Official agent skills that teach AI real Obsidian Markdown, Bases, Canvas and the Obsidian CLI.

**Layer:** Second Brain · **Upstream:** https://github.com/obsidianmd/obsidian-skills (Obsidian) · **License:** MIT

## Get it

```bash
gh repo clone chaitu0608/obsidian-skills
cd obsidian-skills
```

## Use it

**Install**

```bash
claude plugin marketplace add obsidianmd/obsidian-skills && claude plugin install obsidian@obsidian-skills
```

**Quick start**

```bash
# Claude Code
claude plugin marketplace add obsidianmd/obsidian-skills
claude plugin install obsidian@obsidian-skills

# Antigravity
agy plugin install https://github.com/obsidianmd/obsidian-skills

# Grok Bot: open "Obsidian for Grok Bot" and choose Add to Grok Bot
```

**Step by step**

1. Install the plugin for your agent.
2. Ask the agent to write notes "as Obsidian Markdown with properties".
3. Use Bases for tables over page properties.
4. Update later with claude plugin update obsidian@obsidian-skills.

**Its job in a swarm:** The style guide. Pages the agent writes come out as proper Obsidian notes, so links, the graph and Bases all work.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| validate | PASS | `python3 skillcheck.py 'plugins/obsidian/skills/*/SKILL.md' $(find . -name '*.json' -path '*plugin*' \| tr '\n' ' ')` |

**Result:** This repo is agent skills and plugin manifests. All 4 manifests (Claude, Cursor, Agents) parse, and all 7 skills have valid frontmatter, matching names and real instructions.

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/obsidian-skills/SKILL.md` — Claude Code skill (installed as `agentstack-obsidian-skills`)
- Official docs: https://github.com/obsidianmd/obsidian-skills

[← All repos](../README.md)
