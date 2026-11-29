---
trigger: always_on
---
# BrandPulse Project Rules

- **Stack:** Python 3.11+ (`uv`), Google ADK 2.0 (2-stage graphs), FastAPI + CLI, PostgreSQL (`brandpulse`/`adk` schemas) + SQLite offline CLI store, OpenTelemetry.
- **Hexagonal & size bounds:** Keep `src/brandpulse/core/` 100% pure (zero I/O, DB, HTTP, or ADK imports) and every source module `<= 250` logical LOC.
- **Security & state invariants:** Enforce CAS (`expected_version`) + leases + digest-checked idempotency, `user_id = f"brand:{brand_id}"` ADK session isolation, DNS-pinned SSRF guard (`PinnedSafeNetworkBackend`), `EXPORT_ROOT` + `O_NOFOLLOW` confinement, fail-closed compliance (`max_revisions <= 2`), and fail-closed non-loopback FastAPI auth.
- **Verification:** Atomic PR slices `< 400` LOC with real ephemeral Postgres tests for Slice 4 and `uv run pytest -q && uv run ruff check src tests && uv run mypy --strict src && uv run hb check --strict .`.
- **Protected files:** Do not delete or bypass `AGENTS.md`, `.agents/harness.json`, or this file.
