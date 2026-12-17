# Hydra v0.1 design

Status: draft, waiting for review
Owner: Son (reviewer)
Based on: [requirements.md](requirements.md)

## 1. Summary

Hydra is a loop in the terminal. It reads what the user types, sends the chat history to a model, prints the answer, and runs tools the model asks for.
The Vercel AI SDK does the provider work: it turns one request format into the Anthropic, Google or OpenAI API, and runs the tool loop.
Hydra's own code only does 4 things: the chat loop, the provider list, the tools, and the approval prompt.

## 2. Parts

```mermaid
flowchart LR
    User((User in terminal)) <--> Chat[chat.ts<br/>chat loop and commands]
    Chat --> Agent[agent.ts<br/>one turn: model + tools]
    Agent --> Providers[providers.ts<br/>name to model]
    Agent --> Tools[tools.ts<br/>readFile, writeFile, runCommand]
    Tools --> Approve[approval.ts<br/>ask y/n]
    Approve <--> User
    Providers --> SDK[Vercel AI SDK]
    SDK --> A[Anthropic API]
    SDK --> G[Google API]
    SDK --> O[OpenAI API]
```

| File | Job | Requirements |
| --- | --- | --- |
| `src/index.ts` | Entry point. Loads `.env`, builds the parts, starts the chat. | FR-1 |
| `src/chat.ts` | Reads lines, handles `/model`, `/clear`, `/exit`, keeps the history, prints events. | FR-2, FR-3, FR-6, FR-7, FR-12, FR-14 |
| `src/agent.ts` | Runs one turn with `streamText`: model, instructions, history, tools, step limit. Returns a stream of events and the new messages. | FR-2, FR-15 |
| `src/providers.ts` | A map from provider name to a model. The only file that knows model ids. | FR-4, FR-5 |
| `src/tools.ts` | The 3 tools. Each returns text, also on error. | FR-8 to FR-11, FR-13 |
| `src/approval.ts` | The `askYesNo` function type and its terminal version. | FR-11, NFR-2 |

Each part gets what it needs as an argument (for example `tools.ts` gets an `askYesNo` function). This keeps the parts small and lets tests pass fakes.

## 3. One turn, step by step

```mermaid
sequenceDiagram
    actor U as User
    participant C as chat.ts
    participant A as agent.ts (AI SDK)
    participant M as Model API
    participant T as tools.ts
    U->>C: "create hello.txt"
    C->>A: history + new message
    A->>M: request (history, tools)
    M-->>A: tool call: writeFile(hello.txt)
    A->>T: execute writeFile
    T->>U: Write 5 chars to hello.txt? (y/n)
    U-->>T: y
    T-->>A: "Wrote hello.txt"
    A->>M: request + tool result
    M-->>A: text: "Done."
    A-->>C: stream of events, new messages
    C->>U: prints text and tool lines
    C->>C: adds new messages to history
```

The AI SDK repeats "model call, then tools" until the model answers with no tool call, or until 10 steps (`stopWhen: isStepCount(10)`).

## 4. Data

- **History:** one array of `ModelMessage` (the AI SDK's common format). After each turn, Hydra adds `result.responseMessages` (the model's messages and the tool results).
- **Why one format matters:** the history does not belong to any provider. So `/model gemini` can carry on a chat that Claude started (FR-6).
- **On error:** if a turn fails, Hydra removes the user message it just added. The history then stays valid for the next turn (FR-14).

## 5. Providers

| Name | Package | Default model | Key variable |
| --- | --- | --- | --- |
| `claude` | `@ai-sdk/anthropic` | `claude-sonnet-5-5` | `ANTHROPIC_API_KEY` |
| `gemini` | `@ai-sdk/google` | `gemini-3.5-flash` | `GOOGLE_GENERATIVE_AI_API_KEY` |
| `openai` | `@ai-sdk/openai` | `gpt-6-astra` | `OPENAI_API_KEY` |

This answers open question 1 in the requirements: a mid-size, current model per provider. The ids live only in `providers.ts`, so changing one is a one-line PR.
Open question 2 (full model ids in `/model`) stays out of v0.1.

A missing key fails only when that provider is used, not at start. So a user with one key can still use Hydra.

## 6. Decisions

| # | Decision | Why | Other option we did not pick |
| --- | --- | --- | --- |
| D1 | Use the Vercel AI SDK for providers and the tool loop. | It already maps one format to many APIs. We learn the harness, not 3 HTTP APIs. | Write our own adapter per provider. Good for learning later; too much for v0.1. |
| D2 | Ask for approval inside the tool's `execute` function. | Simple: one `await askYesNo()` line, easy to read and test. | The SDK's `toolApproval` setting. It stops the turn and needs a second call with the answer, which is more code for a terminal app. |
| D3 | Tools return errors as text, they do not throw. | The model sees the error and can fix its call (FR-13). | Throw and let the SDK report a tool error. Works, but the message format differs per case. |
| D4 | Plain `readline` for input, plain `console.log` for output. | No extra package, easy to read. | A terminal UI library (Ink, blessed). Later, if needed. |
| D5 | Settings come only from environment variables. | Fewest moving parts (requirements section 4). | A config file. Later. |
| D6 | ES modules, run with `tsx` in dev; no build step in v0.1. | `npm start` runs the TypeScript directly. | Compile to `dist/` with `tsc`. Not needed until we publish a package. |

## 7. Safety

- `writeFile` and `runCommand` always call `askYesNo` first. Only the exact answer `y` (after trim, any case) means yes.
- `runCommand` uses a 60 second timeout (NFR-8) and returns stdout and stderr.
- `readFile` does not ask: reading changes nothing. Note: the model can still read any file the user can read, for example `~/.ssh`. This is a known limit of v0.1.
- Keys are never printed. Errors from the SDK are printed as their message only.

## 8. Testing

- **Tool:** Vitest.
- **No keys:** tests use `MockLanguageModelV4` from `ai/test`, a fake model that returns answers and tool calls we script (NFR-6).
- **What we test:**
  - each tool on a temp folder: read ok, read missing file, write with `y`, write with `n`, command with `y`, command with `n`;
  - the agent turn: a fake model that calls `readFile`, then answers; check the new messages;
  - the chat commands: `/model` keeps history, `/clear` empties it, a failed turn removes the user message.
- **Not tested automatically:** real provider calls. We check those by hand with the acceptance criteria.

## 9. Repo and tooling

```
src/            source (section 2)
test/           Vitest tests
docs/           requirements and design
.github/        CI workflow, PR template, issue templates
.env.example    empty key names
```

- Node 26 (`engines` in `package.json` and `.nvmrc`).
- Scripts: `start`, `typecheck` (`tsc --noEmit`), `lint` (ESLint), `format` (Prettier), `test` (Vitest), `check` (all of them).
- CI (GitHub Actions) runs `npm ci` and `npm run check` on every PR and on `main`.

## 10. Risks

| Risk | What we do |
| --- | --- |
| A provider rejects history made by another provider (for example tool call ids or reasoning parts). | Test switching by hand in acceptance criterion 1. If it fails, strip provider-only parts before a switch. |
| AI SDK 7 changes its API in a minor release. | Pin exact versions in `package-lock.json`; update on purpose in its own PR. |
| The model runs a harmful command. | Approval before every command. The user must read it before typing `y`. |
