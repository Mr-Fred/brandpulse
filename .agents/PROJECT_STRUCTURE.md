# BrandPulse — Project Structure

On-demand architecture and directory map (not loaded into `always_on` context).

## Planned Layout (v1)
- `pyproject.toml` — `uv`-managed Python 3.11+ package config (`brandpulse`), runtime/dev deps, `ruff`, `mypy`, and `pytest` configuration.
- `src/brandpulse/core/` — Pure functional domain core (zero I/O, network, or DB imports):
  - `models.py` — `RunStatus`, `BrandProfile`, `Product`, `CampaignRun`, `ContentRequest`, `CampaignBundle`, `SourceSnippet`, `PublishReceipt`.
  - `ports.py` — Cohesive `BrandPulseStore`, `KnowledgeRetriever`, `PublisherAdapter`, and `ResearchProvider` protocols.
  - `verticals.py` — `VerticalPack` schema and built-in packs (`general_ecommerce`, `streetwear`).
  - `compliance.py` — Deterministic NFKC-normalized banned-claim, citation, and product-fact validator.
- `src/brandpulse/adapters/` — Imperative shell adapters:
  - `memory_store.py` — In-memory/JSON `BrandPulseStore` with atomic CAS for hermetic tests and offline CLI runs.
  - `postgres_store.py` — PostgreSQL (`JSONB` + optional `pgvector`) `BrandPulseStore` (Cloud SQL -> drop-in AlloyDB AI).
  - `mcp_toolbox.py` — MCP Toolbox for Databases read-only agent search integration (`toolbox/tools.yaml`).
  - `research_tools.py` — Google Search grounding, scientific literature, and forum research tool wrappers.
  - `publishers.py` — Markdown, JSON, and SSRF-hardened Webhook publishers.
- `src/brandpulse/workflows/` — 2-stage Google ADK 2.0 graph workflows (`nodes.py`, `graphs.py`).
- `src/brandpulse/services/` — Application orchestration (`campaign_service.py`) combining ADK `Runner`, `SessionService`, and `VertexAiMemoryBankService`.
- `src/brandpulse/api/` — Thin FastAPI HTTP service (`/v1/...`).
- `src/brandpulse/cli/` — Thin CLI (`brandpulse`).
- `migrations/` — PostgreSQL SQL migrations (`001_init.sql`).
- `toolbox/` — MCP Toolbox for Databases tool definitions (`tools.yaml`).
- `tests/` — Paired `unit/` and `e2e/` hermetic pytest suites.
- `docs/` — Tier 3 design specs (`docs/designs/`), compiled plans/scorecards (`docs/plans/`), and ADRs (`docs/adr/`).
