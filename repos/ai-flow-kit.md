# Genkit (AI Flow Kit) — `chaitu0608/ai-flow-kit`

Open-source framework for AI apps and agents in TypeScript, Go and Python.

**Layer:** Brains · **Upstream:** https://github.com/genkit-ai/genkit (Google / Firebase) · **License:** Apache-2.0

## Get it

```bash
git clone https://github.com/genkit-ai/genkit.git   # the official repository
```

## Use it

**Install**

```bash
npm install genkit @genkit-ai/google-genai && npm install -g genkit-cli
```

**Quick start**

```ts
import { genkit, z } from 'genkit';
import { googleAI } from '@genkit-ai/google-genai';

const ai = genkit({ plugins: [googleAI()], model: googleAI.model('gemini-flash-latest') });

export const researcher = ai.defineFlow(
  { name: 'researcher', inputSchema: z.string(), outputSchema: z.string() },
  async (topic) => (await ai.generate(`Research: ${topic}`)).text
);
```

**Step by step**

1. Install genkit and a model plugin.
2. Define each agent as a flow; give it tools with defineTool.
3. Run `genkit start -- npx tsx src/index.ts` to open the Developer UI.
4. Serve flows over HTTP with @genkit-ai/express or Next.js.

**Its job in a swarm:** The orchestrator brain. Each swarm agent becomes a flow with tools; the Developer UI shows every step.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| go-test | PASS | `cd go && go test ./core/... ./ai/... ./genkit/... 2>&1 \| tail -40` |
| py-test | PASS | `cd py && uv sync -q --all-packages && uv run pytest packages/genkit -q -x -p no:cacheprovider 2>&1 \| tail -15` |

**Result:** The Go SDK test suites for core, ai and genkit pass (11 packages ok). The Python SDK test suite for the core genkit package passes: 3,043 passed, 15 skipped, 0 failed.

**Not tested here:** The JavaScript/TypeScript SDK was not built here. It is a large pnpm monorepo; its quick start was instead verified end to end (flow defined and run through to the Gemini API).

## In the repo

> My copy of this one is private. Use the official repository above; the guide and skill below are also on the Agent Stack site.

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/genkit/SKILL.md` — Claude Code skill (installed as `agentstack-genkit`)
- Official docs: https://genkit.dev

[← All repos](../README.md)
