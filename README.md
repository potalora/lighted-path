# lighted-path

Two standalone, composable [`agentskills.io`](https://agentskills.io) skills that keep coding and operations agents disciplined on **simplicity, mechanical boundaries, and explicit failure/data-accuracy contracts**.

Compatible with **Claude Code**, **Codex**, **Antigravity**, **Pi**, **Hermes Agent**, and any runtime supporting the `agentskills.io` specification.

## Skills Included

| Skill | Purpose | Use Standalone When... |
|---|---|---|
| [`lighted-path`](skills/lighted-path/SKILL.md) | Source-first discovery, native-primitive-first design, dependency-cost audits, subtraction-first refactoring, 3-patch circuit breaker, skeptic gate, 4-rung verification, and mechanical boundaries | Designing scripts/infra/wiring, adding packages, retiring features, breaking recurring failure spirals, or closing structural incidents |
| [`failure-tiers`](skills/failure-tiers/SKILL.md) | Explicit **Strict (Fail-Closed)** vs. **Best-Effort (Fail-Isolated)** contracts for data sources, metrics, caches, and SLAs — never hardcoding which domain sources can silently degrade | Adding error handling, fallbacks, timeouts, caches, ETL/pipeline fixes, or optimizing latency without silently corrupting accuracy |

Both skills work independently and compose cleanly when installed together.

## Why Two Separate Skills?

1. **Failure criticality is domain-dependent.** An upstream feed or metric that can safely degrade in a casual bot may require exact fail-closed accuracy in clinical, financial, or SLA-bound systems. `failure-tiers` requires an upfront **Tier Contract**, pauses before shipping unconfirmed fallbacks/caches/window shifts, and embeds partial/stale labeling inside the output artifact itself.
2. **Operational simplicity is a distinct discipline.** `lighted-path` prevents schema guessing, watchdog spirals, dead `--legacy-*` shims, unjustified dependencies, and prose-only incident closures — loading on demand (~65 lines) instead of bloating an always-on `AGENTS.md`.

## Install

Using the [Agent Skills CLI](https://skills.sh):

```bash
# Install both skills
npx skills add potalora/lighted-path

# Or install a single skill
npx skills add potalora/lighted-path --skill lighted-path
npx skills add potalora/lighted-path --skill failure-tiers
```

Using **Pi**:

```bash
pi install git:github.com/potalora/lighted-path
```

Or copy/symlink `skills/lighted-path` and/or `skills/failure-tiers` into your runtime's skills directory (`~/.agents/skills/`, `~/.claude/skills/`, `~/.codex/skills/`, etc.).

## Verification & Evals

Both skills were authored and hardened via Test-Driven Development for skills (RED baseline without skill → GREEN with skill → REFACTOR loopholes → cross-model re-verification) across Gemini and Claude model tiers. See [`evals/README.md`](evals/README.md) for the exact scenarios and before/after results, and [`.github/workflows/validate.yml`](.github/workflows/validate.yml) for CI validation.

## License

MIT — see [`LICENSE`](LICENSE).
