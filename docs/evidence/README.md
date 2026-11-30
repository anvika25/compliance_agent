# Evidence of execution

Proof that the prototype ran, organised by the brief's section 11 "provide evidence of" list. Nothing here requires Databricks
to view. All data is synthetic.

```
docs/evidence/
├── Examiner_evidence_screenshots.docx   every screenshot with a caption and explanation, in checklist order
├── screenshots/   PNG views from Databricks (query results, MLflow, model, dashboards, agent)
└── data/          CSV/TXT extracts of key outputs, plus the pytest run
```

| # | Brief: "provide evidence of" | Screenshots | Data |
|---|---|---|---|
| 1 | A successful pipeline run | (all screenshots below are outputs of the pipeline run) | [10a_pytest_output.txt](data/10a_pytest_output.txt) |
| 2 | An executed control test | [02_control_test_results.png](screenshots/02_control_test_results.png), [02b_control_test_run_history.png](screenshots/02b_control_test_run_history.png) | [gold_control_test_results.csv](data/gold_control_test_results.csv) |
| 3 | A detected exception | [03a_exception_register.png](screenshots/03a_exception_register.png), [03_exception_EXC-10025.png](screenshots/03_exception_EXC-10025.png) | [gold_compliance_exceptions.csv](data/gold_compliance_exceptions.csv), [gold_examiner_summary.csv](data/gold_examiner_summary.csv) |
| 4 | Supporting evidence | [04_evidence_lineage_EXC-10025.png](screenshots/04_evidence_lineage_EXC-10025.png) | [04_evidence_EXC-10025.csv](data/04_evidence_EXC-10025.csv) (includes Bronze record hash, source file, batch, Silver version) |
| 5 | Risk scoring | [05b_mlflow_run_metrics.png](screenshots/05b_mlflow_run_metrics.png), [05c_uc_model.png](screenshots/05c_uc_model.png) | risk_score / risk_band in [gold_compliance_exceptions.csv](data/gold_compliance_exceptions.csv) |
| 6 | Dashboard output | [06a_controls_dashboard.png](screenshots/06a_controls_dashboard.png), [06b_platform_dashboard.png](screenshots/06b_platform_dashboard.png) | — |
| 7 | RAG response with citation | [07a_rag_answers.png](screenshots/07a_rag_answers.png), [07b_rag_guardrails.png](screenshots/07b_rag_guardrails.png) | [rag_evaluation.csv](data/rag_evaluation.csv) |
| 8 | Examiner tool calls | [08a_agent_response.png](screenshots/08a_agent_response.png), [08b_agent_tool_calls.png](screenshots/08b_agent_tool_calls.png) | [08_agent_tool_calls.csv](data/08_agent_tool_calls.csv) |
| 9 | Agent evaluation | [09_agent_evaluation.png](screenshots/09_agent_evaluation.png) | [agent_evaluation.csv](data/agent_evaluation.csv) |
| 10 | Test execution | — | [10a_pytest_output.txt](data/10a_pytest_output.txt) (54 passed) |
| 11 | Deployment and governance approach | — | [governance_apply_summary.csv](data/governance_apply_summary.csv); design in [../GOVERNANCE.md](../GOVERNANCE.md) and [../CICD_AND_ROLLBACK.md](../CICD_AND_ROLLBACK.md) |

How it was produced: query results via the SQL Editor (Download → CSV) and screenshots of the Databricks UI; pytest run with
`pytest tests -v`. Bronze tables aren't masked (engineer-only), so no screenshot shows the `employee_name` column.
