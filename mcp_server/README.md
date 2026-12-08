# MCP knowledge base

[Server](server.py) · [entry point](__main__.py) expose kb_search / kb_get_doc via stdio; [client](../app/mcp_client/client.py) manages the subprocess/session. [ADR-002](../docs/adr/ADR-002-mcp-knowledge-base.md). Real protocol integration is covered offline; no remote production service or access-control guarantee.
