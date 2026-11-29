# Execution Plan: BrandPulse v1 — Multi-Vertical E-Commerce Content Engine

- **Design Document:** `0001-brandpulse-v1-architecture.md`
- **Tier:** `full`
- **Total Slices:** 11
- **Total Est. LOC:** 3100
- **Max Slice LOC:** 350

## Slice Summary

| ID | Slice | Layer | Files / Scope | Verification Command | Est. LOC |
| --- | --- | --- | --- | --- | --- |
| S1 | Slice 1 | Core | `pyproject.toml`, `src/brandpulse/core/models.py`, `src/brandpulse/core/ports.py`, `tests/unit/test_models.py` | `uv run pytest -q tests/unit/test_models.py && uv run ruff check src tests` | 290 |
| S2 | Slice 2 | Core | `src/brandpulse/core/verticals.py`, `src/brandpulse/core/compliance.py`, `tests/unit/test_compliance.py` | `uv run pytest -q tests/unit/test_compliance.py && uv run mypy --strict src` | 280 |
| S3 | Slice 3 | Adapter | `src/brandpulse/adapters/sqlite_store.py`, `tests/unit/test_sqlite_store.py` | `uv run pytest -q tests/unit/test_sqlite_store.py && uv run ruff check src tests` | 260 |
| S4 | Slice 4 | Adapter | `src/brandpulse/adapters/postgres/catalog.py`, `runs.py`, `receipts.py`, `store.py`, `dsn.py`, `migrations/001_init.sql`, `tests/integration/test_postgres_store.py` | `uv run pytest -q tests/integration/test_postgres_store.py && uv run mypy --strict src` | 350 |
| S5 | Slice 5 | Adapter | `src/brandpulse/adapters/net_guard.py`, `src/brandpulse/adapters/research_tools.py`, `tests/unit/test_net_and_research.py` | `uv run pytest -q tests/unit/test_net_and_research.py && uv run ruff check src tests` | 310 |
| S6 | Slice 6 | Observability | `src/brandpulse/observability/telemetry.py`, `tests/unit/test_telemetry.py` | `uv run pytest -q tests/unit/test_telemetry.py && uv run mypy --strict src` | 210 |
| S7 | Slice 7 | Workflow | `src/brandpulse/workflows/brief_graph.py`, `src/brandpulse/workflows/generation_graph.py`, `tests/unit/test_workflow_graphs.py` | `uv run pytest -q tests/unit/test_workflow_graphs.py && uv run ruff check src tests` | 340 |
| S8 | Slice 8 | Adapter | `src/brandpulse/adapters/publishers.py`, `tests/unit/test_publishers.py` | `uv run pytest -q tests/unit/test_publishers.py && uv run mypy --strict src` | 250 |
| S9 | Slice 9 | Service | `src/brandpulse/services/campaign_service.py`, `tests/unit/test_campaign_service.py` | `uv run pytest -q tests/unit/test_campaign_service.py && uv run ruff check src tests` | 300 |
| S10 | Slice 10 | Entrypoint | `src/brandpulse/api/app.py`, `tests/e2e/test_api.py` | `uv run pytest -q tests/e2e/test_api.py && uv run mypy --strict src` | 260 |
| S11 | Slice 11 | Entrypoint | `src/brandpulse/cli/main.py`, `tests/e2e/test_cli.py`, `tests/unit/test_architecture_guards.py` | `uv run pytest -q && uv run ruff check src tests && uv run mypy --strict src` | 250 |

## Execution Checklist

### S1: Slice 1 (Core, ~290 LOC)
- [ ] Implement scoped files: `pyproject.toml`, `src/brandpulse/core/models.py`, `src/brandpulse/core/ports.py`, `tests/unit/test_models.py`
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q tests/unit/test_models.py && uv run ruff check src tests`

### S2: Slice 2 (Core, ~280 LOC)
- [ ] Implement scoped files: `src/brandpulse/core/verticals.py`, `src/brandpulse/core/compliance.py`, `tests/unit/test_compliance.py`
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q tests/unit/test_compliance.py && uv run mypy --strict src`

### S3: Slice 3 (Adapter, ~260 LOC)
- [ ] Implement scoped files: `src/brandpulse/adapters/sqlite_store.py`, `tests/unit/test_sqlite_store.py`
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q tests/unit/test_sqlite_store.py && uv run ruff check src tests`

### S4: Slice 4 (Adapter, ~350 LOC)
- [ ] Implement scoped files: `src/brandpulse/adapters/postgres/catalog.py`, `runs.py`, `receipts.py`, `store.py`, `dsn.py`, `migrations/001_init.sql`, `tests/integration/test_postgres_store.py`
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q tests/integration/test_postgres_store.py && uv run mypy --strict src`

### S5: Slice 5 (Adapter, ~310 LOC)
- [ ] Implement scoped files: `src/brandpulse/adapters/net_guard.py`, `src/brandpulse/adapters/research_tools.py`, `tests/unit/test_net_and_research.py`
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q tests/unit/test_net_and_research.py && uv run ruff check src tests`

### S6: Slice 6 (Observability, ~210 LOC)
- [ ] Implement scoped files: `src/brandpulse/observability/telemetry.py`, `tests/unit/test_telemetry.py`
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q tests/unit/test_telemetry.py && uv run mypy --strict src`

### S7: Slice 7 (Workflow, ~340 LOC)
- [ ] Implement scoped files: `src/brandpulse/workflows/brief_graph.py`, `src/brandpulse/workflows/generation_graph.py`, `tests/unit/test_workflow_graphs.py`
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q tests/unit/test_workflow_graphs.py && uv run ruff check src tests`

### S8: Slice 8 (Adapter, ~250 LOC)
- [ ] Implement scoped files: `src/brandpulse/adapters/publishers.py`, `tests/unit/test_publishers.py`
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q tests/unit/test_publishers.py && uv run mypy --strict src`

### S9: Slice 9 (Service, ~300 LOC)
- [ ] Implement scoped files: `src/brandpulse/services/campaign_service.py`, `tests/unit/test_campaign_service.py`
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q tests/unit/test_campaign_service.py && uv run ruff check src tests`

### S10: Slice 10 (Entrypoint, ~260 LOC)
- [ ] Implement scoped files: `src/brandpulse/api/app.py`, `tests/e2e/test_api.py`
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q tests/e2e/test_api.py && uv run mypy --strict src`

### S11: Slice 11 (Entrypoint, ~250 LOC)
- [ ] Implement scoped files: `src/brandpulse/cli/main.py`, `tests/e2e/test_cli.py`, `tests/unit/test_architecture_guards.py`
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q && uv run ruff check src tests && uv run mypy --strict src`

## Acceptance Rubric

- [ ] **R1:** AC-1: Core DTOs reject `Decimal("NaN")`, `Decimal("Infinity")`, `price <= 0`, bad ISO currency, empty channels, blank IDs, and oversized text fields (`uv run pytest -q tests/unit/test_models.py` -> Exit 0 with all boundary and sanitization tests passing)
- [ ] **R2:** AC-2: Compliance strips zero-width/diacritic obfuscation, enforces word boundaries (`cure` != `secure`), ignores shipping thresholds, blocks hallucinated URLs even when research is off, and fails fast on unknown verticals (`uv run pytest -q tests/unit/test_compliance.py` -> Exit 0 with deterministic violation codes and clean pass (`violations == ()`))
- [ ] **R3:** AC-3: SqliteStore persists multi-process runs, enforces CAS version conflicts, digest-checked idempotency, stale-lease reclamation, and two-phase publish receipts (`uv run pytest -q tests/unit/test_sqlite_store.py` -> Exit 0 with persistence, CAS, lease, and receipt tests green)
- [ ] **R4:** AC-4: PostgresStore passes real PostgreSQL tests (`migrations/001_init.sql`, `brandpulse`/`adk` schema separation, DSN translator, concurrent CAS race, `23505` idempotency, `Decimal` JSONB round-trip) (`uv run pytest -q tests/integration/test_postgres_store.py` -> Exit 0 against ephemeral Postgres container with zero mocked SQL)
- [ ] **R5:** AC-5: `PinnedSafeNetworkBackend` blocks DNS rebinding, redirects, non-443 ports, `224.0.0.1`, `64:ff9b::169.254.169.254`, `169.254.169.254`, `::1`, RFC1918, and gzip bombs; research tools honor timeouts (`uv run pytest -q tests/unit/test_net_and_research.py` -> Exit 0 with all SSRF, streaming-cap, and timeout tests green)
- [ ] **R6:** AC-6: Telemetry emits OTel spans, correlated JSON logs (`run_id`, `brand_id`, `session_id`, `trace_id`), metrics, and redacts `SecretStr` fields (`uv run pytest -q tests/unit/test_telemetry.py` -> Exit 0 with OTel in-memory exporter assertions passing)
- [ ] **R7:** AC-7: Stage 1 & Stage 2 ADK 2.0 graphs execute dynamic channel subsets, skip disabled research, preserve last-known-compliant drafts, and cap stubborn critics at `revision_count == 2` (`FAILED_COMPLIANCE`) with `FakeLlm` (`uv run pytest -q tests/unit/test_workflow_graphs.py` -> Exit 0 with `GOOGLE_API_KEY=""` and zero outbound sockets)
- [ ] **R8:** AC-8: Publishers enforce `EXPORT_ROOT` + `O_NOFOLLOW` confinement, HMAC-SHA256 webhook signing, and two-phase receipt transitions; `CampaignService` enforces cross-brand session isolation (`403`) and live legal re-check (`uv run pytest -q tests/unit/test_publishers.py tests/unit/test_campaign_service.py` -> Exit 0 with path-traversal, webhook, tenant, and CAS tests green)
- [ ] **R9:** AC-9: FastAPI fails closed on non-loopback without API key, serves `/v1` E2E; CLI runs multi-command offline via SQLite; `core/` is pure; modules `<= 250` LOC; lint, strict mypy, `uv run hb check --strict .`, and `uv run hb drift --mode strict` pass (`uv run pytest -q && uv run ruff check src tests && uv run mypy --strict src && uv run hb check --strict . && uv run hb drift --mode strict docs/designs/0001-brandpulse-v1-architecture.md src/brandpulse` -> Exit 0 across all tests, static analysis, harness check, and strict drift)
