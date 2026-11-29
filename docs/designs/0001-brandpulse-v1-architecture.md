---
tier: full
title: BrandPulse v1 — Multi-Vertical E-Commerce Content Engine
---
# BrandPulse v1 — Multi-Vertical E-Commerce Content Engine

## Context & Goals

The archived `SneakAiApp` prototype (~320 LOC) couples Streamlit UI state, import-time MongoDB connections, hardcoded sneaker attributes, and a single deprecated `gemini-pro` LangChain prompt, making multi-vertical reuse, headless automation, and hermetic testing impossible.
BrandPulse replaces it with a headless Python service, FastAPI HTTP API, and CLI built on Google ADK 2.0 graph workflows and PostgreSQL, supporting arbitrary e-commerce categories through declarative `VerticalPack` configurations.
Full DTO definitions, PostgreSQL DDL, HTTP routes, CLI commands, and OpenTelemetry schemas live in [0001-contracts-and-schema.md](0001-contracts-and-schema.md).

- **Goals:**
  - Separate pure domain validation and compliance (`src/brandpulse/core/`) from I/O adapters, ADK 2.0 graphs, and transport entrypoints.
  - Execute a crash-recoverable **2-stage ADK 2.0 graph pipeline**: Stage 1 (`build_brief_workflow`) runs deterministic research fetch + sanitization followed by a tool-less brief agent (`AWAITING_APPROVAL`); Stage 2 (`build_generation_workflow`) runs dynamic channel-subset fan-out (`blog`, `social`, `product_copy`), join, deterministic compliance gating, and a bounded critic revision loop (`max_revisions = 2`).
  - Persist brands, products, campaign runs, idempotency records, and two-phase publish receipts in PostgreSQL (`brandpulse` schema, `JSONB` attributes; AlloyDB AI compatible via standard PostgreSQL wire protocol) with ADK `DatabaseSessionService` isolated in the `adk` schema, plus a stdlib SQLite store for offline multi-command CLI runs.
  - Instrument every stage with OpenTelemetry traces, correlated structured JSON logs, and token/latency/compliance metrics.
- **Non-Goals (Deferred to Phase 2+):**
  - `pgvector` embeddings, MCP Toolbox sidecar, Vertex AI Search PDF ingestion, and `VertexAiMemoryBankService` (deferred behind `KnowledgeRetriever` and ADK `BaseMemoryService` seams until ingestion ships).
  - Live social/CMS OAuth publishers (Shopify, X, LinkedIn, Instagram), BigQuery attribution, web UI, and multi-tenant SSO/billing.

## Architecture & Interfaces

FastAPI and CLI entrypoints delegate to `CampaignService`, which enforces atomic CAS transitions with lease recovery, freezes brand/product/pack snapshots at run start, binds ADK sessions to `user_id = f"brand:{brand_id}"`, and runs Stage 1 and Stage 2 ADK 2.0 graphs.

```mermaid
flowchart LR
  Entry[FastAPI / CLI] --> Svc[CampaignService]
  Svc --> Store[BrandPulseStore]
  Svc --> S1[Stage 1: Fetch -> Sanitize -> Brief]
  S1 --> Gate[AWAITING_APPROVAL / REVISING_BRIEF]
  Gate --> S2[Stage 2: Dynamic Channel Router]
  S2 --> Writers[Requested Writers: Blog / Social / Copy]
  Writers --> Comp[Join & Deterministic Compliance]
  Comp -->|pass| Critic[Brand Critic]
  Critic -->|revise failing <= 2| S2
  Critic -->|approved| Done[COMPLETED -> Publish]
  Comp -->|cap hit| Fail[FAILED_COMPLIANCE]
```

### State Machine & Core Contracts (`src/brandpulse/core/models.py`)

```python
class RunStatus(str, Enum):
    PENDING = "pending"
    AWAITING_APPROVAL = "awaiting_approval"
    REVISING_BRIEF = "revising_brief"
    GENERATING = "generating"
    COMPLETED = "completed"
    FAILED_COMPLIANCE = "failed_compliance"
    FAILED = "failed"
class BrandProfile(BaseModel):
    brand_id: str
    name: str
    vertical: str
    tone_voice: str
    target_audience: str
    banned_claims: tuple[str, ...] = ()
class Product(BaseModel):
    sku: str
    brand_id: str
    title: str
    description: str
    category: str
    price: Decimal
    currency: str = "USD"
    attributes: dict[str, Any] = Field(default_factory=dict)
```

### Ports (`src/brandpulse/core/ports.py`)

```python
class BrandPulseStore(Protocol):
    async def get_brand(self, brand_id: str) -> BrandProfile | None: ...
    async def upsert_brand(self, brand: BrandProfile) -> BrandProfile: ...
    async def get_product(self, brand_id: str, sku: str) -> Product | None: ...
    async def upsert_product(self, product: Product) -> Product: ...
    async def create_run(self, run: CampaignRun, idempotency_key: str, digest: str) -> CampaignRun: ...
    async def get_run(self, run_id: str) -> CampaignRun | None: ...
    async def transition_run(self, run_id: str, expected_version: int, updated: CampaignRun) -> CampaignRun: ...
    async def reclaim_stale_runs(self, now: datetime) -> list[str]: ...
    async def reserve_receipt(self, run_id: str, key: str, digest: str, target_id: str) -> PublishReceipt: ...
    async def finalize_receipt(self, receipt_id: str, status: PublishStatus, detail: str) -> PublishReceipt: ...

class KnowledgeRetriever(Protocol):
    async def retrieve(self, brand_id: str, query: str, top_k: int = 5) -> list[SourceSnippet]: ...

class PublisherAdapter(Protocol):
    async def publish(self, bundle: CampaignBundle, target: PublishTarget, idempotency_key: str) -> PublishReceipt: ...
```

### Compliance, ADK 2.0 Graphs & Service (`core/compliance.py`, `workflows/`, `services/campaign_service.py`)

```python
def evaluate_compliance(
    bundle: CampaignBundle, brand: BrandProfile, pack: VerticalPack,
    *, allow_empty_citations: bool = False, verified_urls: frozenset[str] = frozenset(),
) -> ComplianceReport: ...

def build_brief_workflow(deps: WorkflowDependencies) -> Workflow: ...
def build_generation_workflow(deps: WorkflowDependencies) -> Workflow: ...

class CampaignService:
    async def start_campaign(self, request: ContentRequest, session_id: str, idempotency_key: str) -> CampaignRun: ...
    async def revise_brief(self, run_id: str, feedback: str, expected_version: int, idempotency_key: str) -> CampaignRun: ...
    async def approve_brief(self, run_id: str, expected_version: int, idempotency_key: str) -> CampaignRun: ...
    async def publish_run(self, run_id: str, target_id: str, idempotency_key: str) -> PublishReceipt: ...
    async def recover_stale_runs(self) -> list[str]: ...
```

## Alternatives Considered

- **Single suspended ADK HITL graph:** Rejected because persisting live graph checkpoints across crashes complicates recovery; two persisted ADK graphs coordinated by CAS transitions and leases survive restarts cleanly.
- **MCP Toolbox sidecar + `pgvector` in v1:** Deferred to Phase 2 because Stage 1 loads brand/product records deterministically before LLM execution and v1 writes zero embeddings; removing both cuts sidecar sprawl and avoids `CREATE EXTENSION vector` failures on standard PostgreSQL.
- **Mocked-SQL unit tests for `PostgresStore`:** Rejected because regex SQL checks cannot verify `READ COMMITTED` CAS races, `23505` unique constraints, or JSONB `Decimal` serialization; Slice 4 tests against real ephemeral PostgreSQL.
- **`InMemoryStore` for multi-command CLI runs:** Rejected because separate CLI invocations lose in-memory state; stdlib `sqlite_store.py` (or `--api-url`) preserves state offline without requiring Docker.

## PR Sizing Matrix

| Slice | Layer | Files / Scope | Verification Command | Est. LOC |
| :--- | :--- | :--- | :--- | ---: |
| Slice 1 | Core | `pyproject.toml`, `src/brandpulse/core/models.py`, `src/brandpulse/core/ports.py`, `tests/unit/test_models.py` | `uv run pytest -q tests/unit/test_models.py && uv run ruff check src tests` | 290 |
| Slice 2 | Core | `src/brandpulse/core/verticals.py`, `src/brandpulse/core/compliance.py`, `tests/unit/test_compliance.py` | `uv run pytest -q tests/unit/test_compliance.py && uv run mypy --strict src` | 280 |
| Slice 3 | Adapter | `src/brandpulse/adapters/sqlite_store.py`, `tests/unit/test_sqlite_store.py` | `uv run pytest -q tests/unit/test_sqlite_store.py && uv run ruff check src tests` | 260 |
| Slice 4 | Adapter | `src/brandpulse/adapters/postgres/catalog.py`, `runs.py`, `receipts.py`, `store.py`, `dsn.py`, `migrations/001_init.sql`, `tests/integration/test_postgres_store.py` | `uv run pytest -q tests/integration/test_postgres_store.py && uv run mypy --strict src` | 350 |
| Slice 5 | Adapter | `src/brandpulse/adapters/net_guard.py`, `src/brandpulse/adapters/research_tools.py`, `tests/unit/test_net_and_research.py` | `uv run pytest -q tests/unit/test_net_and_research.py && uv run ruff check src tests` | 310 |
| Slice 6 | Observability | `src/brandpulse/observability/telemetry.py`, `tests/unit/test_telemetry.py` | `uv run pytest -q tests/unit/test_telemetry.py && uv run mypy --strict src` | 210 |
| Slice 7 | Workflow | `src/brandpulse/workflows/brief_graph.py`, `src/brandpulse/workflows/generation_graph.py`, `tests/unit/test_workflow_graphs.py` | `uv run pytest -q tests/unit/test_workflow_graphs.py && uv run ruff check src tests` | 340 |
| Slice 8 | Adapter | `src/brandpulse/adapters/publishers.py`, `tests/unit/test_publishers.py` | `uv run pytest -q tests/unit/test_publishers.py && uv run mypy --strict src` | 250 |
| Slice 9 | Service | `src/brandpulse/services/campaign_service.py`, `tests/unit/test_campaign_service.py` | `uv run pytest -q tests/unit/test_campaign_service.py && uv run ruff check src tests` | 300 |
| Slice 10 | Entrypoint | `src/brandpulse/api/app.py`, `tests/e2e/test_api.py` | `uv run pytest -q tests/e2e/test_api.py && uv run mypy --strict src` | 260 |
| Slice 11 | Entrypoint | `src/brandpulse/cli/main.py`, `tests/e2e/test_cli.py`, `tests/unit/test_architecture_guards.py` | `uv run pytest -q && uv run ruff check src tests && uv run mypy --strict src` | 250 |

## Verification Plan

- Pin `harness-builder==1.0.0` in `pyproject.toml` dev dependencies so `uv run hb check --strict .` and `uv run hb drift --mode strict` run identically in CI and local environments without ambient `$PATH` assumptions.
- Run all unit/workflow/E2E tests with `GOOGLE_API_KEY=""` via injectable `FakeLlm` (`BaseLlm`), `InMemorySessionService`, `SqliteStore`, and `httpx.MockTransport`; run Slice 4 against a real ephemeral PostgreSQL instance (`testcontainers` or CI Postgres service) with `brandpulse` and `adk` schemas separated.
- Configure `mypy --strict src` with explicit `[[tool.mypy.overrides]]` limited strictly to `module = ["google.adk.*"]` (`ignore_missing_imports = true`), and enforce `src/brandpulse/core/` import purity and `<= 250` logical LOC/module in `tests/unit/test_architecture_guards.py`.

## Risks, Security & Rollback

- **Crash Recovery & Concurrency:** Every mutating transition (`start_campaign`, `revise_brief`, `approve_brief`, `publish_run`) requires atomic CAS (`expected_version`) plus `(scope, idempotency_key, request_digest)` checks (`409` on digest mismatch). In-flight states (`PENDING`, `REVISING_BRIEF`, `GENERATING`) carry `lease_owner` and `lease_expires_at` (default 180s); `recover_stale_runs` reclaims expired leases (`REVISING_BRIEF -> AWAITING_APPROVAL`; `PENDING`/`GENERATING -> FAILED`).
- **DNS-Pinned SSRF & Path Confinement:** `PinnedSafeNetworkBackend` (`httpcore.AsyncNetworkBackend`) resolves DNS once inside `connect_tcp`, unwraps `ipv4_mapped`, `sixtofour`, `teredo`, and NAT64 `64:ff9b::/96` embedded IPv4s, rejects any address failing `ip.is_global and not (ip.is_private or ip.is_loopback or ip.is_link_local or ip.is_multicast or ip.is_reserved or ip.is_unspecified)`, restricts port `443` and `follow_redirects=False`, and enforces 1 MiB streaming + decompressed caps. Webhook URLs/secrets come only from server-configured `target_id` entries (HMAC-SHA256 signed + `Idempotency-Key`). Local Markdown/JSON exports write only under `EXPORT_ROOT` via server-generated filenames and `O_NOFOLLOW` (HTTP API returns inline payloads by default).
- **Tenant Isolation, Auth & Prompt Boundaries:** ADK sessions bind `user_id = f"brand:{brand_id}"` and reject cross-brand `session_id` reuse (`403`). Stage 1 separates deterministic fetch+sanitize from a tool-less brief agent; Writer and Critic agents hold zero tools. FastAPI fails closed on startup if `host not in {"127.0.0.1", "::1", "localhost"}` without `BRANDPULSE_API_KEY`. Secrets use `SecretStr` and are scrubbed from OTel logs and receipts.
- **Compliance & Regression Safety:** `Product.price` rejects `NaN`, `Infinity`, `<= 0`, and `> 2` decimal places. Banned-claim matching strips zero-width/soft-hyphen/combining characters, normalizes NFKC, collapses internal splitters, and matches Unicode word boundaries. Critic polishes only failing channels and never replaces a previously compliant asset with a non-compliant revision; exhausting `max_revisions = 2` without a compliant bundle transitions to `FAILED_COMPLIANCE`. When research is disabled or degraded, minimum citations drop to 0 while **any hallucinated/unfetched URL still fails closed**. `publish_run` re-evaluates *current* `BrandProfile.banned_claims` (legal kill-switch, transitioning to `FAILED_COMPLIANCE` on late violation) against immutable versioned `VerticalPack` constants.
- **Rollback Strategy:** Each slice is additive behind typed protocols; reverting a slice leaves prior schemas intact, and `SneakAiApp` remains untouched as the v0 archive.

## Acceptance Rubric

| ID | Description | Verification Command | Expected Result |
| :--- | :--- | :--- | :--- |
| AC-1 | Core DTOs reject `Decimal("NaN")`, `Decimal("Infinity")`, `price <= 0`, bad ISO currency, empty channels, blank IDs, and oversized text fields | `uv run pytest -q tests/unit/test_models.py` | Exit 0 with all boundary and sanitization tests passing |
| AC-2 | Compliance strips zero-width/diacritic obfuscation, enforces word boundaries (`cure` != `secure`), ignores shipping thresholds, blocks hallucinated URLs even when research is off, and fails fast on unknown verticals | `uv run pytest -q tests/unit/test_compliance.py` | Exit 0 with deterministic violation codes and clean pass (`violations == ()`) |
| AC-3 | SqliteStore persists multi-process runs, enforces CAS version conflicts, digest-checked idempotency, stale-lease reclamation, and two-phase publish receipts | `uv run pytest -q tests/unit/test_sqlite_store.py` | Exit 0 with persistence, CAS, lease, and receipt tests green |
| AC-4 | PostgresStore passes real PostgreSQL tests (`migrations/001_init.sql`, `brandpulse`/`adk` schema separation, DSN translator, concurrent CAS race, `23505` idempotency, `Decimal` JSONB round-trip) | `uv run pytest -q tests/integration/test_postgres_store.py` | Exit 0 against ephemeral Postgres container with zero mocked SQL |
| AC-5 | `PinnedSafeNetworkBackend` blocks DNS rebinding, redirects, non-443 ports, `224.0.0.1`, `64:ff9b::169.254.169.254`, `169.254.169.254`, `::1`, RFC1918, and gzip bombs; research tools honor timeouts | `uv run pytest -q tests/unit/test_net_and_research.py` | Exit 0 with all SSRF, streaming-cap, and timeout tests green |
| AC-6 | Telemetry emits OTel spans, correlated JSON logs (`run_id`, `brand_id`, `session_id`, `trace_id`), metrics, and redacts `SecretStr` fields | `uv run pytest -q tests/unit/test_telemetry.py` | Exit 0 with OTel in-memory exporter assertions passing |
| AC-7 | Stage 1 & Stage 2 ADK 2.0 graphs execute dynamic channel subsets, skip disabled research, preserve last-known-compliant drafts, and cap stubborn critics at `revision_count == 2` (`FAILED_COMPLIANCE`) with `FakeLlm` | `uv run pytest -q tests/unit/test_workflow_graphs.py` | Exit 0 with `GOOGLE_API_KEY=""` and zero outbound sockets |
| AC-8 | Publishers enforce `EXPORT_ROOT` + `O_NOFOLLOW` confinement, HMAC-SHA256 webhook signing, and two-phase receipt transitions; `CampaignService` enforces cross-brand session isolation (`403`) and live legal re-check | `uv run pytest -q tests/unit/test_publishers.py tests/unit/test_campaign_service.py` | Exit 0 with path-traversal, webhook, tenant, and CAS tests green |
| AC-9 | FastAPI fails closed on non-loopback without API key, serves `/v1` E2E; CLI runs multi-command offline via SQLite; `core/` is pure; modules `<= 250` LOC; lint, strict mypy, `uv run hb check --strict .`, and `uv run hb drift --mode strict` pass | `uv run pytest -q && uv run ruff check src tests && uv run mypy --strict src && uv run hb check --strict . && uv run hb drift --mode strict docs/designs/0001-brandpulse-v1-architecture.md src/brandpulse` | Exit 0 across all tests, static analysis, harness check, and strict drift |
