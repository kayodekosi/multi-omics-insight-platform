# Evaluation - Multi‑Omics Insight Platform

`eval/questions.jsonl` holds questions with the expected behaviour (`answer` or `refuse`). `make eval` runs them against the API and reports the pass rate and latency.

## Success targets from the proposal

- [ ] All services start automatically after a fresh cluster provision.,- [ ] A user can upload a sample dataset and receive a correct answer within 10 seconds.,- [ ] Observability dashboards show latency under defined SLO thresholds.

## Adding cases

Add one JSON object per line: `{"question": "...", "expect": "answer"}` or `{"question": "...", "expect": "refuse"}`. Keep at least 20 cases, including ones the assistant must refuse.

---
Copyright (c) 2026 Kayode Okosi.
