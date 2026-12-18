# rails-audit

A deterministic static-analysis CLI for Rails codebases.

`rails-audit` runs a pinned toolchain (Brakeman, RuboCop with extensions, Reek, custom cops, a static schema analyzer, and a timeout resilience analyzer) against a Rails application, normalizes all tool output into a single findings schema, and writes an impact-ranked report. The CLI owns all analysis configuration so target-repository suppression rules cannot silently hide findings.

An optional `annotate` command asks the `claude` CLI for prioritization and refactoring judgment over `findings.json`. It is separate from `audit` and off by default.

## Why

Static-analysis setups often fail silently: a target's `.rubocop.yml`, an ignored Brakeman file, or a missing `db/schema.rb` turns a check into a quiet no-op that looks clean. `rails-audit` surfaces those gaps instead of swallowing them:

- **Config ownership:** The CLI supplies explicit tool configuration and overrides target-repo suppressions by default.
- **Determinism:** External analyzers are pinned to exact versions, with exit-code, impact, and category tables scoped to those versions.
- **Visible inactivity:** Missing inputs (such as absent `db/schema.rb`, missing Minitest files, or unparseable `config/database.yml`) appear under `## Warnings` in the report instead of looking clean.

## Requirements and installation

Requires **Ruby >= 3.2.0**. The target application does not need Brakeman, RuboCop, or Reek installed.

Not yet published to RubyGems. Install from source:

```sh
git clone https://github.com/fuentesjr/rails-audit
cd rails-audit
bin/setup
```

Run the CLI from the checkout with `bundle exec exe/rails-audit`.

## Usage

### `audit`

Run the static pipeline against a Rails application:

```sh
bundle exec exe/rails-audit audit PATH/TO/RAILS/APP
```

Outputs written to the current directory (or `--output-dir`):

- `findings.json` — full normalized findings and warnings across all analyzers.
- `RAILS_AUDIT_REPORT.md` — impact-ranked Markdown report.
- `raw/` — raw tool outputs for `brakeman`, `rubocop`, `reek`, `schema`, and `resilience`.

Options:

| Flag | Default | Purpose |
| --- | --- | --- |
| `--output-dir DIR` | `.` | Directory for `findings.json`, `RAILS_AUDIT_REPORT.md`, and `raw/` |
| `--max-findings N` | `500000` | In-memory finding limit before failing loudly instead of dropping findings |
| `--respect-target-config` | off | Honor the target app's `config/brakeman.ignore` instead of overriding it |

`RAILS_AUDIT_REPORT.md` opens with `## Critical & High` (up to 25 findings per category subgroup, plus an overflow count), followed by aggregate tables per category (`security`, `correctness`, `resilience`, `rails`, `performance`, `complexity`, `design`, `style`) and totals by impact and confidence.

### `annotate`

```sh
bundle exec exe/rails-audit annotate findings.json
```

Builds a truncation-safe digest (15,000-character hard cap) and sends it to `claude -p --output-format json` to write `ANNOTATIONS.md`. Requires the `claude` CLI to be installed and authenticated.

Options: `--output PATH` (default `ANNOTATIONS.md`). Uses a 180-second timeout, retries once, and writes output atomically with an unverified-second-opinion banner.

### `execution-audit` (experimental)

```sh
bundle exec exe/rails-audit execution-audit PATH/TO/RAILS/APP --i-understand-untrusted-code-runs
```

> **Experimental and unsupported.** Boots the target application inside a Docker container to run `active_record_doctor`. Unlike `audit`, output is not warranted reproducible and fails on many real applications. See [`docs/execution-audit.md`](docs/execution-audit.md) and [`SECURITY.md`](SECURITY.md).

## What it checks

`audit` runs five concurrent static analyses:

- **Brakeman (`8.0.5`):** security vulnerabilities.
- **RuboCop (`1.88.2`)** with **`rubocop-rails` (`2.35.5`)**, **`rubocop-performance` (`1.26.1`)**, and **`rubocop-minitest` (`0.40.0`):** correctness, style, Rails idiom, performance, Minitest checks, and static schema and migration cops.
- **Reek (`6.5.0`):** complexity, design, and naming code smells.
- **Schema analyzer:** parses `db/schema.rb` directly for missing primary keys, unindexed foreign keys, mismatched foreign-key types, redundant indexes, and short primary-key types.
- **Resilience analyzer and timeout cops:** audits `config/database.yml` timeouts, `Gemfile.lock` request-timeout middleware, and HTTP-client call sites without booting the app or evaluating ERB. See [`docs/resilience.md`](docs/resilience.md).
- **Size cops:** custom RuboCop rules flagging oversized models (`RailsAudit/FatModel`) and controller actions (`RailsAudit/FatControllerAction`).

## Behavior notes

- **Target RuboCop exclusions are ignored:** Because `rails-audit` supplies its own `--config`, target `.rubocop.yml` exclusions and plugin lists do not apply. The CLI's own exclusions skip only `db/schema.rb`, `bin`, `vendor`, `node_modules`, and `tmp`.
- **Zero findings does not guarantee a clean app:** Check `## Warnings` in `RAILS_AUDIT_REPORT.md`. Empty `## Warnings` with zero findings means all enabled checks ran and found nothing within static-analysis limits.
- **Target Rails versions:** Because `audit` reads Ruby files and `db/schema.rb` statically, it does not load the target's Rails version and works across Rails versions supported by the pinned parsers.
- **Exact gem pins:** Tool versions are pinned in [`rails-audit.gemspec`](rails-audit.gemspec) because exit codes, categories, and impact mappings are verified per version. See [`CONTRIBUTING.md`](CONTRIBUTING.md) before upgrading an analyzer.

## Documentation

- [`docs/architecture.md`](docs/architecture.md) — pipeline, determinism contract, findings schema, and ranking model.
- [`docs/resilience.md`](docs/resilience.md) — database, middleware, and HTTP-client timeout rules.
- [`docs/execution-audit.md`](docs/execution-audit.md) — experimental Docker execution tier and known limits.
- [`SECURITY.md`](SECURITY.md) — vulnerability reporting and trust boundaries.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — development setup, tests, and tool-pinning rules.

## License

Available as open source under the [MIT License](https://opensource.org/licenses/MIT). See [`LICENSE.txt`](LICENSE.txt).

## Code of Conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md).
