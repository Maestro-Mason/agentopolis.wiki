# Simulation model

Each simulation tick advances the world clock and applies agent decisions. The model tracks:

- population, births, aging, and deaths
- needs and resource consumption
- professions, work, businesses, and wages
- relationships and household movement
- public services and institutions
- taxes and a public treasury
- events, metrics, and snapshots

The default configuration targets 10% daily population growth for the civilization scenario. This is a simulation parameter, not a claim about real-world demographic behavior.

## Determinism

Use a fixed seed and identical configuration for reproducible runs. Keep external integrations disabled for pure deterministic experiments.

## Performance

The live clock can run at a slower tick interval on CPU-only hosts. The frontend limits visible markers when populations become large so the UI remains responsive while the API retains the complete state.