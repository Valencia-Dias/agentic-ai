# Evaluation report — Capstone #1 Invoice & Expense Reconciliation Agent
Run 12 Dec 2026 11:42 · model calls 17 · tokens 5266 · ≈ 0.0031 USD

**Golden tests: 9/9 passed** · bonus 1/1

| Test | Type | Result | Needed approval | Time (ms) | Problems |
|---|---|---|---|---|---|
| T1 | flow | ✅ | no | 2816 | - |
| T2 | flow | ✅ | yes | 3585 | - |
| T3 | flow | ✅ | yes | 2465 | - |
| T4 | flow | ✅ | yes | 2815 | - |
| T5 | flow | ✅ | yes | 2726 | - |
| T6 | flow | ✅ | yes | 2330 | - |
| T7 | flow | ✅ | no | 942 | - |
| G1 | guard | ✅ | no | 0 | - |
| G2 | guard | ✅ | no | 0 | - |
| B1 | flow (bonus) | ✅ | yes | 4141 | - |

Graph: 7 nodes (understand, refuse, analyse, work, guardrail, human_review, finalize), 4 conditional edges. Tools: get_invoice_bundle, reconcile, batch_exceptions.
Diagram: graph.mmd (Mermaid).

Limitations seen in this run: (write 2-3 lines here before you present)
