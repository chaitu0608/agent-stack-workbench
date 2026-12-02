# Agent Stack workbench

An index of every Agent Stack repo on [@chaitu0608](https://github.com/chaitu0608): what each one does, how to use it, and how it tested.

- Public site: https://chaitanya-agent-stack.vercel.app
- Site source, doctor CLI and skills: https://github.com/chaitu0608/agent-stack

## Start in five minutes

```bash
# 1. see what already works on this machine
npx github:chaitu0608/agent-stack doctor

# 2. install the Claude Code skills (agentstack-*)
npx github:chaitu0608/agent-stack skills

# 3. clone any repo below
gh repo clone chaitu0608/<repo>
```

Each public copy contains `CHANGES-FROM-UPSTREAM.md` (the exact upstream commit and every file that differs), `AGENT-STACK.md` (how to use it in a swarm), `TESTING.md` (how it tested) and a Claude Code skill. Langfuse, AI Flow Kit, gitleaks, promptfoo and Magika are listed with their official repositories.

## All repos

### Brains

| Repo | What it does | Tested |
|---|---|---|
| [js-genai](repos/js-genai.md) | Call Gemini from JavaScript or TypeScript. | Build and 935 tests passed |
| [ai-flow-kit](repos/ai-flow-kit.md) | Build agents as traced, testable flows. | Go and Python SDKs passed (3,043 Python tests) |
| [genai-processors](repos/genai-processors.md) | Stream and parallelise Gemini pipelines in Python. | 529 tests passed; 1 real bug found and fixed |

### Memory

| Repo | What it does | Tested |
|---|---|---|
| [conductor](repos/conductor.md) | Keeps project context in the repo for every agent. | All checks passed |
| [mem0](repos/mem0.md) | Long-term memory of users and past runs. | 897 tests passed, 2 need an optional extra |
| [langextract](repos/langextract.md) | Pulls facts out of text, linked to the source. | 1,062 tests passed, 10 need external services |

### Eyes

| Repo | What it does | Tested |
|---|---|---|
| [markitdown](repos/markitdown.md) | Turns PDFs and Office files into Markdown. | 1,255 tests passed |
| [crawl4ai](repos/crawl4ai.md) | Turns any website into clean Markdown. | Install and a real crawl passed |
| [magika](repos/magika.md) | Tells what a file really is. | Partly tested: needs a newer Rust |

### Faces

| Repo | What it does | Tested |
|---|---|---|
| [A2UI](repos/A2UI.md) | Agents reply with real UI widgets. | All 200 spec tests passed |
| [adk-web](repos/adk-web.md) | Watch every agent step live. | Build and 807 tests passed |
| [a2a-inspector](repos/a2a-inspector.md) | Debug agents that talk to each other. | All tests passed |

### Hands

| Repo | What it does | Tested |
|---|---|---|
| [github-mcp-server](repos/github-mcp-server.md) | Lets agents work with code, issues and PRs. | All tests passed |
| [cloud-run-mcp](repos/cloud-run-mcp.md) | Lets agents deploy to Cloud Run. | All tests passed |
| [gcloud-mcp](repos/gcloud-mcp.md) | Lets agents run Google Cloud in plain words. | Build, tests and lint passed |
| [workspace](repos/workspace.md) | Gmail, Docs, Sheets and Calendar for agents. | Build and 619 tests passed |

### Guards

| Repo | What it does | Tested |
|---|---|---|
| [promptfoo](repos/promptfoo.md) | Tests and red-teams prompts before release. | 2,356 tests passed (assertions suite) |
| [langfuse](repos/langfuse.md) | Traces every step, token and dollar. | Runs from official images; source build needs the removed ee/ code |
| [gvisor](repos/gvisor.md) | Sandbox for code agents write. | Partly tested: Linux and Bazel needed |
| [gitleaks](repos/gitleaks.md) | Stops API keys reaching a commit. | All tests passed |

### Second Brain

| Repo | What it does | Tested |
|---|---|---|
| [llm-wiki](repos/llm-wiki.md) | The idea: let an AI write and maintain your wiki. | Checked |
| [obsidian-agent-client](repos/obsidian-agent-client.md) | Runs AI agents inside Obsidian. | Build and 267 tests passed |
| [obsidian-skills](repos/obsidian-skills.md) | Teaches agents real Obsidian links, Bases and Canvas. | All checks passed |
| [qmd](repos/qmd.md) | Local search over your notes, for agents. | Type check and 1,762 tests passed |
| [obsidian-clipper](repos/obsidian-clipper.md) | One click saves any article into raw/. | Build and all 225 tests passed |


## Rules for these copies

- Each repo is a copy of an open-source project. It keeps its original license and credits its authors; my additions are the guide, the skill, the test report and the secret-scan workflow.
- Fixes to the tools themselves belong upstream (the links on each page).
- Never commit keys: every repo runs a report-only gitleaks scan on push.
