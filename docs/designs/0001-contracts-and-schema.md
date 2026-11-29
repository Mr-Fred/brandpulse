# BrandPulse v1 — Detailed Contracts, DDL, API, CLI & Observability

Deep-dive contract companion to [0001-brandpulse-v1-architecture.md](0001-brandpulse-v1-architecture.md).

## 1. Complete Domain DTOs (`src/brandpulse/core/models.py`)

- `Channel(str, Enum)`: `BLOG = "blog"`, `SOCIAL = "social"`, `PRODUCT_COPY = "product_copy"`.
- `PublishStatus(str, Enum)`: `PENDING = "pending"`, `SUCCEEDED = "succeeded"`, `FAILED = "failed"`.
- `SourceSnippet`: `source_id: str`, `provider: Literal["web", "forum", "scientific"]`, `title: str`, `url: str`, `excerpt: str` (`<= 1,000` chars), `retrieved_at: datetime`.
- `CampaignBrief`: `angle: str`, `key_points: tuple[str, ...]`, `target_keywords: tuple[str, ...]`, `citations: tuple[SourceSnippet, ...]`, `degraded_sources: tuple[str, ...]`, `revision: int`.
- `ContentAsset`: `channel: Channel`, `title: str`, `body: str`, `hashtags: tuple[str, ...]`, `cited_urls: tuple[str, ...]`.
- `CampaignBundle`: `run_id: str`, `assets: tuple[ContentAsset, ...]`, `revision_count: int`.
- `ComplianceViolation`: `code: Literal["BANNED_CLAIM", "PRICE_MISMATCH", "UNVERIFIED_URL", "MISSING_CITATION"]`, `channel: Channel`, `detail: str`, `span: str`.
- `ComplianceReport`: `passed: bool`, `violations: tuple[ComplianceViolation, ...]`, `checked_against_pack: str`.
- `VerticalPack`: `vertical: str`, `version: str` (immutable semver e.g. `"1.0"`), `allowed_providers: tuple[str, ...]`, `extra_banned_claims: tuple[str, ...]`, `min_citations_when_researched: int`, `required_attributes: tuple[str, ...]`.
- `CampaignRun`: `run_id: str`, `brand_id: str`, `sku: str`, `session_id: str`, `status: RunStatus`, `version: int`, `lease_owner: str | None`, `lease_expires_at: datetime | None`, `request: ContentRequest`, `brand_snapshot: BrandProfile`, `product_snapshot: Product`, `vertical_pack_version: str`, `brief: CampaignBrief | None`, `bundle: CampaignBundle | None`, `last_compliant_bundle: CampaignBundle | None`, `compliance: ComplianceReport | None`, `created_at: datetime`, `updated_at: datetime`.
- `PublishTarget`: `target_id: str`, `kind: Literal["markdown", "json", "webhook"]`, `destination: str | None` (server-configured path under `EXPORT_ROOT` or server-configured webhook URL; never accepted raw from HTTP bodies).
- `PublishReceipt`: `receipt_id: str`, `run_id: str`, `target_id: str`, `idempotency_key: str`, `request_digest: str`, `status: PublishStatus`, `detail: str`, `payload: str | None`, `created_at: datetime`, `updated_at: datetime`.
- **Input Limits (Pydantic validators):** `brand_id`/`sku`/`session_id` `1..64` `[A-Za-z0-9._-]`; `title` `<= 200` chars; `description`/`campaign_goal`/`feedback` `<= 4,000` chars; `attributes` max nesting depth `3`, max `32` keys, serialized `<= 16 KiB`; `price` `Decimal` with `allow_inf_nan=False`, `> 0`, `max_digits=12`, `decimal_places=2`; `currency` 3-letter ISO-4217 uppercase; `channels` deduplicated preserving order, length `1..3`.

## 2. State Machine & Lease Transitions

| Current Status | Action / Event | Next Status | Guard |
| :--- | :--- | :--- | :--- |
| _(none)_ | `start_campaign` | `PENDING` | Atomic insert + `lease_expires_at = now + 180s` |
| `PENDING` | Stage 1 finishes (`require_brief_approval=True`) | `AWAITING_APPROVAL` | CAS `version`; clears lease |
| `PENDING` | Stage 1 finishes (`require_brief_approval=False`) | `GENERATING` | CAS `version`; refreshes lease |
| `AWAITING_APPROVAL` | `revise_brief` | `REVISING_BRIEF` | CAS `expected_version`; sets lease |
| `REVISING_BRIEF` | Stage 1 revision completes | `AWAITING_APPROVAL` | CAS `version`; clears lease |
| `AWAITING_APPROVAL` | `approve_brief` | `GENERATING` | CAS `expected_version`; sets lease |
| `GENERATING` | Stage 2 compliant bundle | `COMPLETED` | CAS `version`; clears lease |
| `GENERATING` | Stage 2 cap hit, no compliant bundle | `FAILED_COMPLIANCE` | CAS `version`; clears lease |
| `PENDING`/`GENERATING` | Crash / lease expired (`recover_stale_runs`) | `FAILED` | CAS `lease_expires_at < now` |
| `REVISING_BRIEF` | Crash / lease expired (`recover_stale_runs`) | `AWAITING_APPROVAL` | CAS `lease_expires_at < now` |
| `COMPLETED` | `publish_run` live legal check fails | `FAILED_COMPLIANCE` | CAS `version`; blocks publish |

## 3. PostgreSQL Schema (`migrations/001_init.sql`) & DSN Translation

- Separate schemas: `CREATE SCHEMA IF NOT EXISTS brandpulse;` (app tables) and `CREATE SCHEMA IF NOT EXISTS adk;` (ADK `DatabaseSessionService`).
- `brandpulse.schema_migrations (version TEXT PRIMARY KEY, applied_at TIMESTAMPTZ NOT NULL DEFAULT now())`.
- `brandpulse.brands (brand_id TEXT PRIMARY KEY, vertical TEXT NOT NULL, payload JSONB NOT NULL, updated_at TIMESTAMPTZ NOT NULL)`.
- `brandpulse.products (brand_id TEXT NOT NULL REFERENCES brandpulse.brands(brand_id), sku TEXT NOT NULL, payload JSONB NOT NULL, updated_at TIMESTAMPTZ NOT NULL, PRIMARY KEY (brand_id, sku))`.
- `brandpulse.campaign_runs (run_id TEXT PRIMARY KEY, brand_id TEXT NOT NULL, session_id TEXT NOT NULL, status TEXT NOT NULL, version INT NOT NULL DEFAULT 1, lease_owner TEXT, lease_expires_at TIMESTAMPTZ, payload JSONB NOT NULL, updated_at TIMESTAMPTZ NOT NULL)`. Indexes: `(brand_id, session_id)`, `(status, lease_expires_at)`.
- `brandpulse.idempotency_keys (scope TEXT NOT NULL, idempotency_key TEXT NOT NULL, request_digest TEXT NOT NULL, resource_id TEXT NOT NULL, created_at TIMESTAMPTZ NOT NULL, PRIMARY KEY (scope, idempotency_key))`.
- `brandpulse.publish_receipts (receipt_id TEXT PRIMARY KEY, run_id TEXT NOT NULL REFERENCES brandpulse.campaign_runs(run_id), target_id TEXT NOT NULL, idempotency_key TEXT NOT NULL, request_digest TEXT NOT NULL, status TEXT NOT NULL, detail TEXT NOT NULL, updated_at TIMESTAMPTZ NOT NULL, UNIQUE (run_id, idempotency_key))`.
- **DSN & Pools (`src/brandpulse/adapters/postgres/dsn.py`):** Accepts `DATABASE_URL` (`postgresql://...` or `postgresql+asyncpg://...`), normalizes to `asyncpg_dsn` (`postgresql://...`, `max_size=10`, `command_timeout=15`) and `sqlalchemy_dsn` (`postgresql+asyncpg://...`, `pool_size=5`, `max_overflow=5`, `search_path=adk`). All JSONB payloads serialize via `model.model_dump(mode="json")` so `Decimal` and `datetime` round-trip losslessly.

## 4. HTTP API (`/v1/...`) & CLI (`brandpulse`) Contracts

| Method & Route | Request / Headers | Responses |
| :--- | :--- | :--- |
| `GET /v1/health` | — | `200 {"status":"ok","store":"sqlite|postgres"}` |
| `PUT /v1/brands/{brand_id}` | `BrandProfile` JSON | `200 BrandProfile`, `422` unknown vertical/validation |
| `PUT /v1/brands/{brand_id}/products/{sku}` | `Product` JSON | `200 Product`, `404` unknown brand, `422` invalid price |
| `POST /v1/campaigns` | `ContentRequest` + `session_id` + `Idempotency-Key` | `201 CampaignRun`, `403` cross-brand session, `409` digest mismatch |
| `GET /v1/campaigns/{run_id}` | `X-Brand-Id` | `200 CampaignRun`, `403`/`404` |
| `POST /v1/campaigns/{run_id}/revise` | `{"feedback","expected_version"}` + `Idempotency-Key` | `200 CampaignRun`, `409` CAS/digest conflict |
| `POST /v1/campaigns/{run_id}/approve` | `{"expected_version"}` + `Idempotency-Key` | `200 CampaignRun`, `409` CAS/digest conflict |
| `POST /v1/campaigns/{run_id}/publish` | `{"target_id"}` + `Idempotency-Key` | `200 PublishReceipt`, `409` conflict, `422` compliance blocked |
| `POST /v1/admin/recover-stale` | — | `200 {"reclaimed_run_ids":[...]}` |

- **Auth & Binding:** Default `HOST=127.0.0.1`. Non-loopback host requires `BRANDPULSE_API_KEY` (constant-time `X-API-Key` check) or startup raises `ConfigurationError`.
- **CLI (`brandpulse`):** `brandpulse brand put <file.json>`, `brandpulse product put <file.json>`, `brandpulse campaign start --brand <id> --sku <sku> --channels blog,social --goal <text> [--no-research] [--auto-approve]`, `brandpulse campaign revise <run_id> --version <n> --feedback <text>`, `brandpulse campaign approve <run_id> --version <n>`, `brandpulse campaign publish <run_id> --target <target_id> [--out-dir <dir>]`, `brandpulse serve [--host 127.0.0.1] [--port 8000]`. Uses `--db <sqlite_path>` (default `.brandpulse/state.db`) or `--api-url <url>`.

## 5. OpenTelemetry Observability (`src/brandpulse/observability/telemetry.py`)

- **Spans:** `campaign.start`, `workflow.stage1.brief`, `research.<provider>`, `workflow.stage2.generate`, `writer.<channel>`, `compliance.evaluate`, `critic.review`, `publish.<kind>` with attributes `brandpulse.run_id`, `brandpulse.brand_id`, `brandpulse.session_id`, `brandpulse.stage`, `brandpulse.revision`.
- **Structured JSON Logging:** Emits `timestamp`, `level`, `logger`, `message`, `trace_id`, `span_id`, `run_id`, `brand_id`, `session_id`, `version`; scrubs keys matching `(?i)(secret|token|password|api_key|authorization|dsn)` and `SecretStr` values.
- **Metrics:** Histogram `brandpulse.workflow.duration_ms`; Counters `brandpulse.llm.tokens_total` (`direction`, `model`, `node`), `brandpulse.compliance.violations_total` (`code`, `vertical`), `brandpulse.publish.total` (`kind`, `status`).
