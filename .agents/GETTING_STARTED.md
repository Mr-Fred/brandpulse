# BrandPulse — Getting Started

On-demand setup and verification guide (not loaded into `always_on` context).

## Prerequisites
- Python 3.11+ and `uv`
- Optional for live runs: PostgreSQL with `pgvector` (`DATABASE_URL`), Google API key (`GOOGLE_API_KEY`) or GCP Vertex AI project (`GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION`)

## Development Workflow
- Design specification: `docs/designs/0001-brandpulse-v1-architecture.md`
- Execution plan & scorecard: `docs/plans/PLAN.md`, `docs/plans/scorecard.json`

## Verification Commands
- **Harness check:** `hb check --strict .` and `hb doctor .`
- **Design lint:** `hb design-lint --tier full docs/designs/0001-brandpulse-v1-architecture.md`
- **Tests (active from Slice 1):** `uv run pytest -q`
- **Lint (active from Slice 1):** `uv run ruff check src tests`
- **Typecheck (active from Slice 1):** `uv run mypy --strict src`
