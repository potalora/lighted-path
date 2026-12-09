---
name: failure-tiers
description: Use when adding error handling, fallbacks, retries, timeouts, caches, or partial-data handling to data sources, pipelines, metrics, APIs, or reports; when optimizing latency or throughput at the risk of staleness or dropped data; or when triaging missing data, NaN/parse crashes, or upstream outages.
---

# Failure Tiers

Never silently assume whether a data source, metric, cache, or SLA bar can fail open or must fail closed. Classify explicitly, confirm unstated assumptions before coding fallbacks or caches, and never disguise degraded output as complete.

## Two Tiers

| Tier | Contract | On Error / Timeout / Bad Schema / Missing Data |
|---|---|---|
| **Strict (Fail-Closed)** | Exact accuracy, completeness, freshness, or hard invariant. | Halt/reject (`5xx`/non-zero) and alert. Never substitute defaults, `0`, stale cache, shifted windows, or skipped rows. |
| **Best-Effort (Fail-Isolated)** | Degrade cleanly without cascading. | Isolate failure, emit explicit missing state (`null`/omitted — never `0` or silent imputation), and **visibly label `partial`/`stale`/`degraded` inside the output artifact itself** (never logs or chat alone). |

- **Default-Strict:** Auth/security, money/accounting, PII/PHI, and destructive writes default to **Strict** unless explicitly waived.
- **Domain-classified:** All other data sources, metrics, enrichments, caches, and performance/SLA bars vary by domain. Never infer a tier silently from a variable name.

## Procedure

1. **Emit the Tier Contract FIRST** (before writing code):

   | Component / Source / Metric | Tier | Accuracy / Freshness / SLA Bar | Basis |
   |---|---|---|---|
   | `<name>` | `Strict` \| `Best-Effort` | `<exact / max-stale / window / latency>` | `user-stated` \| `repo-spec` \| `inferred` |

2. **Pause Gate (No Code Yet):** If **any** component is `inferred` AND your change adds a fallback, stale cache, timeout-skip, row-skip, window shift, imputation, or fail-open/closed split, **STOP right after the Tier Contract and ask the user to confirm.** Output **zero code or patches** before confirmation — even if the user says *"don't ask questions, just fix it."* Never ship code first with a *"verify this assumption"* footnote.
3. **Record & Window Integrity:** On **Strict** sources, malformed rows and missing windows fail closed (never drop rows and return `status: "ok"`). On **Best-Effort** sources, skipped rows, stale reads, or missing windows must downgrade artifact status (`partial`/`stale`) and surface exact counts/windows in the output.
4. **Accuracy vs. Performance:** Fix latency on **Strict** sources without dropping data or freshness (parallelism, query/index fixes, singleflight coalescing, scaling). Never add stale caching, sampling, or timeout-drops unless the user explicitly downgrades the source to **Best-Effort** with an approved bound.
5. **Verify Both Directions:** Test at least one **Strict** failure failing closed (error, zero partial output) and any **Best-Effort** failure isolating cleanly with visible degraded labeling (never `0` or `"ok"`).

## Red Flags — STOP

- Writing `try/except: return []`, `.fillna(0)`, stale TTLs, or `skipped_records += 1` before tiers are confirmed
- Returning `status: "ok"` after dropping rows or shifting date windows
- Shipping fallback/cache code with a bottom footnote to confirm criticality

## Rationalizations to Reject

| Excuse | Reality |
|---|---|
| "Ship a safe patch now; ask them to verify at the bottom." | Unconfirmed fallbacks land in prod. Confirm the Tier Contract *before* coding. |
| "User said 'don't ask, just fix it' under a deadline." | Deadline pressure without stated tiers is when silent corruption ships. Ask in 5 lines. |
| "Skipping malformed rows keeps pipelines resilient." | A schema rename silently turns revenue into `$0` with `status: "ok"`. |
| "I noted the staleness/imputation in Slack or stderr." | Artifacts travel without chat or logs; degraded status belongs inside the artifact. |

*Optional companion:* `lighted-path` (native-first design, subtraction, anti-spiral gates, mechanical boundaries).
