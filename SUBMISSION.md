# Submission index — Examiner (AI-powered compliance monitoring on Databricks)

Everything the brief's section 11 asks for, and where it is. Status labels: **Implemented** (runs), **Simulated**
(runs on synthetic stand-ins), **Designed** (documented, not built).

## Deliverables
| # | Required deliverable | Location | Status |
|---|---|---|---|
| 1 | Source code and notebooks | [`notebooks/`](notebooks) (00–10), [`src/examiner/`](src/examiner) | Implemented |
| 2 | SQL scripts and configuration | [`src/controls/sql/`](src/controls/sql), [`notebooks/05_gold_products.sql`](notebooks/05_gold_products.sql), [`databricks.yml`](databricks.yml), [`config/`](config) | Implemented |
| 3 | Control catalogue and test logic | [`config/control_catalogue.csv`](config/control_catalogue.csv) (6 active + 1 inactive), [`src/controls/sql/`](src/controls/sql) (one file per test type), [`src/controls/README.md`](src/controls/README.md) (contract), runner [`notebooks/03_run_controls.py`](notebooks/03_run_controls.py) | Implemented |
| 4 | Workflow definitions | [`resources/examiner_jobs.yml`](resources/examiner_jobs.yml) (daily pipeline, weekly agent eval, monthly retrain, dev bootstrap) | Implemented |
| 5 | Gold data products | built by [`03`](notebooks/03_run_controls.py) and [`05`](notebooks/05_gold_products.sql); exported samples in [`docs/evidence/data/`](docs/evidence/data); schema in [`docs/DATA_DICTIONARY.md`](docs/DATA_DICTIONARY.md) | Implemented |
| 6 | Model-training and scoring code | [`src/examiner/risk_scoring.py`](src/examiner/risk_scoring.py), [`notebooks/04_risk_scoring.py`](notebooks/04_risk_scoring.py) | Implemented (labels Simulated) |
| 7 | RAG ingestion and retrieval code | [`src/examiner/rag.py`](src/examiner/rag.py), [`notebooks/06_rag_policies.py`](notebooks/06_rag_policies.py), policies in [`resources/policies/`](resources/policies) | Implemented |
| 8 | Examiner tool definitions | [`src/examiner/agent.py`](src/examiner/agent.py) (`TOOL_SPECS`, `ARG_RULES`), implementations in [`notebooks/07_examiner_agent.py`](notebooks/07_examiner_agent.py), table in [`docs/EXAMINER_AGENT.md`](docs/EXAMINER_AGENT.md) | Implemented |
| 9 | Unit, integration and agent tests | [`tests/`](tests) (54 unit, negative and agent tests), [`notebooks/10_integration_tests.py`](notebooks/10_integration_tests.py) | Implemented |
| 10 | README and architecture description | [`README.md`](README.md), [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | — |
| 11 | Data dictionary | [`docs/DATA_DICTIONARY.md`](docs/DATA_DICTIONARY.md) | — |
| 12 | Evidence and lineage design | [`docs/EVIDENCE_AND_LINEAGE.md`](docs/EVIDENCE_AND_LINEAGE.md) | Implemented |
| 13 | Model card | [`docs/MODEL_CARD.md`](docs/MODEL_CARD.md) | — |
| 14 | RAG and agent evaluation | method: [`06`](notebooks/06_rag_policies.py) §5, [`07`](notebooks/07_examiner_agent.py) §7; results: [`docs/evidence/data/rag_evaluation.csv`](docs/evidence/data/rag_evaluation.csv) (16/16 correct), [`agent_evaluation.csv`](docs/evidence/data/agent_evaluation.csv) (8/8 passed) | Implemented |
| 15 | Governance and access-control design | [`docs/GOVERNANCE.md`](docs/GOVERNANCE.md), [`notebooks/08_governance.py`](notebooks/08_governance.py), [`governance_apply_summary.csv`](docs/evidence/data/governance_apply_summary.csv) | Implemented (grants need groups) |
| 16 | CI/CD approach | [`docs/CICD_AND_ROLLBACK.md`](docs/CICD_AND_ROLLBACK.md), [`.github/workflows/ci.yml`](.github/workflows/ci.yml) | Implemented |
| 17 | Operations runbook | [`docs/OPERATIONS_RUNBOOK.md`](docs/OPERATIONS_RUNBOOK.md) | — |
| 18 | Known limitations and productionisation roadmap | [`docs/LIMITATIONS_AND_ROADMAP.md`](docs/LIMITATIONS_AND_ROADMAP.md) | — |

## Evidence of execution
See [`docs/evidence/README.md`](docs/evidence/README.md): screenshots, data extracts, the pytest run and a captioned evidence document, mapped to the brief's "provide evidence of" list. The [README](README.md) feature matrix links each requirement to its evidence. Live demo plan: [`docs/DEMO_SCRIPT.md`](docs/DEMO_SCRIPT.md).

## Other requirements from the brief
| Requirement | Where |
|---|---|
| Synthetic data only | [`src/examiner/synthetic_data.py`](src/examiner/synthetic_data.py) (seeded; planted violations listed in its docstring) |
| ≥ 5 compliance documents with title, version, effective date, owner, section, classification | 7 in [`resources/policies/`](resources/policies) |
| Six controls via a metadata-driven framework | [`config/control_catalogue.csv`](config/control_catalogue.csv) + [`03_run_controls`](notebooks/03_run_controls.py) |
| Required agent scenario and 11-section response format | [`07_examiner_agent`](notebooks/07_examiner_agent.py) §5; output in [`08a_agent_response.png`](docs/evidence/screenshots/08a_agent_response.png), tool calls in [`08_agent_tool_calls.csv`](docs/evidence/data/08_agent_tool_calls.csv) |
| Unity Catalog structure (bronze … reference) | created in [`00_generate_data`](notebooks/00_generate_data.py); described in [`docs/GOVERNANCE.md`](docs/GOVERNANCE.md) |
| Two dashboards | layout in [`docs/DASHBOARDS.md`](docs/DASHBOARDS.md); datasets from [`09_dashboard_views`](notebooks/09_dashboard_views.py); screenshots in evidence |
| Repo layout `/src /notebooks /tests /config /docs /resources` | this repository |
| Feature status (Implemented / Simulated / Designed) | [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) "Components and status" |

## How to run
Step-by-step with expected results: [`docs/STEP_1_RUNBOOK.md`](docs/STEP_1_RUNBOOK.md). Unit tests:
`pip install -r requirements-dev.txt && pytest tests -q`.
