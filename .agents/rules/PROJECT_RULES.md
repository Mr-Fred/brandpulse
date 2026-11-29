---
trigger: always_on
---
# BrandPulse Project Rules

- **Stack:** Python 3.11+ (`uv`), Google ADK 2.0 graph workflows, FastAPI + CLI, PostgreSQL (`JSONB` + `pgvector`) + MCP Toolbox for Databases, Vertex AI Memory Bank.
- **Hexagonal isolation:** Keep `src/brandpulse/core/` 100% pure (zero DB, HTTP, GCP, or ADK runtime side effects). All external calls live in `adapters/`, `workflows/`, or `services/` behind protocols.
- **Bounded workflows & safety:** Cap critic revision loops (`max_revisions <= 2`), use parameterized SQL/MCP queries only, and reject private/loopback webhook targets (SSRF guard).
- **Verification:** Keep every PR slice `< 400` LOC with paired hermetic tests (`uv run pytest -q`, `uv run ruff check src tests`, `uv run mypy --strict src`).
- **Protected files:** Do not delete or bypass `AGENTS.md`, `.agents/harness.json`, or this file.
