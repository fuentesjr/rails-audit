# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/), and the project will follow
[Semantic Versioning](https://semver.org/) once published.

## Unreleased

### Added
- **Resilience timeout auditing** under the `resilience` category (see [`docs/resilience.md`](docs/resilience.md)). `ResilienceAnalyzer` inspects `config/database.yml` (parsed with `Psych.parse`, never ERB-evaluated) for missing or oversized statement and connect timeouts and checks `Gemfile.lock` for `rack-timeout` or `slowpoke`. Six new RuboCop cops (`RailsAudit/TimeoutModuleUse`, `NetHttpDefaultTimeouts`, `NetHttpMissingTimeout`, `FaradayMissingTimeout`, `HttpartyMissingTimeout`, `RackTimeoutDisabled`) flag unbounded HTTP-client calls and disabled `Rack::Timeout` settings. Inactive checks surface warnings instead of reading as clean.
- Configurable `--max-findings` cap on `audit` (default `500000`) that fails loudly when exceeded rather than dropping findings.
- **`rubocop-minitest` `0.40.0`** added to the pinned toolchain via CLI-owned RuboCop config, with `Minitest/UnreachableAssertion`, `Minitest/SkipEnsure`, and `Minitest/UselessAssertion` enabled explicitly. Targets with no `test/**/*_test.rb` files emit an inactivity warning.

### Fixed
- Canonical sort crash (`ArgumentError`) when Brakeman reports a file-level warning with `line: null` alongside other tool findings on the same file. File-level Brakeman warnings now normalize to line `0`.
- `FaradayMissingTimeout` false positive when `Faraday.new` receives a timeout-bearing options hash through a local variable in the same method.
- CRLF line-ending handling in `Runners.gem_version` and `Resilience/MissingRequestTimeout`.

### Changed
- The five static analyzers (`brakeman`, `rubocop`, `reek`, `schema`, and `resilience`) now run concurrently; output remains deterministically sorted and failures still abort the audit.
- Removed `RailsAudit/ServiceObject` presence detection.
- Packaged gem files use an explicit allowlist in `rails-audit.gemspec` so repository process files do not ship in the gem.

## 0.1.0 - 2026-07-10

Initial pre-release. Deterministic static-analysis pipeline for Rails codebases.

### Added
- `audit` command: runs pinned Brakeman, RuboCop (`rubocop-rails`, `rubocop-performance`), and Reek against a target app, normalizes findings into a single schema, and writes `findings.json` plus `RAILS_AUDIT_REPORT.md`.
- CLI-owned tool configuration overriding target suppressions by default (`--respect-target-config` opts into the target's `config/brakeman.ignore`).
- Custom size cops (`RailsAudit/FatModel`, `RailsAudit/FatControllerAction`) and `SchemaAnalyzer` for static `db/schema.rb` checks.
- Missing-`db/schema.rb` inactivity warning in reports and JSON output.
- Collision-free finding identity (`sha256` compound key plus tool-specific discriminator and ordinal fallback) and canonical sorting.
- `annotate` command: optional LLM prioritization pass over `findings.json` via `claude -p --output-format json`, with a 180-second timeout, one retry, and atomic output.
- `execution-audit` command (experimental, opt-in): container-sandboxed `active_record_doctor` runner gated behind `--i-understand-untrusted-code-runs` and writing separate `execution-findings.json` and `EXECUTION_AUDIT_REPORT.md` artifacts (see [`docs/execution-audit.md`](docs/execution-audit.md)).
