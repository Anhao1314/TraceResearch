# Current status

2026-12-09 documentation review of baseline `371c6aeee4f47a1a0bf64897e3a9e7579c223f2f`. No new live model or search runs.

| Area | Status |
| --- | --- |
| Runtime | v0.2.0; synchronous FastAPI, LangGraph Send, dual routes, MCP stdio, BM25 |
| Historical offline evidence | 135 tests, 5/5 behavior, 10/10 structural, 3/3 synthetic constraints |
| Remote baseline CI | [Success](https://github.com/Anhao1314/TraceResearch/actions/runs/40757392715) |
| Full online / Web-only | NOT_RUN in original receipts |
| Semantic support / factual accuracy | NOT_MEASURED |
| Scientific benefit vs direct or single-agent RAG | NOT_PROVEN |
| Deployment | trusted local prototype, no production security qualification |

The October 28 verification log records a dirty source tree at f482c387, not the later main commit. Its fingerprint is provenance, not proof that every historical source byte matches the current checkout. New CI must be checked independently.

## Gaps found in source review

- [API](../app/api/main.py) uses caller-supplied user_id and report/trace IDs without authentication or ownership checks. IDs and SQL filtering are not tenant authorization.
- [Memory](../app/memory/store.py) persists a report summary and the first evidence per (topic, object, aspect); recall returns snippet text. Source IDs and citation validation do not qualify semantic truth, staleness or future admission. Trace snippet count reports evidence count, not necessarily inserted deduplicated rows.
- [Guard](../app/report/citation_guard.py) checks citation syntax and supported structural rules. It is not an entailment or factuality checker. Quarantine can improve final citation integrity by removing content; measure coverage and usefulness too.
- [Graph](../app/graph/nodes.py) uses conservative scope and gap checks, not calibrated open-domain relevance. Demo corpus and synthetic product attributes are not current market facts.
- [Settings](../app/config.py) contain step/round/evidence limits and timeouts, not a proven end-to-end monetary budget, durable cancellation or restart recovery. SQLite persistence of completed reports is not resumable research.
- Source provenance and human annotations need independently validated samples. Wheel-only installation of eval and bundled corpus is not qualified; use editable checkout.

Prioritize semantic qualification and matched baselines before larger architecture changes. See [roadmap](ROADMAP.md). The rename does not change package metadata, API titles, paths or existing evidence.
