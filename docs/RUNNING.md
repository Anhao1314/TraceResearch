# Local operation and API

Python 3.11+; fresh editable checkout. Start with [README](../README.md). Do not use an existing private memory database for demos. Offline settings must select demo search and bundled corpus. On Windows PowerShell set `$env:DR_MODE="offline"` and `$env:DR_SEARCH_PROVIDER="demo"` before running the Uvicorn command. Override `DR_MEMORY_DB_PATH` and `DR_TRACE_DB_PATH` to fresh local paths for isolated runs.

| Method | Route |
| --- | --- |
| POST | /api/research (synchronous; question, user_id) |
| GET | /api/reports/{report_id} |
| GET | /api/traces/{trace_id} |
| GET | /api/memory/{user_id} |
| POST | /api/preferences |
| GET | /api/health |

Use loopback only. No authentication or report ownership validation is established. Compose and Dockerfile are historical deployment examples, not a hardened service.

For authorized live evaluation only, consult [.env.example](../.env.example), configure DR_MODE=online, DR_LLM_BASE_URL, DR_LLM_MODEL, DR_LLM_API_KEY, DR_SEARCH_PROVIDER=tavily and DR_TAVILY_API_KEY in local configuration. Never commit credentials. Full scope requires real DR_KB_CORPUS_DIR; Web-only explicitly disables KB. See [eval](../eval/README.md) and [evaluation](evaluation.md). Missing preflight requirements yield NOT_RUN. Do not use offline output as live results.

```bash
python -m eval.online_runner --mode web-only --output-dir eval/runs/new-web-run
python -m eval.online_runner --mode full --output-dir eval/runs/new-full-run
```

These are alternative scope examples, not commands to run automatically. Use unique output directories and explicit budgets; the existing runner is not proof of an enforced monetary cap. Historical detailed usage is pinned in the [previous README](https://github.com/Anhao1314/TraceResearch/blob/371c6aeee4f47a1a0bf64897e3a9e7579c223f2f/README.md).
