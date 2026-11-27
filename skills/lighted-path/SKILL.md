---
name: lighted-path
description: >
  Prevent overengineering, schema guessing, and silent wiring bugs across
  coding and ops agents. Use before triaging failed services/crons/syncs,
  designing architecture, changing infrastructure or configs, adding
  dependencies, writing custom scripts or wrappers (>100 LOC), retiring
  features, or debugging recurring workflow failures.
---

# Lighted Path

Prefer standard, built-in primitives over custom glue. Verify against real
installed code and live targets, delete dead scope instead of layering shims,
and prove end-to-end outcomes before reporting done.

## 1. Discover before designing
1. **Read installed truth first:** Inspect actual installed source, `<cli> --help`,
   schemas, lockfiles, and live configs before proposing flags, keys, or
   architecture. Never assume upstream behavior or default inheritance from
   memory.
2. **Respect canonical ownership:** Edit the declarative source of truth (Git,
   IaC, config templates), never generated, synced, or manager-owned targets
   out of band.
3. **Grep callers before deleting or renaming** any helper, script, config key,
   or directory.
4. **Never mask failures:** Avoid `|| true`, `|| exit 0`, or opaque wrappers
   that hide real errors in sync, cron, hook, backup, or deployment paths.

## 2. Simplicity, subtraction & circuit breakers
1. **Native-primitive-first gate:** Before proposing custom scripts, wrappers,
   relays, reconcilers, or >100 LOC of glue, name the stock/upstream primitive
   or a high-quality, well-adopted off-the-shelf tool/library (within §2.2
   dependency weight) and prove why it fails. If one works, use it and delete
   obsolete glue.
2. **Dependency-cost gate:** Before adopting a new package, runtime, or
   service, surface install size, runtime weight, transitive deps, model
   weights, and pin burden; pause for opt-in if cost/benefit is weak.
3. **Subtraction-first:** When retiring or replacing scope, delete obsolete
   code, flags, tests, docs, and automation in the same change — never preserve
   dead scope behind compatibility shims or retirement ceremonies unless
   explicitly requested.
4. **3-Patch / 2-Run circuit breaker:** If the same workflow fails 2–3
   consecutive live runs, triggers >2 fixup PRs in a row, or infra/glue
   exceeds 5× core logic, STOP patching symptoms. Name the boundary or
   abstraction flaw and propose a deletion/simplification reset.
5. **Failure-tier & scale proportionality:**
   - **Tier-1 invariants** (money/accounting, security/privacy, destructive
     state): fail closed.
   - **Tier-2 best-effort inputs** (external enrichment, flaky public feeds, UI
     hints): isolate and skip cleanly without cascading across unrelated work.
   - Match architecture to the actual target audience and scale; keep portable
     app cores standard and decoupled from host-specific deployment adapters.
6. **Fresh-context skeptic gate (narrow trigger):** Before implementing a new
   script/service (>100 LOC glue), adding a dependency, changing infra/wiring,
   or fixing an alert via docs/config, run one fresh read-only critic subagent
   using the client's native delegation tool with only the proposed plan/diff
   and 3 questions: (1) *Does a built-in feature or well-adopted off-the-shelf
   tool/library already do this (with reasonable dependency weight)?* (2) *What
   breaks live or silently hides errors?* (3) *What can be deleted instead — or
   is this a prose band-aid over a missing mechanical lock?* Address or surface
   objections verbatim before implementing.

## 3. Outcome-over-ceremony & 4-rung verification
Never treat unit-test counts, verification markdown, or multi-agent review
volume as delivery proof. Scale depth to blast radius; require Rungs 3–4 for
any wiring, auth, sync, hook, or runtime change:
1. **Static & schema:** linters, schema checks, unit tests.
2. **Non-interactive convergence:** clean build/apply/deploy with no manual
   prompts (`--no-tty`, idempotent second run).
3. **Live execution:** exercise the real code path in the real target
   environment (not mocks or HTTP 200 status checks alone).
4. **Negative boundary check:** prove at least one forbidden or failure path
   fails closed cleanly.

## 4. Incident-to-boundary rule & 2-line closing check (no prose band-aids)
Never close a structural wiring or ops bug with a prose warning plus an
"optional hardening" footnote. Turn every real incident into one permanent
mechanical boundary or automated assertion (OS/container read-only mount,
branch ruleset, schema test, linter, or CI check), then delete redundant prose.
When closing any alert or wiring bug, report two short lines:
- `Mechanical boundary:` lock added to prevent recurrence (or why none exists).
- `Net complexity:` built-in/library primitive used + LOC added/deleted.

If `Mechanical boundary` is docs/Markdown only, stop and propose the real lock
first before closing.

For anonymized before/after examples, see [references/anti-patterns.md](references/anti-patterns.md).
