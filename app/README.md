# Research runtime

| Area | Entry |
| --- | --- |
| Composition | [factory](graph/factory.py) · [state](graph/state.py) · [nodes](graph/nodes.py) |
| Parallel execution | [base](agents/base.py) · [RAG](agents/rag_agent.py) · [Web](agents/web_agent.py) |
| Model and tools | [LLM](llm) · [tools](tools) · [MCP client](mcp_client) |
| Evidence and constraints | [schema](schema) · [constraints](constraints.py) · [domain registry](domain_registry.py) |
| Report | [synth](report/synth.py) · [citation guard](report/citation_guard.py) |
| Persistence | [memory](memory/store.py) · [trace](trace/store.py) |
| Service | [API](api/main.py) · [settings](config.py) · [guardrails](guardrails) |

Preserve the shared runtime across modes. [Current limitations](../docs/CURRENT_STATUS.md) and [ADRs](../docs/adr/README.md) distinguish structural checks from knowledge verification.
