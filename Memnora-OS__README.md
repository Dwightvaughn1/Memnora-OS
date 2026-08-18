# Memnora

**Memnora is an application-independent digital operator.**

The owner opens and authenticates whatever applications they want to use. Each available application, page, tab, window, editor, exchange, AI tool, or other interface becomes a **Surface**.

Memnora coordinates helpers across those Surfaces, observes the available UI, performs authorized actions through the device operator, captures results into shared state, and continues toward the owner's goal.

## Canonical loop
`Goal → Discover Surfaces → Assign Helpers → Observe → Act → Capture Result → Share State → Select Next Surface → Continue → Result`

## AI is optional
The default planner is deterministic and requires no AI service.

```bash
export MEMNORA_AI_ENABLED=false
```

Optional model mode:
```bash
export MEMNORA_AI_ENABLED=true
export MEMNORA_AI_BASE_URL=http://localhost:11434/v1
export MEMNORA_AI_MODEL=llama3.2
export MEMNORA_AI_KEY=ollama
```

## Run
```bash
python -m pip install -r backend/requirements.txt
python setup/healthcheck.py
python backend/server.py
```

## Test
```bash
python -m unittest discover -s tests -v
python scripts/verify_repository.py
```

GitHub Actions runs verification automatically. See `PRODUCT_SPEC.md`, `ARCHITECTURE.md`, and `ROADMAP.md`.

## License
No license has been selected yet. See `LICENSE_NOT_SELECTED.md`.
