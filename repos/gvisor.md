# gVisor — `chaitu0608/gvisor`

An application kernel: agent-written code runs isolated from your machine.

**Layer:** Guards · **Upstream:** https://github.com/google/gvisor (Google) · **License:** Apache-2.0

## Get it

```bash
gh repo clone chaitu0608/gvisor
cd gvisor
```

## Use it

**Install**

```bash
# Linux: install runsc from https://gvisor.dev/docs/user_guide/install/
```

**Quick start**

```bash
sudo runsc install            # registers the runtime with Docker
sudo systemctl restart docker
docker run --rm --runtime=runsc python:3.12 \
  python -c "print('hello from the sandbox')"
```

**Step by step**

1. Install runsc on a Linux host.
2. Register it as a Docker runtime.
3. Run agent code with --runtime=runsc, no host mounts, no network if possible.
4. On macOS, use a Linux VM.

**Its job in a swarm:** The sandbox. Any code an agent writes or downloads runs under runsc before it touches anything real.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| go-unit-subset | FAIL | `go test ./pkg/bitmap/... ./pkg/buffer/... ./pkg/atomicbitops/... ./pkg/sync/... ./pkg/log/... 2>&1 \| tail -20` |
| bazel-build | FAIL | `echo Requires Linux and Bazel: master builds only with Bazel, see the upstream go branch for plain go build; exit 3` |

**Result:** gVisor is a Linux sandbox built with Bazel. On macOS, the portable Go packages were tested: `bitmap`, `atomicbitops`, `sync` and `log` pass. `buffer`, `sync/atomicptrmap` and `sync/seqatomic` depend on code that Bazel generates at build time, so they cannot build with plain `go test` on master.

**Not tested here:** The sandbox itself (`runsc`) was not built or run: it needs a Linux host and Bazel, or the upstream `go` branch for plain Go builds. To test fully: on Linux, `make runsc` (Bazel), then `sudo runsc install` and `docker run --runtime=runsc hello-world`.

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/gvisor/SKILL.md` — Claude Code skill (installed as `agentstack-gvisor`)
- Official docs: https://gvisor.dev/docs/

[← All repos](../README.md)
