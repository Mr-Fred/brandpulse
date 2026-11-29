---
tier: full
title: BrandPulse v1 — Multi-Vertical E-Commerce Content Engine
---
# BrandPulse v1 — Multi-Vertical E-Commerce Content Engine

## Context & Goals

BrandPulse is a headless Python service, HTTP API, and CLI for multi-vertical e-commerce marketing content generation, replacing the SneakAiApp Streamlit prototype with Google ADK 2.0 graph workflows and Google's Agentic Data Cloud.
Any e-commerce business configures a declarative `BrandProfile`, canonical `Product` records with vertical-specific attributes, and a registered `VerticalPack` defining research sources, compliance rules, and rubrics.
Deterministic Python nodes handle data loading, schema validation, NFKC-normalized compliance gating, and channel routing, while typed Gemini `Agent` nodes execute research synthesis, campaign brief ideation, parallel multi-channel writing, and brand-voice critique.

- **Goals:**
  - Support multiple e-commerce verticals via one pure core engine (`BrandProfile`, `Product`, `CampaignRun`, `ContentAsset`) and static declarative `VerticalPack` registries (`general_ecommerce`, `streetwear` in v1).
  - Run a restart-safe **2-stage ADK 2.0 graph pipeline**: Stage 1 (`build_brief_workflow`) performs conditional parallel research and generates a campaign brief persisted as `AWAITING_APPROVAL`; Stage 2 (`build_generation_workflow`) runs parallel channel fan-out (`blog`, `social`, `product_copy`), join, fail-closed compliance checks, and a bounded critic revision loop (`max_revisions = 2`).
  - Back operational state (`brands`, `products`, `campaign_runs`, `publish_receipts`) with PostgreSQL (`JSONB` + optional `pgvector` embeddings for drop-in AlloyDB AI upgrade), expose read-only agent search tools via MCP Toolbox (`toolbox/tools.yaml`), and wire ADK `SessionService` + `MemoryService` (`InMemory` offline; `DatabaseSessionService` / `VertexAiMemoryBankService` via env config).
  - Expose identical capabilities via FastAPI (`/v1/...`, loopback-bound by default) and the `brandpulse` CLI, with `PublisherAdapter` (Markdown, JSON, SSRF-hardened Webhook) and a `KnowledgeRetriever` seam for Phase 2 Vertex AI Search.
- **Non-Goals (Phase 2+):**
  - Live OAuth social/CMS publishers (Shopify, X, LinkedIn, Instagram).
  - Vertex AI Search PDF ingestion pipeline and BigQuery attribution loop.
  - Web frontend UI or multi-tenant SSO/billing.

## Architecture & Interfaces

Requests flow through thin FastAPI or CLI entrypoints into `CampaignService`, which enforces atomic CAS state transitions (`version` + `RunStatus`), snapshots brand/product/pack state at run start, and invokes ADK 2.0 `Workflow` graphs with zero I/O inside `src/brandpulse/core/`.

```mermaid
flowchart LR
  Entry[FastAPI / CLI] --> Svc[CampaignService]
  Svc --> Store[BrandPulseStore]
  Svc --> BriefG[Stage 1: Brief & Research Graph]
  BriefG --> Gate[AWAITING_APPROVAL / Feedback]
  Gate --> GenG[Stage 2: Channel Fan-Out Graph]
  GenG --> Blog[Blog Agent]
  GenG --> Social[Social Agent]
  GenG --> Copy[PDP Copy Agent]
  Blog --> Comp[Join & Fail-Closed Compliance]
  Social --> Comp
  Copy --> Comp
  Comp --> Pub[Publish / Export Adapters]
```

### Core Domain Contracts (`src/brandpulse/core/models.py`)

```python
class RunStatus(str, Enum):
    PENDING = "pending"
    AWAITING_APPROVAL = "awaiting_approval"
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
    attributes: dict[str, Any] = Field(default_factory=dict)
```

### Requests, Runs & Cohesive Ports (`src/brandpulse/core/models.py`, `src/brandpulse/core/ports.py`)

```python
class ContentRequest(BaseModel):
    brand_id: str
    sku: str
    channels: tuple[Channel, ...]
    campaign_goal: str
    include_research: bool = True
    require_brief_approval: bool = True

class BrandPulseStore(Protocol):
    async def get_brand(self, brand_id: str) -> BrandProfile | None: ...
    async def upsert_brand(self, brand: BrandProfile) -> BrandProfile: ...
    async def get_product(self, brand_id: str, sku: str) -> Product | None: ...
    async def upsert_product(self, product: Product) -> Product: ...
    async def create_run(self, run: CampaignRun) -> CampaignRun: ...
    async def get_run(self, run_id: str) -> CampaignRun | None: ...
    async def transition_run(self, run_id: str, expected_version: int, updated: CampaignRun) -> CampaignRun: ...

class KnowledgeRetriever(Protocol):
    async def retrieve(self, brand_id: str, query: str, top_k: int = 5) -> list[SourceSnippet]: ...

class PublisherAdapter(Protocol):
    async def publish(self, bundle: CampaignBundle, target: PublishTarget) -> PublishReceipt: ...
```

### Pure Compliance, ADK 2.0 Graphs & Service (`core/compliance.py`, `workflows/graphs.py`, `services/campaign_service.py`)

```python
def evaluate_compliance(bundle: CampaignBundle, brand: BrandProfile, pack: VerticalPack) -> ComplianceReport:
    """Run NFKC-normalized banned-claim, citation, and product-fact checks."""

def build_brief_workflow(deps: WorkflowDependencies) -> Workflow:
    """Stage 1 ADK 2.0 graph: load snapshot -> conditional research -> campaign brief."""

def build_generation_workflow(deps: WorkflowDependencies) -> Workflow:
    """Stage 2 ADK 2.0 graph: channel fan-out -> join -> fail-closed compliance -> bounded critic."""

class CampaignService:
    async def start_campaign(self, request: ContentRequest, session_id: str) -> CampaignRun: ...
    async def revise_brief(self, run_id: str, feedback: str) -> CampaignRun: ...
    async def approve_brief(self, run_id: str, idempotency_key: str) -> CampaignRun: ...
    async def publish_run(self, run_id: str, target: PublishTarget, idempotency_key: str) -> PublishReceipt: ...
```

## Alternatives Considered

- **Single suspended ADK HITL graph across restarts:** Rejected after design review because persisting live graph checkpoints across server restarts adds brittle serialization state; splitting into `build_brief_workflow` and `build_generation_workflow` backed by `BrandPulseStore` CAS transitions gives deterministic restart safety and clean `revise_brief` vs `approve_brief` semantics.
- **Separate repositories per e-commerce category:** Rejected because ~85% of the platform is shared; static declarative `VerticalPack` plugins capture vertical rules and research routing without multi-repo drift.
- **Keep MongoDB or provision AlloyDB AI / Vertex AI Search on day 1:** Rejected because MongoDB lacks relational CAS guarantees for run/publish lifecycles, while AlloyDB AI adds high fixed day-1 cluster cost; PostgreSQL (`JSONB` + `pgvector` schema) + MCP Toolbox read-only search preserves a drop-in AlloyDB AI upgrade path.
- **Fragmented 2-method repository protocols:** Consolidated into one cohesive `BrandPulseStore` covering brands, products, and runs so atomic CAS transitions and snapshots stay consistent.

## PR Sizing Matrix

| Slice | Layer | Files / Scope | Verification Command | Est. LOC |
| :--- | :--- | :--- | :--- | ---: |
| Slice 1 | Core | `pyproject.toml`, `src/brandpulse/core/models.py`, `src/brandpulse/core/ports.py`, `tests/unit/test_models.py` | `uv run pytest -q tests/unit/test_models.py && uv run ruff check src tests` | 250 |
| Slice 2 | Core | `src/brandpulse/core/verticals.py`, `src/brandpulse/core/compliance.py`, `tests/unit/test_compliance.py` | `uv run pytest -q tests/unit/test_compliance.py && uv run mypy --strict src` | 240 |
| Slice 3 | Adapter | `src/brandpulse/adapters/memory_store.py`, `tests/unit/test_memory_store.py` | `uv run pytest -q tests/unit/test_memory_store.py && uv run ruff check src tests` | 210 |
| Slice 4 | Adapter | `src/brandpulse/adapters/postgres_store.py`, `migrations/001_init.sql`, `tests/unit/test_postgres_store.py` | `uv run pytest -q tests/unit/test_postgres_store.py && uv run mypy --strict src` | 260 |
| Slice 5 | Adapter | `src/brandpulse/adapters/mcp_toolbox.py`, `src/brandpulse/adapters/research_tools.py`, `toolbox/tools.yaml`, `tests/unit/test_research_tools.py` | `uv run pytest -q tests/unit/test_research_tools.py && uv run ruff check src tests` | 260 |
| Slice 6 | Workflow | `src/brandpulse/workflows/nodes.py`, `src/brandpulse/workflows/graphs.py`, `tests/unit/test_workflow_graphs.py` | `uv run pytest -q tests/unit/test_workflow_graphs.py && uv run mypy --strict src` | 290 |
| Slice 7 | Service | `src/brandpulse/services/campaign_service.py`, `src/brandpulse/adapters/publishers.py`, `tests/unit/test_campaign_service.py` | `uv run pytest -q tests/unit/test_campaign_service.py && uv run ruff check src tests` | 280 |
| Slice 8 | Entrypoint | `src/brandpulse/api/app.py`, `tests/e2e/test_api.py` | `uv run pytest -q tests/e2e/test_api.py && uv run mypy --strict src` | 230 |
| Slice 9 | Entrypoint | `src/brandpulse/cli/main.py`, `tests/e2e/test_cli.py`, `tests/unit/test_architecture_guards.py` | `uv run pytest -q && uv run ruff check src tests && uv run mypy --strict src` | 230 |

## Verification Plan

- All unit and E2E tests run hermetically with `GOOGLE_API_KEY=""` and outbound sockets blocked by injecting `FakeLlm` (`BaseLlm`), `InMemorySessionService`, `InMemoryMemoryService`, `InMemoryStore`, and `httpx.MockTransport` inside `WorkflowDependencies`.
- `postgres_store.py` unit tests verify parameterized SQL generation, CAS `WHERE version = $N` guards, and `001_init.sql` DDL validity offline; real PostgreSQL parity runs under opt-in `pytest -m integration`.
- Enforce hexagonal boundaries and module size via `tests/unit/test_architecture_guards.py` (verifying `src/brandpulse/core/` imports zero I/O, DB, HTTP, or ADK modules, and every source module stays `<= 250` logical LOC).
- Before shipping, run `uv run pytest -q`, `uv run ruff check src tests`, `uv run mypy --strict src` (with scoped ignore for untyped third-party `google.adk.*` stubs if needed), `hb check --strict .`, and `hb drift --mode strict docs/designs/0001-brandpulse-v1-architecture.md src/brandpulse`, followed by a fresh-context `zero-trust-verifier` diff audit.

## Risks, Security & Rollback

- **Fail-Closed Compliance & Snapshot Integrity:** `CampaignRun` freezes `brand_snapshot`, `product_snapshot`, and `vertical_pack_version` at creation. Unknown `BrandProfile.vertical` fails fast (no silent fallback). `evaluate_compliance` runs after every critic revision and again inside `publish_run`; exhausting `max_revisions = 2` transitions to `FAILED_COMPLIANCE` and blocks publishing. When `include_research=False` or providers time out, `degraded_sources` is recorded and citation checks relax cleanly without fabricating sources.
- **Concurrency & Idempotency:** `approve_brief`, `revise_brief`, and `publish_run` require atomic CAS (`expected_version` + `RunStatus`) and deduplicate retries via `(run_id, idempotency_key)` to prevent double LLM fan-out or duplicate webhooks.
- **SSRF & Research Fetcher Hardening:** Webhook publishing and URL fetchers enforce HTTPS-only, disable HTTP redirects (`follow_redirects=False`), resolve DNS and reject any IP where `not ip.is_global` (covering loopback, RFC1918, IPv6 `::1`/`fe80::/10`/`fc00::/7`/`::ffff:169.254.169.254`, CGNAT `100.64.0.0/10`, and cloud metadata `169.254.169.254`), cap response size, and forbid API overrides of SSRF checks.
- **Prompt Injection & Tenant Isolation:** Writer and Critic agents receive zero mutating or outbound-network tools. `brand_id` is bound server-side in `toolbox/tools.yaml` read-only parameterized queries with hard row limits. Input `attributes`, snippets, and feedback enforce strict size/depth caps, and secrets (`DATABASE_URL`, `GOOGLE_API_KEY`, webhook secrets) use `SecretStr` with log/receipt redaction. FastAPI binds `127.0.0.1` by default.
- **Rollback Strategy:** Every slice is additive behind protocols; any adapter or workflow stage can be reverted independently without schema loss, and `SneakAiApp` remains intact as the archived v0 prototype.

## Acceptance Rubric

| ID | Description | Verification Command | Expected Result |
| :--- | :--- | :--- | :--- |
| AC-1 | Core DTOs reject `price <= 0`, empty `channels`, blank IDs, and deduplicate requested channels cleanly | `uv run pytest -q tests/unit/test_models.py` | Exit 0 with all boundary validation tests passing |
| AC-2 | VerticalPack fails fast on unknown verticals and NFKC compliance evaluator flags banned claims, price mismatches, and clean passes (`violations == ()`) | `uv run pytest -q tests/unit/test_compliance.py` | Exit 0 with deterministic violation code and clean-pass assertions |
| AC-3 | InMemoryStore enforces CAS version conflicts and idempotency keys across brand, product, and run lifecycles | `uv run pytest -q tests/unit/test_memory_store.py` | Exit 0 with CAS conflict and lifecycle tests passing |
| AC-4 | PostgresStore builds parameterized SQL with CAS guards and `migrations/001_init.sql` parses cleanly with schema_version and JSONB/pgvector tables | `uv run pytest -q tests/unit/test_postgres_store.py` | Exit 0 with parameterized SQL and DDL validation green |
| AC-5 | Research tools enforce timeouts (`<= 30s`) via `httpx.MockTransport`, degrade gracefully, and `toolbox/tools.yaml` validates read-only parameterized queries | `uv run pytest -q tests/unit/test_research_tools.py` | Exit 0 with timeout, citation, and toolbox schema tests green |
| AC-6 | 2-stage ADK 2.0 graphs skip research when disabled, pause at `AWAITING_APPROVAL`, fan out channels in parallel, and halt stubborn critics at `revision_count == 2` with `FAILED_COMPLIANCE` using `FakeLlm` offline | `uv run pytest -q tests/unit/test_workflow_graphs.py` | Exit 0 with zero network calls and all graph invariants verified |
| AC-7 | CampaignService enforces snapshots, `revise_brief`/`approve_brief` CAS, compliance re-check before publish, and SSRF rejection of `http://`, `localhost`, `::1`, RFC1918, `169.254.169.254`, and private DNS targets | `uv run pytest -q tests/unit/test_campaign_service.py` | Exit 0 with service CAS and SSRF blocking assertions green |
| AC-8 | FastAPI `/v1` routes bind loopback by default, redact secrets in responses, and complete start -> revise -> approve -> publish E2E | `uv run pytest -q tests/e2e/test_api.py` | Exit 0 with all HTTP E2E flows passing |
| AC-9 | `brandpulse` CLI runs E2E, `core/` has zero I/O/ADK imports, all modules are `<= 250` LOC, and strict lint, mypy, harness, and drift checks pass | `uv run pytest -q && uv run ruff check src tests && uv run mypy --strict src && hb check --strict . && hb drift --mode strict docs/designs/0001-brandpulse-v1-architecture.md src/brandpulse` | Exit 0 across full test suite, static checks, and strict drift |
