# Conductor — `chaitu0608/conductor`

Spec-driven development: project context lives in the repo, so every agent starts out knowing it.

**Layer:** Memory · **Upstream:** https://github.com/gemini-cli-extensions/conductor (Google) · **License:** Apache-2.0

## Get it

```bash
gh repo clone chaitu0608/conductor
cd conductor
```

## Use it

**Install**

```bash
agy plugins install https://github.com/gemini-cli-extensions/conductor
```

**Quick start**

```bash
# Antigravity
agy plugins install https://github.com/gemini-cli-extensions/conductor

# or Claude Code
/plugin marketplace add gemini-cli-extensions/conductor
/plugin install conductor

# then, inside your project
/conductor:conductor-setup                  # write product, stack, workflow
/conductor:conductor-new-track "Add dark mode toggle"
/conductor:conductor-implement              # work the plan task by task
/conductor:conductor-status
```

**Step by step**

1. Install the plugin in Antigravity (agy) or Claude Code (/plugin).
2. Run setup once per repo and commit the conductor/ folder.
3. Open a track per feature; review the spec and plan.
4. Implement; progress is tracked in the plan file for the next agent.

**Its job in a swarm:** Long-term project memory. Every agent in the swarm reads conductor/ first, so nobody re-asks what the stack is or what was decided.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| validate | PASS | `python3 skillcheck.py 'skills/*/SKILL.md' plugin.json .claude-plugin/marketplace.json` |

**Result:** Conductor is a set of agent skills, not compiled code, so the test is structural: both plugin manifests parse, and all 6 skills have valid frontmatter, a name matching their folder (as the Agent Skills spec requires) and real instructions.

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/conductor/SKILL.md` — Claude Code skill (installed as `agentstack-conductor`)
- Official docs: https://github.com/gemini-cli-extensions/conductor

[← All repos](../README.md)
