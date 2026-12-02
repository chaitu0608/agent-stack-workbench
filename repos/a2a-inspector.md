# A2A Inspector — `chaitu0608/a2a-inspector`

Inspect, debug and validate A2A agents in your browser.

**Layer:** Faces · **Upstream:** https://github.com/a2aproject/a2a-inspector (A2A Project (Linux Foundation)) · **License:** Apache-2.0

## Get it

```bash
gh repo clone chaitu0608/a2a-inspector
cd a2a-inspector
```

## Use it

**Install**

```bash
docker run --rm -p 127.0.0.1:8080:8080 ghcr.io/a2aproject/a2a-inspector
```

**Quick start**

```bash
docker run --rm -p 127.0.0.1:8080:8080 ghcr.io/a2aproject/a2a-inspector
# open http://127.0.0.1:8080 and paste your agent URL
```

**Step by step**

1. Run the container (or go install the binary).
2. Open the UI and enter an A2A agent URL.
3. Check the Agent Card validation.
4. Send test messages and read the debug console.

**Its job in a swarm:** The protocol face. When swarm agents talk over A2A, this is how you check each one speaks the protocol correctly.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| go-test | PASS | `go build ./... && go test ./... 2>&1 \| tail -20` |

**Result:** `go build ./...` and `go test ./...` pass: all 10 Go test packages (validate, trust, traffic, server and the rest) report ok.

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/a2a-inspector/SKILL.md` — Claude Code skill (installed as `agentstack-a2a-inspector`)
- Official docs: https://github.com/a2aproject/a2a-inspector

[← All repos](../README.md)
