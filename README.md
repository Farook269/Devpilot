# DevPilot

**AI Software Engineering Assistant: Debug, Root-Cause, Patch, Validate**

DevPilot is a production-minded AI engineering assistant that ingests a codebase, indexes its AST symbols and call graph with Tree-sitter, retrieves evidence via hybrid search (BM25 + Qdrant + RRF + cross-encoder reranking), diagnoses root causes with line-level citations, generates unified-diff patches, and **proves fixes work by reproducing the bug and passing tests in an isolated sandbox**.

## Architecture

- **Backend:** Python 3.12+, FastAPI, Pydantic v2, SQLAlchemy 2.0 (async), Alembic
- **Data & Jobs:** PostgreSQL 16, Redis 7, Celery, Qdrant
- **AI & Code Intelligence (Phases 3–6):** Tree-sitter, LangGraph (Investigator → Diagnoser → Fixer), provider-agnostic LLM abstraction, Langfuse observability
- **Execution Isolation:** Separate `sandbox-runner` service (no Docker socket in API or Celery workers)

See Architecture Decision Records in [`docs/adr/`](docs/adr/):
- [ADR 0001: Modular Monolith and Isolated Sandbox Runner](docs/adr/0001-modular-monolith-and-sandbox-runner.md)
- [ADR 0002: Hybrid Retrieval, RRF Fusion, and Call-Graph Expansion](docs/adr/0002-hybrid-retrieval-and-rrf-fusion.md)
- [ADR 0003: LangGraph Three-Node Agent Topology](docs/adr/0003-langgraph-three-node-agent-topology.md)

## Quickstart (Phase 1: Foundation)

### 1. Configure environment

```bash
cp .env.example .env
```

### 2. Start infrastructure & services with Docker Compose

```bash
docker compose up -d postgres redis qdrant
```

Run database migrations:

```bash
alembic upgrade head
```

Start the API and Celery worker (either locally or via Docker Compose):

```bash
uvicorn devpilot.main:app --reload
celery -A devpilot.workers.celery_app:celery_app worker --loglevel=info
```

### 3. Verify health endpoints

- Liveness: `GET http://localhost:8000/api/v1/health/live`
- Readiness (PostgreSQL, Redis, Qdrant): `GET http://localhost:8000/api/v1/health/ready`

### 4. Run tests & linters

```bash
pytest
ruff check src tests
```

## Evaluation Benchmark

> Benchmark results and retrieval ablation numbers (`BM25` vs `Vector` vs `Hybrid` vs `Hybrid + Rerank`) will be recorded here in Phases 4 and 7.
