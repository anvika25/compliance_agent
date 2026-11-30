# Evidence of execution

Screenshots go in `screenshots/`, exported tables in `data/`. Files marked ✅ are already here.
Names are listed so reviewers can follow the brief's order.

| # | Brief: "provide evidence of" | File(s) | How to capture |
|---|---|---|---|
| 1 | A successful pipeline run | `screenshots/01_pipeline_run.png` | Jobs & Pipelines → examiner-daily-pipeline → latest run graph (all tasks green). Without a job: `screenshots/01_integration_tests.png` (output of `10_integration_tests`, "N/N passed") |
| 2 | An executed control test | `screenshots/02_control_test_results.png`, `data/gold_control_test_results.csv` | `03_run_controls` "Results of this run" table; export the full table |
| 3 | A detected exception | `screenshots/03_exception_EXC-10025.png`, `data/gold_compliance_exceptions.csv` | `SELECT * FROM examiner_compliance.gold.gold_compliance_exceptions WHERE exception_id = 'EXC-10025'` |
| 4 | Supporting evidence | `screenshots/04_evidence_lineage_EXC-10025.png` | last cell of `03_run_controls` (evidence joined to its Bronze row) |
| 5 | Risk scoring | `screenshots/05a_risk_ranking.png`, `05b_mlflow_run.png`, `05c_uc_model_champion.png` | `04_risk_scoring` §4; Experiments → examiner_risk_scoring → run (metrics tab); Catalog → ml → exception_risk_model (alias champion) |
| 6 | Dashboard output | `screenshots/06a_controls_dashboard.png`, `06b_platform_dashboard.png` | published dashboards, full page |
| 7 | RAG response with citation | `screenshots/07a_rag_answers.png`, `07b_rag_guardrails.png`, ✅ `data/rag_evaluation.csv` | `06_rag_policies` §4 (5 cited answers) and the guardrail cell (two NOT_FOUND) |
| 8 | Examiner tool calls | `screenshots/08a_agent_response.png`, `08b_agent_tool_calls.png`, `data/agent_scenario_response.txt` | `07_examiner_agent` §5 output (copy the text into the .txt) and the audit-trail table below it |
| 9 | Agent evaluation | `screenshots/09_agent_evaluation.png`, ✅ `data/agent_evaluation.csv` | `07_examiner_agent` §7 table |
| 10 | Test execution | `screenshots/10a_pytest.png`, `10b_integration_tests.png` | `pytest tests -q` (54 passed) locally or in GitHub Actions; `10_integration_tests` final output |
| 11 | Deployment and governance approach | `screenshots/11a_governance_summary.png`, `11b_masked_names.png`, `11c_column_tags.png`, ✅ `data/governance_apply_summary.csv` | `08_governance` §8 summary, §3 masked-name query, final column-tags cell; optionally the deployed job in Jobs & Pipelines |

Optional extras that strengthen the submission:
* `screenshots/12_quarantine_reasons.png`: `02_silver` last-but-one cell (duplicates and malformed rows caught).
* `screenshots/13_examiner_summary_access.png`: `05_gold_products` §4 (ACCESS_CONTROL October summary).
* `screenshots/14_lineage_graph.png`: Catalog Explorer → `gold_compliance_evidence` → Lineage tab.
* `data/gold_examiner_summary.csv`, `data/gold_remediation_status.csv`.

**Before committing screenshots:** they show only synthetic data. Crop out browser bookmarks or anything personal, and never include
a token or the Settings → Developer page.
