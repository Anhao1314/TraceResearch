# Evaluation

| Scope | Entry |
| --- | --- |
| 5 offline behavioral cases | [cases](cases.jsonl) · [runner](run_eval.py) |
| 20 full tasks, 10 offline eligible | [tasks](tasks/research_tasks.v1.json) · [offline runner](run_offline_suite.py) |
| 9 Web-only tasks | [subset](tasks/research_tasks.v1.web-only.json) · [online runner](online_runner.py) |
| Synthetic constraints | [fixture](fixtures/constraint_tasks.v1.json) · [runner](run_constraint_fixture.py) |
| Metrics / provenance | [metrics](metrics.py) · [assertions](assertions.py) · [provenance](provenance.py) |
| Human semantic labels | [annotation](annotation.py) |

See [definitions and commands](../docs/evaluation.md). Use distinct output paths. Online preflight NOT_RUN is not a successful evaluation. Full and Web-only are not interchangeable. Human labels remain NOT_MEASURED until actual annotations; structural integrity is not factual accuracy.
