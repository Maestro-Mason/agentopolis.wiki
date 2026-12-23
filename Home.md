# Agentopolis

Agentopolis is an open-source, deterministic agent-based civilization simulator. It models population growth, aging, death, needs, work, relationships, businesses, public institutions, treasury, movement, and a visual town map.

## Current status

- Python/FastAPI simulation backend
- React/Vite/TypeScript visual frontend
- Optional OpenAI-compatible LLM routing through FreeLLMAPI
- Public API and WebSocket endpoints for live state
- Procedural locations including homes, town hall, treasury, college, quantum center, data center, market, bakery, and farm
- Designed to run without a GPU

## Quick links

- [Source repository](https://github.com/Maestro-Mason/agentopolis)
- [Issues and help wanted](https://github.com/Maestro-Mason/agentopolis/issues)
- [Architecture](Architecture)
- [Running locally](Running-Locally)
- [Simulation model](Simulation-Model)
- [Experiments](Experiments)

## Quick start

```bash
git clone https://github.com/Maestro-Mason/agentopolis.git
cd agentopolis
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn backend.app:app --host 0.0.0.0 --port 8181
```

Open http://127.0.0.1:8181/. The simulator is deterministic when its seed and configuration are held constant.

## Help wanted

Contributions are welcome, especially around richer economic systems, map rendering, agent decision policies, experiment reporting, tests, documentation, and GPU-free performance. Please open an issue before large changes so design decisions can be discussed.