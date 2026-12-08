<div align="center">

# TraceResearch

**Evidence-Native Research Agent**

Research with receipts.

[中文](README.md) · [Quick start](#quick-start) · [Demo](docs/demo.md) · [Evaluation](docs/evaluation.md) · [Documentation](docs/README.md)

</div>

## 🎯 Research

A research-agent backend for technical selection. It decomposes questions, retrieves evidence through parallel KB and Web subgraphs, checks constraints and missing coverage, and isolates claims with invalid references. It studies research reliability, not merely report length.

## 🧠 Architecture

```text
Question + recalled context + constraints
                 ↓
     Plan → LangGraph Send fan-out
            ├─ KB / MCP / BM25
            └─ Web / Demo or Tavily
                 ↓
      Merge → scope / dedupe / budget
                 ↓
      Verify gaps → bounded replan
                 ↓
      Synthesis → Citation Guard
                 ├─ traceable report
                 └─ unverified_claims / fallback
                 ↓
      SQLite report / trace / research memory
```

LangGraph Send and reducers coordinate subgraphs. A real stdio MCP server exposes BM25 retrieval; Web uses demo or Tavily providers. Scope filtering, evidence deduplication and bounded replanning precede synthesis. Citation Guard restricts rewrites, quarantines invalid claims and can fall back to a template. SQLite stores reports, traces, preferences, topics and evidence snippets.

## 🔬 Evidence

Historical 2026-10-28 artifacts record 135 tests passed, 5/5 deterministic cases, 10/10 offline structural cases and 3/3 synthetic constraint cases. They came from a recorded dirty workspace, not a new rerun. [Verification](docs/artifacts/verification.log) · [Artifacts](docs/artifacts/README.md).

Both online scopes remain NOT_RUN. Human semantic support and factual correctness remain NOT_MEASURED. The full suite has 20 tasks, 10 offline eligible; the explicit Web-only subset has 9. Do not merge denominators. Citation IDs and content hashes do not establish truth. The six demos are offline, not live search.

## 🚀 Quick start

<a id="quick-start"></a>

Python 3.11+. Use a fresh checkout without live credentials or provider overrides.

```bash
git clone https://github.com/Anhao1314/TraceResearch.git
cd TraceResearch
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
ruff check .
pytest -q
python -m eval.run_eval --output eval-report.json
python -m eval.run_offline_suite --output offline-suite-report.json
python -m eval.run_constraint_fixture --output constraint-fixture-report.json
```

```bash
DR_MODE=offline DR_SEARCH_PROVIDER=demo uvicorn app.api.main:app --host 127.0.0.1 --port 8000
```

```bash
curl -s -X POST http://127.0.0.1:8000/api/research \
  -H "Content-Type: application/json" \
  -d '{"question":"RAG 系统的向量库选 Qdrant 还是 Milvus？","user_id":"demo"}'
```

The service is synchronous, unauthenticated and intended for trusted local use. Real online evaluation requires separate authorization and actual credentials; the full scope requires a non-demo corpus. [Running guide](docs/RUNNING.md).

## 📂 Repository

[Runtime](app/README.md) · [KB](knowledge_base/README.md) · [MCP](mcp_server/README.md) · [Data](data/README.md) · [Evaluation](eval/README.md) · [Tests](tests/README.md) · [Documentation](docs/README.md).

The package name deep-research, import names, DR_ configuration, API paths and stored data remain unchanged.

## 🧭 Research direction

Qualify semantic evaluation before expanding the architecture. Compare direct research and single-agent retrieval against dual-route and bounded replanning, with matched information, tools and budgets. Test stale evidence, contradiction, memory contamination and access boundaries. No superiority or production readiness has been established.

[Roadmap](docs/ROADMAP.md) · [Status](docs/CURRENT_STATUS.md) · [Agent guidelines](AGENTS.md)

**Every claim should leave a trail.**

[MIT](LICENSE)
