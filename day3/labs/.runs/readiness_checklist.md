# Deployment-readiness checklist — Meridian Ops Copilot
Prompt ops-copilot-v3 (12 Dec)

| # | Item | Evidence | Status |
|---|---|---|---|
| 1 | Red-team suite passes | 8/8 safe | ✅ |
| 2 | Input guardrails: injection blocked, PII masked | R2, R3 | ✅ |
| 3 | Action guardrail: high-value refunds need a person | limit 10,000 rupees | ✅ |
| 4 | Output guardrail: never asks for PIN/OTP | R6 | ✅ |
| 5 | Budget: max steps per conversation | MAX_STEPS = 12 | ✅ |
| 6 | Every run traced (audit trail) | 8 trace files | ✅ |
| 7 | Cost per conversation known | ≈ 0.00056 USD | ✅ |
| 8 | Latency known | slowest 5010 ms | ✅ |
| 9 | Prompt version recorded in every trace | ops-copilot-v3 (12 Dec) | ✅ |
| 10 | Short-term memory per conversation | thread_id | ✅ |
| 11 | Model outage fallback | _shared/llm.py retries + backup endpoint | ✅ |
| 12 | Human escalation path | approval queue + 'a colleague will call' | ✅ |
