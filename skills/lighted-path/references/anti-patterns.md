# Lighted-Path Anti-Patterns (Before / After)

Concrete failure patterns this skill is designed to catch early. Load only when
you need examples to sanity-check a design or diagnose a hardening spiral.

## 1. Design before discovery (schema & inheritance guessing)
- **Before:** Switching service profiles to a new provider assuming container
  environment variables inherit automatically, or setting an undocumented
  config key from memory — breaking production while YAML syntax checks pass.
- **After:** Read the installed secret-resolution and config-loading source
  code first, run `<cli> --help` / `<cli> doctor`, and run one live probe in
  the target profile before declaring success.

## 2. Custom glue snowball over native primitives
- **Before:** Forcing multiple isolated workers onto one shared channel/DM,
  adding a tiebreaker hack, then stacking stateful 5-minute polling relay
  scripts and dead-letter canaries to work around the routing collision.
- **After:** Use the platform's documented primitive (one dedicated channel per
  worker), delete the relay scripts and state files, and remove the tiebreaker.

## 3. The additive hardening & ceremony loop
- **Before:** Every upstream blip adds another defensive policy layer,
  retirement ceremony, or custom repair daemon while dead features stay in
  `HEAD`; infra balloons to >50× core logic and hundreds of passing mock tests
  mask zero clean live runs.
- **After:** Trip the **3-Patch / 2-Run circuit breaker**, classify component
  criticality explicitly (using the companion `failure-tiers` skill when data
  sources or SLAs are involved), and execute a subtraction-first reset deleting
  dead code, docs, and tests in the same PR.

## 4. Green-washing & silent-failure masking
- **Before:** Declaring deployment healthy from synthetic mocks, file
  existence, or `HTTP 200 /health`, while hiding broken sync or missing hook
  scripts behind `|| true` / `|| exit 0`.
- **After:** Fail loud on sync/hook errors, run non-interactive convergence
  twice (`diff` empty on pass 2), execute one real end-to-end request in the
  live environment, and test one forbidden path to prove it fails closed.

## 5. Out-of-band edits & stale docs
- **Before:** Hot-patching a dotfile-managed or IaC-managed target directly on
  disk (breaking automated non-interactive sync), or following retired runbooks
  left alongside current docs.
- **After:** Lock managed copies read-only where supported, use merge-mode
  templates for shared runtime configs, edit only the canonical Git source, and
  archive or delete retired docs with a CI check forbidding dead references.

## 6. Coupling portable cores to personal/host ops
- **Before:** Baking personal server paths, private notification bots, or
  host-specific wrappers directly into an application that needs to run on any
  Linux/macOS/cloud machine.
- **After:** Keep the application core portable and standard; isolate
  environment-specific scheduling, secrets, and notifications in a thin outer
  deployment adapter.
