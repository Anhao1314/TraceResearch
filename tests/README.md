# Verification map

Run `ruff check .` and `pytest -q` from root. [Graph](test_orchestrator.py), [MCP](test_mcp_server.py), [Guard](test_citation_guard.py), [constraints](test_constraint_fixture.py), [replan](test_replan_deterministic.py), [memory](test_memory_flow.py), [online preflight](test_online_runner.py), [annotation](test_annotation.py), [provenance](test_provenance.py).

[CI](../.github/workflows/ci.yml) also executes three offline eval suites. Preserve failure controls and frozen fixtures. Tests do not demonstrate real online model quality or authenticated deployment.
