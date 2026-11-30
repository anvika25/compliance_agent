# Live demo script (about 12 minutes)

**Day before:** log in, start the SQL warehouse, run `10_integration_tests` (all pass), and open the tabs below.
Free Edition can pause compute after usage limits, so if anything fails live, open the matching HTML or PNG in
`docs/evidence/` instead (listed as "backup").

| # | Say | Do (click) | Show | Backup |
|---|---|---|---|---|
| 0 | "Raw synthetic data → governed Bronze/Silver/Gold → controls → evidence → risk → RAG → agent, all on Databricks." | Open `README.md` architecture diagram | the flow | README |
| 1 | "Controls are metadata-driven: a catalogue row plus one SQL file per test type." | `config/control_catalogue.csv` → `src/controls/sql/access_recertification.sql` → run `03_run_controls` with `control_ids = CTL-ACC-001`, October | PASS/FAIL, population, exceptions; rerun doesn't duplicate (same EXC IDs) | `02_control_test_run.html` |
| 2 | "Every exception has a stable ID and reproducible evidence." | SQL: EXC-10025 field/value query | terminated employee E1099 still has admin access; repeat; linked ISS-3025 | `03_exception_EXC-10025.png` |
| 3 | "And I can trace it back to the exact raw record." | SQL: evidence → Bronze join | expected vs actual, SQL hash, Silver version, **record_hash ✔ match**, source file and batch | `04_evidence_lineage_EXC-10025.png` |
| 4 | "Risk scoring prioritises; it doesn't decide." | Risk-ranking query; MLflow run; model `@champion` | EXC-10025 ≈ 91 CRITICAL, top factors, `human_review_required = true`; "labels are simulated" | `05_risk_scoring.html` |
| 5 | "Policy answers come only from approved documents, with citations." | `06_rag_policies` → `policy_search("What evidence is required before a compliance exception can be closed?")` | answer + `[POL-REM-005 v3.0 §4]` | `07a_rag_answers.png` |
| 5b | "And it refuses when it should." | `policy_search("What is the employee dress code for the trading floor?")`, then the privileged-access question with `clearance="INTERNAL"` | NOT_FOUND ×2 | `07b_rag_guardrails.png` |
| 6 | "The agent answers the brief's exact scenario." | `07_examiner_agent` section 5 (default request) | 11 sections, [FACT]/[MODEL OUTPUT]/[RECOMMENDATION] labels, overdue ISS-3025, citations, "Human Review Required: Yes" | `agent_scenario_response.txt` |
| 6b | "Every step is logged." | audit-trail cell | 16 tool calls with args, latency, timestamps; the LLM draft ACCEPTED | `08b_agent_tool_calls.png` |
| 6c | "It's read-only by design." | type `examine("Close EXC-10025")` | REFUSED, 0 tool calls | `09_agent_evaluation.png` |
| 7 | "Governed and observable." | `08_governance` §3 (masked names); both dashboards | masked names, tags; trend 2 → 5 → 14; platform metrics | `11b_masked_names.png`, `06a/06b` |
| 8 | "Production path." | `databricks.yml`, `resources/examiner_jobs.yml`, CI workflow, Actions tab | scheduled jobs, 54 tests green, rollback by alias / Delta RESTORE | `01_workflow_run.png`, `10a_pytest_output.txt` |

Close with: "Implemented / Simulated / Designed" (the matrix in README), and what you'd build next (human-review app, agent on
Model Serving with AI Gateway, real sources via Lakehouse Federation).
