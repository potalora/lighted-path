# lighted-path

A lean, cross-agent [`agentskills.io`](https://agentskills.io) skill that
prevents **schema guessing, overengineering spirals, silent wiring failures,
and green-washed verification** across coding and operations agents.

Compatible with **Claude Code**, **Codex**, **Antigravity**, **Pi**,
**Hermes Agent**, and any agent supporting the `agentskills.io` specification.

## Why a skill (and not a 500-line `AGENTS.md`)?

Empirically, bloated always-on instruction files dilute adherence and add >20%
token overhead while agents *still* guess schemas, pile on custom wrappers, and
declare victory on green unit mocks.

`lighted-path` separates concerns cleanly:
1. Keep your global `AGENTS.md` lean (a 1-line pointer to `lighted-path`).
2. Load [`skills/lighted-path/SKILL.md`](skills/lighted-path/SKILL.md) (~60
   lines) on demand right before designing architecture, editing configs/infra,
   adding dependencies, writing >100 LOC of glue, or debugging recurring
   failures.
3. Convert every real incident into an automated test/linter assertion rather
   than more prose.

## What's inside

- **Discover before designing:** Read installed source, `<cli> --help`,
  lockfiles, and live configs first; respect canonical ownership; grep callers
  before deleting; never mask errors with `|| true` / `|| exit 0`.
- **Simplicity, subtraction & circuit breakers:** Native-primitive-first gate,
  dependency-cost gate, subtraction-first deletion of dead scope, the **3-Patch
  / 2-Run circuit breaker**, and **Tier-1 vs. Tier-2 failure & scale
  proportionality** (including separating portable app cores from thin
  deployment adapters).
- **Outcome-over-ceremony & 4-rung verification:** Static/schema → real
  non-interactive convergence → live execution in the target environment →
  negative boundary check.
- **Incident-to-assertion rule:** Turn real failures into permanent automated
  checks instead of prompt bloat.

Optional anonymized before/after examples live in
[`skills/lighted-path/references/anti-patterns.md`](skills/lighted-path/references/anti-patterns.md)
so the core `SKILL.md` stays tiny.

## Install

### Standard `agentskills.io` layout (`~/.agents/skills`)

Clone and symlink into `~/.agents/skills/` (natively discovered by **Codex**,
**Pi**, **Antigravity**, and **Hermes** via `skills.external_dirs`):

```bash
git clone https://github.com/potalora/lighted-path.git ~/.local/share/lighted-path
mkdir -p ~/.agents/skills
ln -s ~/.local/share/lighted-path/skills/lighted-path ~/.agents/skills/lighted-path
```

For **Claude Code** (preserving `~/.claude/skills/` as a real directory):

```bash
mkdir -p ~/.claude/skills
ln -s ~/.local/share/lighted-path/skills/lighted-path ~/.claude/skills/lighted-path
```

For **Hermes Agent**, point `skills.external_dirs` at a single root containing
your shared skills:

```bash
hermes config set skills.external_dirs '["~/.agents/skills"]'
```

*(Once public, this repo also supports `npx skills add potalora/lighted-path`.)*

### Recommended 1-line always-on trigger in global `AGENTS.md`

```markdown
- **Lighted path.** Before proposing custom scripts/services or >100 LOC, verify installed source/CLI `--help` and name what stock primitive fails; consult the `lighted-path` skill before infra/config/architecture changes or after 2+ consecutive failures.
```

## Layering private org or personal ops

Keep this skill generic and clean. Store team- or host-specific ownership
tables, runbooks, and internal deployment deltas in a separate private skill or
repo overlay rather than forking personal paths into `lighted-path`.

## License

[MIT](LICENSE)
