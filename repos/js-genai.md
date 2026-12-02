# Google Gen AI SDK for JS — `chaitu0608/js-genai`

The official TypeScript/JavaScript SDK for Gemini and Vertex AI.

**Layer:** Brains · **Upstream:** https://github.com/googleapis/js-genai (Google) · **License:** Apache-2.0

## Get it

```bash
gh repo clone chaitu0608/js-genai
cd js-genai
```

## Use it

**Install**

```bash
npm install @google/genai
```

**Quick start**

```ts
import { GoogleGenAI } from '@google/genai';

const ai = new GoogleGenAI({ apiKey: process.env.GEMINI_API_KEY });

const res = await ai.models.generateContent({
  model: 'gemini-flash-latest',
  contents: 'Plan three subtasks for researching vector databases.',
});
console.log(res.text);
```

**Step by step**

1. Create an API key in Google AI Studio and export GEMINI_API_KEY.
2. Install @google/genai.
3. Call ai.models.generateContent / generateContentStream.
4. Add tools (function declarations) and responseSchema when the agent must act or return JSON.

**Its job in a swarm:** The lowest-level brain. Use it when one agent needs direct, dependency-light access to Gemini — inside a Next.js route, a worker, a CLI or a browser extension.

## Test it yourself

These are the exact commands that were run on this repo, with their results:

| Step | Result | Command |
|---|---|---|
| install | PASS | `npm ci --no-audit --no-fund` |
| build | PASS | `npm run build 2>&1 \| tail -5` |
| unit-test | PASS | `npm run unit-test 2>&1 \| tail -25` |

**Result:** `npm ci`, `npm run build` and `npm run unit-test` pass: 935 specs, 0 failures.

## In the repo

- `CHANGES-FROM-UPSTREAM.md` — the exact upstream commit and every file that differs
- `AGENT-STACK.md` — how it fits a swarm
- `TESTING.md` — full test report with output
- `.claude/skills/js-genai/SKILL.md` — Claude Code skill (installed as `agentstack-js-genai`)
- Official docs: https://googleapis.github.io/js-genai/

[← All repos](../README.md)
