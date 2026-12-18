# AGENTS.md — rails-audit operating rules

`rails-audit` is a deterministic static Rails audit CLI (`Runners` -> `Normalizer` -> `Report`), with an optional `annotate` command over `findings.json`.

- Architecture and public contracts: [`docs/architecture.md`](docs/architecture.md)
- Internal pitfalls, deferred execution-tier prerequisites, and open design items: [`.agents/docs/internal-notes.md`](.agents/docs/internal-notes.md)
- Historical spike archive (read-only): `../rails-audit-spike`

## Work tracking

Work tracking lives in `.trk/` via the `trk` CLI. Orchestrator: run `trk status --json` at session start; `trk dispatch` before spawning long-running subagents and `trk resolve` on return; `trk check --strict` before session end. Subagents: do not modify anything under `.trk/`; report results in your final message.

## Standing process notes

- Prefer `codex-dispatch` for coding; consult Fable for high-stakes or untrusted-code milestones and hard forks.
- Do not expand the sandboxed execution tier (`lib/rails_audit/execution/`) without an explicit work order; read [`.agents/docs/internal-notes.md`](.agents/docs/internal-notes.md) first.
- No push or RubyGems publish without explicit approval.
