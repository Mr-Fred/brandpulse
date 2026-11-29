# Execution Plan: BrandPulse v1 — Multi-Vertical E-Commerce Content Engine

- **Design Document:** `0001-brandpulse-v1-architecture.md`
- **Tier:** `full`
- **Total Slices:** 9
- **Total Est. LOC:** 2250
- **Max Slice LOC:** 290

## Slice Summary

| ID | Slice | Layer | Files / Scope | Verification Command | Est. LOC |
| --- | --- | --- | --- | --- | --- |
| S1 | Slice 1 | Core | `pyproject.toml`, `src/brandpulse/core/models.py`, `src/brandpulse/core/ports.py`, `tests/unit/test_models.py` | `uv run pytest -q tests/unit/test_models.py && uv run ruff check src tests` | 250 |
| S2 | Slice 2 | Core | `src/brandpulse/core/verticals.py`, `src/brandpulse/core/compliance.py`, `tests/unit/test_compliance.py` | `uv run pytest -q tests/unit/test_compliance.py && uv run mypy --strict src` | 240 |
| S3 | Slice 3 | Adapter | `src/brandpulse/adapters/memory_store.py`, `tests/unit/test_memory_store.py` | `uv run pytest -q tests/unit/test_memory_store.py && uv run ruff check src tests` | 210 |
| S4 | Slice 4 | Adapter | `src/brandpulse/adapters/postgres_store.py`, `migrations/001_init.sql`, `tests/unit/test_postgres_store.py` | `uv run pytest -q tests/unit/test_postgres_store.py && uv run mypy --strict src` | 260 |
| S5 | Slice 5 | Adapter | `src/brandpulse/adapters/mcp_toolbox.py`, `src/brandpulse/adapters/research_tools.py`, `toolbox/tools.yaml`, `tests/unit/test_research_tools.py` | `uv run pytest -q tests/unit/test_research_tools.py && uv run ruff check src tests` | 260 |
| S6 | Slice 6 | Workflow | `src/brandpulse/workflows/nodes.py`, `src/brandpulse/workflows/graphs.py`, `tests/unit/test_workflow_graphs.py` | `uv run pytest -q tests/unit/test_workflow_graphs.py && uv run mypy --strict src` | 290 |
| S7 | Slice 7 | Service | `src/brandpulse/services/campaign_service.py`, `src/brandpulse/adapters/publishers.py`, `tests/unit/test_campaign_service.py` | `uv run pytest -q tests/unit/test_campaign_service.py && uv run ruff check src tests` | 280 |
| S8 | Slice 8 | Entrypoint | `src/brandpulse/api/app.py`, `tests/e2e/test_api.py` | `uv run pytest -q tests/e2e/test_api.py && uv run mypy --strict src` | 230 |
| S9 | Slice 9 | Entrypoint | `src/brandpulse/cli/main.py`, `tests/e2e/test_cli.py`, `tests/unit/test_architecture_guards.py` | `uv run pytest -q && uv run ruff check src tests && uv run mypy --strict src` | 230 |

## Execution Checklist

### S1: Slice 1 (Core, ~250 LOC)
- [ ] Implement scoped files: ``pyproject.toml`, `src/brandpulse/core/models.py`, `src/brandpulse/core/ports.py`, `tests/unit/test_models.py``
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q tests/unit/test_models.py && uv run ruff check src tests`

### S2: Slice 2 (Core, ~240 LOC)
- [ ] Implement scoped files: ``src/brandpulse/core/verticals.py`, `src/brandpulse/core/compliance.py`, `tests/unit/test_compliance.py``
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q tests/unit/test_compliance.py && uv run mypy --strict src`

### S3: Slice 3 (Adapter, ~210 LOC)
- [ ] Implement scoped files: ``src/brandpulse/adapters/memory_store.py`, `tests/unit/test_memory_store.py``
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q tests/unit/test_memory_store.py && uv run ruff check src tests`

### S4: Slice 4 (Adapter, ~260 LOC)
- [ ] Implement scoped files: ``src/brandpulse/adapters/postgres_store.py`, `migrations/001_init.sql`, `tests/unit/test_postgres_store.py``
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q tests/unit/test_postgres_store.py && uv run mypy --strict src`

### S5: Slice 5 (Adapter, ~260 LOC)
- [ ] Implement scoped files: ``src/brandpulse/adapters/mcp_toolbox.py`, `src/brandpulse/adapters/research_tools.py`, `toolbox/tools.yaml`, `tests/unit/test_research_tools.py``
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q tests/unit/test_research_tools.py && uv run ruff check src tests`

### S6: Slice 6 (Workflow, ~290 LOC)
- [ ] Implement scoped files: ``src/brandpulse/workflows/nodes.py`, `src/brandpulse/workflows/graphs.py`, `tests/unit/test_workflow_graphs.py``
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q tests/unit/test_workflow_graphs.py && uv run mypy --strict src`

### S7: Slice 7 (Service, ~280 LOC)
- [ ] Implement scoped files: ``src/brandpulse/services/campaign_service.py`, `src/brandpulse/adapters/publishers.py`, `tests/unit/test_campaign_service.py``
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q tests/unit/test_campaign_service.py && uv run ruff check src tests`

### S8: Slice 8 (Entrypoint, ~230 LOC)
- [ ] Implement scoped files: ``src/brandpulse/api/app.py`, `tests/e2e/test_api.py``
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q tests/e2e/test_api.py && uv run mypy --strict src`

### S9: Slice 9 (Entrypoint, ~230 LOC)
- [ ] Implement scoped files: ``src/brandpulse/cli/main.py`, `tests/e2e/test_cli.py`, `tests/unit/test_architecture_guards.py``
- [ ] Add paired hermetic tests and keep diff within slice LOC budget
- [ ] Verify command passes: `uv run pytest -q && uv run ruff check src tests && uv run mypy --strict src`

## Acceptance Rubric

- [ ] **R1:** AC-1: Core DTOs reject `price <= 0`, empty `channels`, blank IDs, and deduplicate requested channels cleanly (`uv run pytest -q tests/unit/test_models.py` -> Exit 0 with all boundary validation tests passing)
- [ ] **R2:** AC-2: VerticalPack fails fast on unknown verticals and NFKC compliance evaluator flags banned claims, price mismatches, and clean passes (`violations == ()`) (`uv run pytest -q tests/unit/test_compliance.py` -> Exit 0 with deterministic violation code and clean-pass assertions)
- [ ] **R3:** AC-3: InMemoryStore enforces CAS version conflicts and idempotency keys across brand, product, and run lifecycles (`uv run pytest -q tests/unit/test_memory_store.py` -> Exit 0 with CAS conflict and lifecycle tests passing)
- [ ] **R4:** AC-4: PostgresStore builds parameterized SQL with CAS guards and `migrations/001_init.sql` parses cleanly with schema_version and JSONB/pgvector tables (`uv run pytest -q tests/unit/test_postgres_store.py` -> Exit 0 with parameterized SQL and DDL validation green)
- [ ] **R5:** AC-5: Research tools enforce timeouts (`<= 30s`) via `httpx.MockTransport`, degrade gracefully, and `toolbox/tools.yaml` validates read-only parameterized queries (`uv run pytest -q tests/unit/test_research_tools.py` -> Exit 0 with timeout, citation, and toolbox schema tests green)
- [ ] **R6:** AC-6: 2-stage ADK 2.0 graphs skip research when disabled, pause at `AWAITING_APPROVAL`, fan out channels in parallel, and halt stubborn critics at `revision_count == 2` with `FAILED_COMPLIANCE` using `FakeLlm` offline (`uv run pytest -q tests/unit/test_workflow_graphs.py` -> Exit 0 with zero network calls and all graph invariants verified)
- [ ] **R7:** AC-7: CampaignService enforces snapshots, `revise_brief`/`approve_brief` CAS, compliance re-check before publish, and SSRF rejection of `http://`, `localhost`, `::1`, RFC1918, `169.254.169.254`, and private DNS targets (`uv run pytest -q tests/unit/test_campaign_service.py` -> Exit 0 with service CAS and SSRF blocking assertions green)
- [ ] **R8:** AC-8: FastAPI `/v1` routes bind loopback by default, redact secrets in responses, and complete start -> revise -> approve -> publish E2E (`uv run pytest -q tests/e2e/test_api.py` -> Exit 0 with all HTTP E2E flows passing)
- [ ] **R9:** AC-9: `brandpulse` CLI runs E2E, `core/` has zero I/O/ADK imports, all modules are `<= 250` LOC, and strict lint, mypy, harness, and drift checks pass (`uv run pytest -q && uv run ruff check src tests && uv run mypy --strict src && hb check --strict . && hb drift --mode strict docs/designs/0001-brandpulse-v1-architecture.md src/brandpulse` -> Exit 0 across full test suite, static checks, and strict drift)
