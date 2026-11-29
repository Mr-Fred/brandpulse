# BrandPulse — Dependency Policy

On-demand dependency reference (not loaded into `always_on` context).

## Policy
- **Encouraged:**
  - Python 3.11+ standard library for core validation, formatting, and pure domain logic.
  - Core runtime stack: `google-adk>=2.0.0`, `pydantic>=2.7`, `fastapi`, `uvicorn`, `httpx`, `typer` (or stdlib `argparse`), `psycopg[binary]` / `asyncpg` (PostgreSQL + `pgvector`), `toolbox-core` (MCP Toolbox for Databases).
  - Dev/QA tooling: `uv`, `pytest`, `pytest-asyncio`, `ruff`, `mypy`.
- **Discouraged:**
  - Competing agent orchestration frameworks (e.g., legacy LangChain/CrewAI) alongside Google ADK 2.0.
  - Streamlit or UI frameworks inside this headless service repository.
  - Heavy ORMs where typed SQL / MCP Toolbox queries suffice.
- **Banned:**
  - Unpinned or unmaintained dependencies with known CVEs.
  - Hardcoded API keys, GCP service account files, or DB credentials in source or config.
  - `pickle` on untrusted data or `subprocess(..., shell=True)`.
