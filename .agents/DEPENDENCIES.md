# BrandPulse — Dependency Policy

On-demand dependency reference (not loaded into `always_on` context).

## Policy
- **Encouraged:**
  - Python 3.11+ standard library (`sqlite3`, `ipaddress`, `decimal`, `unicodedata`, `hmac`, `os.O_NOFOLLOW`).
  - Core runtime stack: `google-adk>=2.0.0`, `pydantic>=2.7`, `fastapi`, `uvicorn`, `httpx`, `httpcore`, `asyncpg`, `sqlalchemy[asyncio]` (for ADK `DatabaseSessionService`), `opentelemetry-api`, `opentelemetry-sdk`.
  - Dev/QA tooling: `uv`, `pytest`, `pytest-asyncio`, `testcontainers[postgres]`, `ruff`, `mypy`, `harness-builder==1.0.0`.
- **Discouraged:**
  - Competing agent orchestration frameworks (LangChain, CrewAI) alongside ADK 2.0.
  - Streamlit or UI frameworks inside this headless service repo.
  - Premature Phase 2 sidecars/extensions (`mcp-toolbox`, `pgvector`, `VertexAiMemoryBankService`) before ingestion/memory ACs exist.
- **Banned:**
  - Hardcoded API keys, GCP service account files, or DB DSNs in source/config.
  - `pickle` on untrusted data or `subprocess(..., shell=True)`.
