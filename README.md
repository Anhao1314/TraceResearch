<div align="center">

# TraceResearch

**Evidence-Native Research Agent**

Research with receipts.

让研究结论回到证据，让研究过程可以追溯。

[English](README.en.md) · [Quick start](#快速开始) · [演示](docs/demo.md) · [评测](docs/evaluation.md) · [文档](docs/README.md)

</div>

---

## 🎯 Research

TraceResearch 是面向技术选型的研究型 Agent 后端。它研究如何分解问题、并行取证、发现信息缺口、处理约束，以及隔离无法追溯的结论。

研究目标不是让报告更长，而是让结论更可靠。当前已验证的是**离线流程与引用结构**，真实在线研究质量仍待验证。

## 🧠 系统架构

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

| 层 | 机制 |
| --- | --- |
| Plan / Dispatch | LangGraph 主图、Send 动态扇出与 reducer 合并 |
| Retrieval | RAG 与 Web 子图；真实 stdio MCP、自研 BM25、Demo/Tavily provider |
| Evidence | 对象范围门、去重、定位与内容哈希、证据预算 |
| Verification | 维度缺口、有限 replan、用户约束的结构化核验 |
| Citation Guard | 受限引用重写；正文变化拒绝；非法结论隔离；必要时 fail-closed |
| Memory / Trace | SQLite 偏好、主题、证据片段、报告与事件记录 |

默认 24 步、2 轮规划、8 子任务、24 条最终证据预算；这些是运行护栏，不是全局费用或硬实时保证。离线和在线共享主图，替换 Provider；离线启发式模板不是模型能力评测。

[源码地图](app/README.md) · [架构决策](docs/adr/README.md)

## 🔬 Evidence & Evaluation

| 验证层 | 历史结果 | 证据 |
| --- | --- | --- |
| 单元与集成测试 | 135 passed | [verification.log](docs/artifacts/verification.log) |
| 离线行为回归 | 5/5，每条 11/11 断言 | [eval-report](docs/artifacts/eval-report.json) |
| 离线任务结构回归 | 10/10，每条 13/13 断言 | [offline suite](docs/artifacts/offline-suite-report.json) |
| 合成约束场景 | 3/3 | [constraint fixture](docs/artifacts/constraint-fixture-report.json) |
| 全量双路 / Web-only 在线 | NOT_RUN / NOT_RUN | [full](docs/artifacts/online/NOT_RUN.json) · [web](docs/artifacts/online-web/NOT_RUN.json) |
| 人工语义支撑、事实正确率 | NOT_MEASURED | [evaluation](docs/evaluation.md) |

上述为 2026-10-28 留存记录，来自带源码指纹的 dirty workspace；不是当前提交的重测。审阅基线 CI [已通过](https://github.com/Anhao1314/TraceResearch/actions/runs/40757392715)。

[六个离线演示](docs/demo.md) 包括双路检索（22 条原始证据去重至 13 条）、失败降级、约束 fixture、信息不足、两轮补充检索及引用隔离。它们不是在线搜索或真实产品建议。

**Citation integrity ≠ Semantic support ≠ Factual correctness.** 合法证据 ID 和来源哈希无法证明结论真实。人工语义标注与事实核查分别衡量。全量任务 20 条，离线结构回归 10 条，显式 Web-only 子集 9 条，分母不可混用。

[评测说明](docs/evaluation.md) · [证据索引](docs/artifacts/README.md) · [当前状态](docs/CURRENT_STATUS.md)

<a id="快速开始"></a>
## 🚀 快速开始

Python 3.11+；在干净 checkout 使用无真实凭据的默认离线配置。以下评测输出写至根目录，不覆盖历史证据。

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

本地演示服务（POSIX shell；Windows 环境变量方式见 [运行说明](docs/RUNNING.md)）：

```bash
DR_MODE=offline DR_SEARCH_PROVIDER=demo uvicorn app.api.main:app --host 127.0.0.1 --port 8000
```

```bash
curl -s -X POST http://127.0.0.1:8000/api/research \
  -H "Content-Type: application/json" \
  -d '{"question":"RAG 系统的向量库选 Qdrant 还是 Milvus？","user_id":"demo"}'
```

通过返回的 report ID / trace ID 查询持久化报告和事件。原 API 是同步接口且没有身份认证；仅供可信本地使用，不直接开放公网。在线运行需要单独授权、真实模型和搜索配置；full 模式还必须使用真实 KB。

[API 与运行指南](docs/RUNNING.md) · [在线评测边界](eval/README.md)

## 📂 Repository

| Path | Role |
| --- | --- |
| [app/](app/README.md) | 研究主图、Provider、约束、报告与持久层 |
| [knowledge_base/](knowledge_base/README.md) · [mcp_server/](mcp_server/README.md) | BM25 与 MCP 检索服务 |
| [data/](data/README.md) | 演示快照与合成 fixture |
| [eval/](eval/README.md) · [tests/](tests/README.md) | 结构回归、在线评测与人工复核 |
| [scripts/](scripts/README.md) · [docs/](docs/README.md) | 演示捕获、设计与证据 |

仓库品牌变更不修改 Python distribution `deep-research`、导入包、`DR_*` 变量、API 路径或数据库格式。

## 🧭 Research direction

优先验证真实研究质量，而非扩张 Agent 数量：强单 Agent/RAG 基线、固定预算的双路与 replan 消融、独立语义标注、来源冲突与时效性、记忆污染与权限隔离。对照证据不足时不宣称多 Agent 更有效。

[研究路线](docs/ROADMAP.md) · [协作规范](AGENTS.md) · [原版完整说明](https://github.com/Anhao1314/TraceResearch/blob/371c6aeee4f47a1a0bf64897e3a9e7579c223f2f/README.md)

---

**Every claim should leave a trail.**

[MIT](LICENSE) · [CI](https://github.com/Anhao1314/TraceResearch/actions)
