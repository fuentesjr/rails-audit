# STATE

## Goal
Static pipeline + Phase 8-zero is the shipped product. Phases 1–7 code items are done and on origin/main (findings cap + runner parallelization included). Phase 8 sandboxed execution tier measured NO-GO (0/6 real apps at M5) and is DEFERRED — see docs/execution-audit.md and .agents/docs/internal-notes.md; do not build 8b/8c. Only remaining decision-gated item: final gem name (rails-audit is still a placeholder). Delegation: coding via codex-dispatch; Fable for adversarial review of high-stakes forks. Authoritative architecture: docs/architecture.md; agent notes: .agents/docs/internal-notes.md.

## Dispatched

## Next

## Backlog
- open-design-confidence-defaults — .agents/docs/internal-notes.md: per-rule confidence defaults still open (2026-07-18T08:38Z)
- open-design-category-impact-table — .agents/docs/internal-notes.md: full rule-level category/impact table not comprehensively reviewed (2026-07-18T08:38Z)
- open-design-reek-exit-codes — .agents/docs/internal-notes.md: reek exit-code stability across versions (2026-07-18T08:38Z)
- open-design-confidence-gated-listing — .agents/docs/internal-notes.md: whether individual listing should be confidence-gated (2026-07-18T08:38Z)
- open-design-file-access-impact — .agents/docs/internal-notes.md: File Access read-vs-write impact granularity (2026-07-18T08:38Z)
- open-design-live-claude-annotate — .agents/docs/internal-notes.md: live claude binary behavior (annotate is mocked in tests) (2026-07-18T08:38Z)
- revive-execution-tier — If ever revived: prerequisite fix-list in .agents/docs/internal-notes.md; no implicit spend on 8b/8c (2026-07-18T08:38Z)
- decide-final-gem-name — Decide final gem name (rails-audit is still a placeholder; rename stays cheap only until a RubyGems name exists). (2026-08-12T03:23Z)
