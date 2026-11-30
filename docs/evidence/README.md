# Evidence of execution

Proof that the prototype ran, organised by the brief's section 11 "provide evidence of" list. Nothing here requires Databricks
to view: notebook exports are HTML (open in any browser, outputs included), screenshots are PNG, and data extracts are CSV/TXT.
All data is synthetic.

```
docs/evidence/
├── notebooks/     HTML exports of executed notebooks (with cell outputs)
├── screenshots/   UI-only views: workflow run, catalog, lineage, MLflow, model, dashboards, Vector Search, query results
├── data/          CSV/TXT extracts of key outputs, plus the pytest run
└── Examiner_evidence_screenshots.docx   all screenshots with captions, in checklist order
```

## Checklist
| # | Brief: "provide evidence of" | Notebook export (HTML) | Screenshots | Data |
|---|---|---|---|---|
| 1 | A successful pipeline run | `01_pipeline_bronze.html`, `01_pipeline_silver.html` | `01_workflow_run.png` (job run, all tasks green) | — |
| 2 | An executed control test | `02_control_test_run.html` | `02_control_test_results.png`, `02b_control_test_run_history.png` | `gold_control_test_results.csv` |
| 3 | A detected exception | `03_gold_products.html` | `03a_exception_register.png`, `03_exception_EXC-10025.png` | `gold_compliance_exceptions.csv`, `gold_examiner_summary.csv` |
| 4 | Supporting evidence | (in `02_control_test_run.html`, last cell) | `04_evidence_lineage_EXC-10025.png`, `04b_evidence_bronze_match.png`, `04c_lineage_graph.png` | `04_evidence_EXC-10025.csv` |
| 5 | Risk scoring | `05_risk_scoring.html` | `05a_risk_ranking.png`, `05b_mlflow_run_metrics.png`, `05c_uc_model_champion.png` | `05_risk_scores.csv` |
| 6 | Dashboard output | — | `06a_controls_dashboard.png`, `06b_platform_dashboard.png` | — |
| 7 | RAG response with citation | `07_rag_policies.html` | `07a_rag_answers.png`, `07b_rag_guardrails.png`, `07c_vector_search_index.png` | `rag_evaluation.csv` |
| 8 | Examiner tool calls | `08_examiner_agent.html` | `08a_agent_response.png`, `08b_agent_tool_calls.png` | `agent_scenario_response.txt`, `08_agent_tool_calls.csv` |
| 9 | Agent evaluation | (in `08_examiner_agent.html`, §7) | `09_agent_evaluation.png` | `agent_evaluation.csv` |
| 10 | Test execution | `10_integration_tests.html` | `10b_integration_tests.png` (optional) | `10a_pytest_output.txt` |
| 11 | Deployment and governance approach | `11_governance.html` | `11a_governance_summary.png`, `11b_masked_names.png`, `11c_column_tags.png`, `11d_catalog_explorer.png` | `governance_apply_summary.csv` |

## How each kind of evidence was produced
* **HTML exports:** notebook run in Databricks, then **File → Export → HTML**. For a job run: open the task run →
  **Export → HTML** (top right).
* **Data extracts:** SQL query in the SQL Editor → results → **Download → CSV**.
* **pytest:** `pytest tests -v` (no Databricks needed), saved in `data/10a_pytest_output.txt`.
* **Screenshots:** Databricks UI. Bronze tables aren't masked (engineer-only), so no screenshot shows the `employee_name` column.
