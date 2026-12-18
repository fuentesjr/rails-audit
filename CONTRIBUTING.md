# Contributing

This document covers development setup, testing, and tool-version pinning.

## Development setup

```sh
git clone https://github.com/fuentesjr/rails-audit
cd rails-audit
bin/setup
bundle exec rake
```

Requires Ruby `>= 3.2.0`. Use `bin/console` for an interactive Ruby prompt with the library loaded, or run the CLI against a target app:

```sh
bundle exec exe/rails-audit audit PATH/TO/RAILS/APP --output-dir /tmp/audit-out
```

## Testing

- The test suite uses Minitest via `bundle exec rake`.
- Integration tests run the real `brakeman`, `rubocop`, and `reek` binaries against fixtures under `test/fixtures/`, so a full run takes a few minutes.
- One test (`HarnessLiveTest`) is skipped unless `RAILS_AUDIT_LIVE=1` is set and Docker is running. One skip in a default run is normal.
- For a behavior change or bug fix, add or update a failing test first, then make it pass.

When adding a check or RuboCop rule, verify that it fires through the real subprocess runner (`RailsAudit::Runners`) in an end-to-end fixture test, not only through unit configuration tests. Silent no-ops are the primary failure mode this tool guards against.

## Tool-pinning contract

Analysis gems are pinned to exact versions in [`rails-audit.gemspec`](rails-audit.gemspec):

```text
brakeman 8.0.5, reek 6.5.0, rubocop 1.88.2,
rubocop-minitest 0.40.0, rubocop-performance 1.26.1, rubocop-rails 2.35.5
```

Exit-code tables, normalizer parsers, and impact or category mappings are scoped to these exact versions (see [`docs/architecture.md`](docs/architecture.md)). Before bumping any analyzer version:

1. Verify its exit-code table in [`lib/rails_audit/runners.rb`](lib/rails_audit/runners.rb).
2. Check for JSON schema changes in [`lib/rails_audit/normalizer.rb`](lib/rails_audit/normalizer.rb).
3. Update impact, confidence, and category mappings in [`lib/rails_audit/mappings.rb`](lib/rails_audit/mappings.rb) for new or renamed rules.

Keep analyzer version bumps in their own pull request, separate from feature changes.

## Pull requests

- Keep changes small and focused on one goal.
- Update documentation when CLI flags, outputs, or behavior change.
- Confirm `bundle exec rake` passes (with at most the single `RAILS_AUDIT_LIVE` skip).
- Explain the rationale in the pull request description, especially for changes to config ownership, the findings schema, or tool pins.

## Scope note

`execution-audit` is experimental and broader execution-tier work is deferred. Read [`docs/execution-audit.md`](docs/execution-audit.md) before proposing changes there.

## Code of conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md).
