# BrandPulse — Project Structure

On-demand architecture and directory map (not loaded into `always_on` context).

## Planned Layout (v1)
- `pyproject.toml` — `uv`-managed Python 3.11+ package (`brandpulse`), runtime/dev deps (including pinned `harness-builder==1.0.0`), `ruff`, `mypy`, and `pytest` config.
- `src/brandpulse/core/` — Pure functional domain core (zero I/O, network, DB, or ADK imports; every module `<= 250` LOC):
  - `models.py` — `RunStatus`, `Channel`, `PublishStatus`, `BrandProfile`, `Product`, `ContentRequest`, `CampaignRun`, `CampaignBrief`, `CampaignBundle`, `ComplianceReport`, `PublishTarget`, `PublishReceipt`.
  - `ports.py` — `BrandPulseStore`, `KnowledgeRetriever` (Phase 2 seam), `PublisherAdapter`, `ResearchProvider`.
  - `verticals.py` — Immutable versioned `VerticalPack` constants (`general_ecommerce`, `streetwear`).
  - `compliance.py` — Deterministic banned-claim (zero-width/diacritic/NFKC + word-boundary), product-price, and URL/citation validator.
- `src/brandpulse/adapters/` — Imperative shell adapters:
  - `sqlite_store.py` — Stdlib SQLite `BrandPulseStore` for offline multi-command CLI runs and hermetic tests.
  - `postgres/` — Modular PostgreSQL `BrandPulseStore` (`dsn.py`, `catalog.py`, `runs.py`, `receipts.py`, `store.py`) using `brandpulse` schema (ADK sessions isolated in `adk` schema).
  - `net_guard.py` — DNS-pinned `PinnedSafeNetworkBackend` (`httpcore.AsyncNetworkBackend`), strict public-IP unwrapping, port-443, `follow_redirects=False`, and 1 MiB streaming/decompressed caps.
  - `research_tools.py` — Timeout-bounded web/forum/scientific fetchers + sanitizer.
  - `publishers.py` — Inline/confined Markdown & JSON (`EXPORT_ROOT` + `O_NOFOLLOW`) and HMAC-SHA256 Webhook publishers.
- `src/brandpulse/observability/` — `telemetry.py` (OpenTelemetry traces, correlated JSON logs with secret redaction, OTel metrics).
- `src/brandpulse/workflows/` — 2-stage Google ADK 2.0 graph workflows (`brief_graph.py`, `generation_graph.py`).
- `src/brandpulse/services/` — `campaign_service.py` (CAS transitions, leases, `brand:{brand_id}` session isolation, live compliance kill-switch).
- `src/brandpulse/api/` — Thin FastAPI HTTP service (`/v1/...`, fail-closed non-loopback auth).
- `src/brandpulse/cli/` — Thin `brandpulse` CLI (offline SQLite or `--api-url`).
- `migrations/001_init.sql` — PostgreSQL schema (`brandpulse` + `adk` schemas, no `pgvector` in v1).
- `tests/` — `unit/`, `integration/` (ephemeral real PostgreSQL), and `e2e/` suites plus architecture guards.
- `docs/` — Tier 3 design spec + contracts companion (`docs/designs/`), compiled plan/scorecard (`docs/plans/`), and ADRs (`docs/adr/`).
