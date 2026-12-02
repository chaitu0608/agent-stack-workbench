# Obsidian Web Clipper — `chaitu0608/obsidian-clipper`

Official browser extension that saves web pages to your vault as Markdown.

**Layer:** Second Brain · **Upstream:** https://github.com/obsidianmd/obsidian-clipper (Obsidian) · **License:** MIT

## Get it

```bash
gh repo clone chaitu0608/obsidian-clipper
cd obsidian-clipper
```

## Use it

**Install**

```bash
Install "Obsidian Web Clipper" from the Chrome Web Store, Firefox Add-ons or the App Store
```

**Quick start**

```bash
# In the extension settings:
# Vault: your vault    Default folder: raw
# Note name: {{title}}
# Then click the clipper on any article → Add to Obsidian
```

**Step by step**

1. Install the extension for your browser.
2. Set the default folder to raw/.
3. Clip five articles.
4. Optional: set Obsidian’s attachment folder to raw/assets and download images.

**Its job in a swarm:** The intake. Point its template at raw/ and every article you clip becomes a source for the next ingest.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| test | PASS | `TZ=America/Los_Angeles npm test 2>&1 \| tail -8` |
| build | PASS | `npm run build:chrome 2>&1 \| tail -5` |

**Result:** `npm ci`, `npm test` and the Chrome build pass: 225 tests in 18 files. One template test assumes the US Pacific time zone; on a machine in another zone it fails on the timestamp's offset only (same moment), so the suite was run with `TZ=America/Los_Angeles`.

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/obsidian-clipper/SKILL.md` — Claude Code skill (installed as `agentstack-obsidian-clipper`)
- Official docs: https://help.obsidian.md/web-clipper

[← All repos](../README.md)
