# AGENTS.md

## Cursor Cloud specific instructions

This repo is the **Bee Agent Framework Starter** — a small TypeScript CLI that runs
LLM-powered agents. There is no web server or database; the "app" is a set of CLI
entrypoints under `src/` that you run with `tsx`:

- `src/agent.ts` — ReAct agent with weather (`OpenMeteo`) + web search (`DuckDuckGo`) tools. This is the primary demo entrypoint.
- `src/agent_workflow.ts` — multi-step content-creator workflow (planner → writer → editor).
- `src/agent_code_interpreter.ts` — needs the Code Interpreter service (Docker, see below).
- `src/agent_observe.ts` — needs the observability stack (Docker, see below).

Run an entrypoint (interactive) with `npm run start src/agent.ts`, or feed a single
prompt via stdin: `echo 'What is the weather in Tokyo?' | npm run start src/agent.ts`.

### Node version

The default VM Node is v22 (`/exec-daemon/node`, which wins on `PATH`). `.nvmrc` pins
`18.20.4` and CI uses it; the project runs fine on both. To match `.nvmrc` exactly in a
shell, source nvm and prepend it to `PATH`:

```bash
export NVM_DIR="$HOME/.nvm"; . "$NVM_DIR/nvm.sh"
nvm install 18.20.4 >/dev/null && nvm use 18.20.4 >/dev/null
export PATH="$NVM_DIR/versions/node/v18.20.4/bin:$PATH"
```

Standard dev commands live in `package.json` scripts: `npm run lint`, `npm run format`
(prettier check), `npm run ts:check`, `npm run build`. The pre-commit hook (`.husky/pre-commit`)
runs `ts:check && lint && format`, so run those before committing.

### LLM provider is required to run any agent (not in the update script)

Agents need an LLM backend selected by `LLM_BACKEND` in `.env` (created automatically from
`.env.template` by the `prepare` script during `npm ci`). The default backend is `ollama`
(fully local, no API keys). An LLM runtime is a heavy external/system dependency, so it is
intentionally **not** part of the update script — set it up as follows when you need to run agents:

1. Install Ollama (needs `zstd`): `sudo apt-get install -y zstd` then `curl -fsSL https://ollama.com/install.sh | sh`.
2. systemd is not running here, so start the server yourself in a tmux session: `ollama serve` (listens on `127.0.0.1:11434`). It is not auto-started on boot.
3. Pull the model the framework's ReAct prompts target: `ollama pull llama3.1:8b`. Smaller models often fail to follow the agent's tool-call format.

With the default `.env`, the Ollama client falls back to `http://127.0.0.1:11434` and model
`llama3.1:8b`, so once `ollama serve` is running with that model the agents work as-is.

Alternatively, set `LLM_BACKEND` to `openai`/`groq`/`watsonx`/`azure`/`vertexai` in `.env` and
supply the matching API-key env vars (see `.env.template`) — these avoid the local model entirely.

### Gotchas

- CPU-only inference with `llama3.1:8b` is slow (~6 tokens/sec). A full weather ReAct run
  (thought → tool call → final answer) takes roughly 2–4 minutes here. This is expected; be patient
  and don't assume the process is hung. Tool output only prints after the (slow) model step that follows it.
- The interactive reader reads from a TTY; for one-shot runs pipe the prompt via stdin and the
  process exits on EOF.
- `BEE_FRAMEWORK_INSTRUMENTATION_ENABLED=true` in `.env` points telemetry at `127.0.0.1:4002`
  (the observe stack). It is harmless when that stack is down for the basic `src/agent.ts` run.

### Optional Docker services (not preinstalled)

`src/agent_code_interpreter.ts` and `src/agent_observe.ts` depend on services in
`docker-compose.yml` started via `npm run infra:start` (profiles `code_interpreter` / `observe`).
Docker is **not** installed on the base VM; install it first if you need these. See `README.md`
sections "Code interpreter" and "Observability" for the exact run steps.
