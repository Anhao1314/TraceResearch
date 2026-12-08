# Research roadmap — proposed / NOT_RUN

Research question: does evidence-native orchestration improve independent research quality at comparable cost, rather than merely produce well-formed reports?

| Gate | Test |
| --- | --- |
| R0: evaluator qualification | Known supported, partial, unsupported, contradictory and stale claim/evidence pairs; blinded human review; agreement and adjudication. Distinguish reference resolution, semantic support and external fact checking. |
| R1: bounded live pilot | Explicit authorization and cost cap; use frozen Web-only tasks or a real corpus for full mode. Report failures, uncertainty, all token/search costs and actual denominators. |
| R2: model amplification | Same model, source snapshots, tools and task families. Compare direct answer with retrieval, strong single-agent RAG, dual-route without replan, and bounded replan. Match budgets; report actual usage. No artificially weak baseline. |
| R3: evidence governance | Test conflict, freshness, source independence, prompt-injection resistance and memory poisoning. Qualify claim admission, expiry, revocation, and rollback before trusting durable reuse. |
| R4: operational qualification | Authenticate and authorize access by principal and run, verify concurrent stores, enforce budgets, cancellation, idempotency and safe recovery. Do not expose prototype publicly before qualification. |

Predefine task-level independent success, supported-claim precision, coverage/completeness, appropriate abstention, constraint satisfaction and cost. Count quarantine and fallback explicitly; a short empty report must not win by avoiding claims. Use paired tasks and fresh held-out families, report uncertainty and all failures. Source snapshots may be shared for controlled comparisons, with a separately identified live-search evaluation. Human judgment also needs calibration. Stop or simplify if added orchestration has no incremental value.

No experiments, API spending, dataset acquisition or implementation migration authorized by this documentation.
