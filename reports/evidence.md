# Submission Evidence Index

Source of truth: [`benchmark.json`](benchmark.json) and [`benchmark.md`](benchmark.md), generated with `--impl student` after a fresh Zep seed.

| Evidence | Cases | Result | Required markers found |
| --- | --- | --- | --- |
| Long-term | E02, E03, E08, E09 | 4/4 PASS | `Python`; `benchmark report`, `16:00`; `BLUEBIRD-42`, `TypeScript`, `NestJS`; `LOTUS-88`, `Java`, `Spring Boot` |
| Episodic | E04, E05 | 2/2 PASS | `ClientSession`, `concurrency=20`, `ASYNC-FIX-20`; `connection churn`, `timeout threshold` |
| Semantic | E06, E11 | 2/2 PASS | `Idempotency-Key`, `max-3-retries`, `exponential-backoff`; `connection pooling`, `CONN-POOL-FIRST` |
| Mixed | E07 | 1/1 PASS | `Python`, `Idempotency-Key` |
| Privacy | delete + verify-only | PASS | `Zep user absent: True`; `Redis user keys remaining: 0` |

The privacy command output is preserved in [`privacy.md`](privacy.md). The colorful full report is available as [`benchmark.html`](benchmark.html).
