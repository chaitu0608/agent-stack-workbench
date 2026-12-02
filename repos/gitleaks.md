# Gitleaks — `chaitu0608/gitleaks`

Catches API keys and secrets before they land in a commit.

**Layer:** Guards · **Upstream:** https://github.com/gitleaks/gitleaks (Gitleaks) · **License:** MIT

## Get it

```bash
git clone https://github.com/gitleaks/gitleaks.git   # the official repository
```

## Use it

**Install**

```bash
brew install gitleaks
```

**Quick start**

```bash
gitleaks git -v                 # scan this repo's history
gitleaks dir -v ./ --redact     # scan files
gitleaks git --report-path gitleaks-report.json
# pre-commit: add the gitleaks hook to .pre-commit-config.yaml
```

**Step by step**

1. brew install gitleaks (or Docker/binary).
2. Scan history once; rotate anything found.
3. Add a pre-commit hook.
4. Add a CI scan on every push.

**Its job in a swarm:** The leak guard. Agents commit a lot; Gitleaks blocks any commit that contains a key.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| go-test | PASS | `go test ./... 2>&1 \| tail -25` |

**Result:** The full Go test suite (`go test ./...`) passes: config, detect, codec, report, sources and the rule generator utilities. The rule generator was also run separately: with the sample keys replaced by generated values every rule still validates, and the generated `config/gitleaks.toml` matches the shipped one line for line.

## In the repo

> My copy of this one is private. Use the official repository above; the guide and skill below are also on the Agent Stack site.

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/gitleaks/SKILL.md` — Claude Code skill (installed as `agentstack-gitleaks`)
- Official docs: https://github.com/gitleaks/gitleaks

[← All repos](../README.md)
