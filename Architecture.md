# Architecture

Agentopolis is organized into four layers:

1. **Simulation core** — deterministic state transitions for agents, needs, aging, death, work, relationships, businesses, institutions, treasury, and movement.
2. **Backend API** — FastAPI endpoints expose health, state, agents, events, metrics, runs, exports, policies, experiments, and LLM status.
3. **Frontend** — Vite/TypeScript renders the live town map, locations, roads, agents, inspector, metrics, and experiment controls.
4. **Optional integrations** — Redis, external news/economic/weather APIs, and OpenAI-compatible LLM routing are opt-in.

## Design principles

- Keep the simulation runnable without a GPU.
- Keep the core deterministic and testable.
- Treat external APIs as optional adapters with safe failure.
- Preserve active service ports during deployment.
- Never commit credentials or production state.