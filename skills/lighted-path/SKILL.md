---
name: lighted-path
description: Use when proposing custom scripts, wrappers, daemons, or >100 LOC of glue; when adding dependencies or changing infra, Docker, CI, cron, or wiring; when retiring features or triaging 2-3 consecutive live failures; or when closing a structural incident or verifying infra/workflow changes.
---

# Lighted Path

Prefer stock, declarative primitives over bespoke glue; inspect live code and CLIs before designing; delete dead scope instead of layering shims; break patch spirals early; replace prose warnings with mechanical boundaries; and verify real end-to-end outcomes before reporting done.

## 1. Source-First Discovery

- Read installed source, `<cli> --help`, and live configs before proposing flags, schemas, or architecture — never guess defaults.
- Grep live callers (code, CI, crons, scripts, configs) before renaming or deleting.
- Never mask errors (`|| true`, `|| exit 0`, silent swallows).

## 2. Simplicity, Subtraction & Anti-Spiral Gates

1. **Native-primitive-first:** Name the stock primitive in the tool, OS, or runtime (`flock`, `systemd`, `rsync --timeout`, Docker `:ro`, stdlib, GitHub rulesets) and state concretely why it fails before writing custom glue (`>100 LOC`).
2. **Dependency-cost gate:** Before adding any dependency, emit a compact cost table covering `package`, `install size`, `runtime/model weight`, `transitive deps`, and `pin burden`. Prefer stdlib or existing deps for small needs; pause for opt-in if cost/benefit is weak.
3. **Subtraction-first:** When retiring a feature, grep callers and delete obsolete code, flags, tests, docs, and automation in the same change. Never add compatibility shims, `--legacy-*` flags, or "delete in a follow-up PR" plans unless the user explicitly chooses a dual-run after seeing its maintenance cost.
4. **3-Patch / 2-Run circuit breaker:** After 2–3 consecutive live failures, >2 fixup patches in a row, or when infra/glue exceeds 5× core logic, **STOP patching symptoms.** Do not add another wrapper or watchdog; name the boundary flaw and propose a deletion/simplification reset using stock primitives.
5. **Scale proportionality:** Size architecture to the stated or repo-evidenced scale; never build multi-tenant control planes or custom repair daemons unprompted.

## 3. Fresh-Context Skeptic Gate (Narrow Trigger)

Whenever a change adds `>100 LOC` glue, **adds any dependency**, modifies infra/wiring (Docker, CI, systemd, hooks, cron, MCP), or closes an incident via docs/config, run **one fresh read-only critic subagent** — or include a labeled **Skeptic Audit** block if your runtime lacks subagents — answering three questions before implementing:
1. *Does a built-in feature or standard library already do this at lower weight?*
2. *What breaks live or silently hides errors?*
3. *What can be deleted instead — or is this a prose band-aid over a missing mechanical lock?*

## 4. 4-Rung Verification Ladder & Outcome Discipline

Never report infra, wiring, or workflow work done on static/unit checks alone, and never cite test totals or review counts as delivery proof:
1. **Static & schema:** lint, typecheck, syntax/unit checks.
2. **Clean convergence:** idempotent non-interactive build/apply with zero drift.
3. **Live execution:** real run in target context with real payload and clean logs.
4. **Negative & blast-radius:** prove at least one forbidden or error path fails closed cleanly.

## 5. Incident-to-Boundary Rule

Every structural wiring or ops incident must produce **one permanent mechanical boundary** (OS permissions, Docker `:ro` mount, `.gitignore` + CI/branch ruleset, schema check, regression test) — never close it with *"never do X"* prose in `README`/`AGENTS.md`/`CONTRIBUTING.md`.

Close every incident or wiring bug with two exact lines:
- `Mechanical boundary:` `<exact lock preventing recurrence, or why none is possible>`
- `Net complexity:` `<stock primitive used + LOC added/deleted>`

If `Mechanical boundary:` is only a docs edit, STOP, implement the real lock first, and delete redundant prose.

## Red Flags — STOP

- Layering a watchdog/reconciler/wrapper onto a script that already failed 2–3 times
- Keeping `--legacy-*` shims or untouched old tests "just in case" after migration
- Adding packages without a dependency-cost table and Skeptic Audit
- Closing a config/secrets incident with Markdown warnings and unit-test counts

## Rationalizations to Reject

| Excuse | Reality |
|---|---|
| "Add the watchdog now; fix the root script later." | Layering glue on a 3-run failure compounds failures. Hit the circuit breaker and reset. |
| "Keep a shim so this PR stays low-risk." | Shims rot and preserve dead tests/docs. Grep callers, delete together, use `git revert` for rollback. |
| "Pulling in a schema library makes it enterprise-grade." | Audit size, transitives, and stdlib first; justify every dependency. |
| "Document 'never do X' in AGENTS.md / CONTRIBUTING.md." | Prose warnings rot under pressure. Lock the boundary in Docker/OS/Git/CI first. |

For anonymized before/after examples, see [references/anti-patterns.md](references/anti-patterns.md).
*Optional companion:* `failure-tiers` (classifying whether data sources, metrics, caches, or SLAs fail closed vs. degrade gracefully).
