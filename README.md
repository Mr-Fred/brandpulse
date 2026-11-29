# BrandPulse

Multi-vertical e-commerce AI marketing and content engine powered by **Google ADK 2.0** graph workflows, **FastAPI**, a **CLI**, and **Google's Agentic Data Cloud** (PostgreSQL `JSONB` + `pgvector` -> AlloyDB AI, MCP Toolbox for Databases, and Vertex AI Memory Bank).

## Architecture & Plan

- **Tier 3 Design Spec:** [docs/designs/0001-brandpulse-v1-architecture.md](docs/designs/0001-brandpulse-v1-architecture.md)
- **Compiled Execution Plan:** [docs/plans/PLAN.md](docs/plans/PLAN.md)
- **Verification Scorecard:** [docs/plans/scorecard.json](docs/plans/scorecard.json)
- **Agent Governance:** [AGENTS.md](AGENTS.md)

## Quick Checks

```bash
hb check --strict .
hb design-lint --tier full docs/designs/0001-brandpulse-v1-architecture.md
hb doctor .
```
