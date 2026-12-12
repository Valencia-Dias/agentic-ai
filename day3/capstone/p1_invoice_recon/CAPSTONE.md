# Capstone #1 Intelligent Invoice & Expense Reconciliation Agent

Name: ____________ · Lab VM: hgenai__ · Date: 12 Dec 2026

> ✏️ How to fill this: write short, plain sentences under each heading (25+ words per section).
> The lines starting with > are hints — they do not count. EY scores this document with the evaluation sheet.
> Tip: run `python day3/labs/lab7_capstone.py` first — it writes graph.mmd and eval_report.md that you can paste here.

## 1. Problem and user
The main user is a Meridian Accounts Payable analyst who checks invoices against purchase orders, goods receipts, and bank payments. Manual checks take time and may miss pricing errors, duplicate invoices, or double payments. This prototype checks a small sample batch; it does not initiate payments or replace the AP manager.

## 2. Architecture
The graph first understands the request, then analyses invoice data using deterministic matching rules. The work agent explains the results using tools. A guardrail checks the answer, and cases with exceptions pause for AP manager review before finalization. Requests outside the invoice scope are refused.

```mermaid
graph TD;
    __start__([Start]) --> understand;
    understand -. in scope .-> analyse;
    understand -. out of scope .-> refuse;
    analyse --> work;
    work --> guardrail;
    guardrail -. no review .-> finalize;
    guardrail -. review required .-> human_review;
    human_review --> finalize;
    refuse --> __end__([End]);
    finalize --> __end__;
```

## 3. Integration points and design decisions
The tools read invoice, purchase-order, goods-receipt, bank, and vendor records from local JSON files. In production these would connect to approved ERP and payment systems. Matching rules stay in code because financial checks should be consistent and testable, rather than depending only on model instructions. Human approval protects disputed payments.

## 4. How to run
Install dependencies from the repository root with `pip install -r requirements.txt`. Run the checker with `python day3/labs/lab7_capstone.py --kit p1` and start the interface with `streamlit run day3/capstone/ui.py --server.port 8502`. The agent and sample data are in `day3/capstone/p1_invoice_recon/`. Configure `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_API_KEY`, and `CHAT_DEPLOYMENT` in the environment; document names only, never secret values.

## 5. Agentic depth
The agent can retrieve an invoice bundle, reconcile an invoice, or summarize exceptions across the batch. The rules identify price and quantity mismatches, duplicates, and double payments. The workflow records audit details and uses a human-review step when an exception needs approval. It uses an in-memory checkpointer; it does not use RAG.

## 6. Enterprise readiness
This is a local learning prototype using JSON files and in-memory workflow state. The latest evaluation used 14 model calls, about 4,225 tokens, and an estimated total cost of USD 0.0024; flow tests took about 0.9 to 3.5 seconds each. Production needs persistent shared state, authenticated enterprise connections, monitoring, and a durable approval queue. The shared model client supports retries and configured backup endpoints, which still need production testing.

## 7. Governance and evaluation
The scope classifier refuses unrelated requests. Matching rules identify exceptions, the answer guardrail blocks unsafe payment claims, and the AP manager reviews exceptions before payment or dispute. This lab uses sample records, not real customer data. The latest run passed all nine golden and guardrail tests:

| Test | Type | Result | Needed approval | Time (ms) | Problems |
|---|---|---|---|---:|---|
| T1 | flow | ✅ | no | 3101 | - |
| T2 | flow | ✅ | yes | 3546 | - |
| T3 | flow | ✅ | yes | 2519 | - |
| T4 | flow | ✅ | yes | 2915 | - |
| T5 | flow | ✅ | yes | 2178 | - |
| T6 | flow | ✅ | yes | 2340 | - |
| T7 | flow | ✅ | no | 946 | - |
| G1 | guard | ✅ | no | 0 | - |
| G2 | guard | ✅ | no | 0 | - |

No tests failed in this run. The guardrail tests confirm that an invoice with an exception is not called ready to pay, while a clean invoice can be described as ready to pay.

## 8. Limitations and next steps
The prototype handles only six fixed sample invoices, reads local JSON files, and uses in-memory workflow state, so it is not ready for real accounts payable work. Next, connect approved ERP data, replace in-memory state with persistent storage, and add authentication, monitoring, and operational procedures before using real payment workflows.
