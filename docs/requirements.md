# Hydra v0.1 requirements

Status: draft, waiting for review
Owner: Son (product owner and reviewer)

## 1. Problem

Most AI coding agents are tied to one company: Claude Code uses Claude, Codex CLI uses OpenAI, Gemini CLI uses Gemini.
Hydra is one terminal agent that can talk to many providers and switch between them in the same chat.

Hydra is also a learning project. The code must be small and easy to read, so a person can learn how an agent harness works by reading it.

## 2. Users

- **Primary user:** a developer who runs Hydra in a terminal, inside a project folder, with their own API keys.
- **Secondary user:** a learner who reads the code to understand how a harness works.

## 3. Scope of v0.1

### 3.1 Functional requirements

Each requirement has an ID. Issues and pull requests link to these IDs.

| ID | Requirement |
| --- | --- |
| FR-1 | The user starts Hydra with one command (`npm start`) and gets a chat prompt in the terminal. |
| FR-2 | The model's answer streams to the terminal as it is written. |
| FR-3 | Hydra keeps the chat history for the whole session, so the model remembers earlier messages. |
| FR-4 | Hydra supports 3 providers: Anthropic (Claude), Google (Gemini) and OpenAI. |
| FR-5 | The user picks the start provider with the `PROVIDER` environment variable. The default is Claude. |
| FR-6 | The user switches provider during a chat with `/model <name>`. The chat history is kept after the switch. |
| FR-7 | `/clear` deletes the chat history. `/exit` closes Hydra. |
| FR-8 | Tool `readFile`: the model can read a text file. |
| FR-9 | Tool `writeFile`: the model can create or replace a text file. |
| FR-10 | Tool `runCommand`: the model can run a shell command and see its output. |
| FR-11 | `writeFile` and `runCommand` ask the user `y/n` before they run. Anything other than `y` means no, and the model is told the user said no. |
| FR-12 | The terminal shows each tool call (name and input) and a short part of its result. |
| FR-13 | When a tool fails, the error goes back to the model as text, so the model can try again. Hydra does not crash. |
| FR-14 | When a provider call fails (bad key, network, rate limit), Hydra prints the error and the chat goes on. |
| FR-15 | The model can call tools many times in one turn, up to a limit of 10 steps. |

### 3.2 Non-functional requirements

| ID | Requirement |
| --- | --- |
| NFR-1 | **Security.** API keys are read only from environment variables or a local `.env` file. No key is ever committed. The repo has a `.env.example` with empty values. |
| NFR-2 | **Safety.** Nothing changes on the user's machine (file write, command) without the user's `y`. |
| NFR-3 | **Readable code.** The source is small (target: under 400 lines in `src/`). Each file starts with a comment that says what it does. |
| NFR-4 | **Stack.** TypeScript, Node.js 26 (current LTS), Vercel AI SDK 7. |
| NFR-5 | **Quality.** Type check, lint and tests pass in CI on every pull request. |
| NFR-6 | **Tests need no keys.** Tests use a fake model, so they run in CI with no API keys and no cost. |
| NFR-7 | **Platforms.** Works on macOS and Linux. Windows is not tested in v0.1. |
| NFR-8 | **Command timeout.** A command run by `runCommand` stops after 60 seconds. |

## 4. Out of scope for v0.1

These are good ideas for later, but not now:

- Edit tool (change part of a file). v0.1 replaces whole files.
- Search tools (grep, glob, web search).
- Saving chats to disk and loading them later.
- Token counting, cost tracking, prompt caching.
- Context compaction when the chat gets too long.
- MCP servers, sub-agents, plugins.
- A config file. v0.1 uses environment variables only.
- Sandboxing commands. v0.1 relies on the `y/n` approval.
- Any UI other than plain terminal text.

## 5. Acceptance criteria

v0.1 is done when all of these are true:

1. With a valid key for each provider, a user can chat with Claude, switch to Gemini, then to OpenAI, and each model can answer a question about an earlier message.
2. The user asks "read package.json and tell me the project name". The model calls `readFile` and answers right.
3. The user asks the model to create a file. Hydra asks first. On `n`, no file is made. On `y`, the file is made.
4. The user asks the model to run `ls`. Hydra asks first, then shows the output.
5. A wrong API key prints an error and the chat goes on.
6. CI is green on `main`.
7. A new person can install and run Hydra by following the README.

## 6. Open questions

- Which model should each provider use by default? Proposal: the newest mid-size model of each (for example Claude Sonnet, Gemini Flash). Decided in the design doc.
- Should `/model` also accept a full model id (for example `/model claude:claude-opus-5-5`)? Proposal: not in v0.1.
