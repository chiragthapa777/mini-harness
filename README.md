# mini-harness

A mini harness usable as your personal AI agent. Monorepo: web app + API server on
top of a shared harness core (agentic loop, memory, tools).

Docs:

- [docs/architecture.md](docs/architecture.md) — the planned system shape (diagram + rationale)
- [docs/implementation.md](docs/implementation.md) — what's actually built: endpoints, schema, packages, gaps
- [docs/agent-run.md](docs/agent-run.md) — how one run works end to end: working memory, the loop, tool calls, persistence
- [docs/coder.md](docs/coder.md) — installing and updating `mini-coder`, the local coding-agent CLI
- [docs/mini-coder-architecture.md](docs/mini-coder-architecture.md) — how `mini-coder` is built, and why

## Stack

| Concern | Choice |
|---|---|
| Language | TypeScript |
| Frontend | React (Vite) + Tailwind |
| Backend | Express |
| SQL + vector store | Postgres (`pgvector`) |
| LLM access | `packages/llm` — thin chat transport over official provider SDKs |
| Provider | OpenRouter (OpenAI wire format), default model `z-ai/glm-5.3-flash` |

### Memory layer (`packages/memory`)

| Concern | Choice |
|---|---|
| Database driver | `pg` (node-postgres) via `packages/db` |
| Vector search | `pgvector` extension, `vector(1536)` columns in `packages/db/schema.sql` |
| Embeddings | OpenAI-compatible embeddings API through the `openai` SDK in `packages/llm` (default model `text-embedding-3-small`; `openai/text-embedding-3-small` when routed through OpenRouter), requested at 1536 dimensions |
| Fact extraction / consolidation | Chat model via `packages/llm`, prompts in `packages/memory/src/prompts.ts` |
| Background jobs | Postgres-backed queue in `packages/jobs` — no broker |
| Tests | `tsx --test` (Node test runner) |

Tool calls are not provider-native function calling — the agent emits a fenced
```tool_call``` block and the harness parses it, so the wire protocol is identical
across models. See `AGENTS.md` for the full design rationale.

## Repo layout

```
apps/
  api/    Express API — auth, conversations, run loop
  web/    React chat UI
  coder/  mini-coder, the local coding-agent CLI
packages/
  core/     agentic loop, tools, guardrails
  llm/      chat transport (only place a provider SDK is named)
  memory/   procedural / semantic / episodic memory + consolidation
  db/       Postgres schema + client
  search/   web search & scrape tools
  config/   shared config loading
docs/       architecture
```

## Prerequisites

- Node >= 22
- pnpm 10
- Docker (for local Postgres)

## Setup

```bash
pnpm install
cp .env.example .env
```

Fill in `.env`:

- `OPENROUTER_API_KEY` (or an alternate provider key if you switch `AGENT_PROVIDER`)
- `JWT_SECRET` — any long random string
- `ADMIN_EMAIL` / `ADMIN_PASSWORD` — seeds the one admin account on first boot; every
  other user is created by an admin afterward (no public register route)

Start Postgres:

```bash
docker compose up -d
```

The schema in `packages/db/schema.sql` applies automatically on first boot of an
empty volume. To re-apply manually:

```bash
pnpm db:schema
```

Run everything:

```bash
pnpm dev
```

## Scripts

| Command | What |
|---|---|
| `pnpm dev` | run all apps in parallel |
| `pnpm build` | build all packages/apps |
| `pnpm typecheck` | typecheck the whole monorepo |
| `pnpm test` | run all tests |

## Before you go public (checklist for forks/clones)

- Never commit `.env` — only `.env.example` is tracked (already enforced by `.gitignore`)
- Rotate/replace `JWT_SECRET` and all provider API keys per deployment, don't reuse
  values across environments
- `ADMIN_PASSWORD` in `.env` is a bootstrap value — change it after first login
