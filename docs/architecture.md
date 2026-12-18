# Architecture

`rails-audit` runs a deterministic static-analysis pipeline over a Rails codebase and separates optional LLM prioritization into a second command.

## Pipeline

```text
target directory
  |
  +--> Brakeman (subprocess) --------+
  +--> RuboCop + extensions + cops --+
  +--> Reek (subprocess) ------------+--> Normalizer --> findings.json
  +--> SchemaAnalyzer (in-process) --+                       |
  +--> ResilienceAnalyzer (in-proc) -+                       +--> Report -> RAILS_AUDIT_REPORT.md
                                                             |
                                                             +--> (optional) annotate -> ANNOTATIONS.md
```

`CLI#run_pipeline` runs the five static analyses concurrently on separate threads and joins every thread before propagating the first failure. The `annotate` command reads `findings.json` separately so static audits incur no LLM latency or API calls.

## Configuration ownership and tool pinning

`rails-audit` pins its analysis tools to exact gem versions in [`rails-audit.gemspec`](../rails-audit.gemspec) and reads installed versions from `Gemfile.lock` rather than running `--version` subprocesses:

| Gem | Pinned version |
| --- | --- |
| `brakeman` | `8.0.5` |
| `reek` | `6.5.0` |
| `rubocop` | `1.88.2` |
| `rubocop-minitest` | `0.40.0` |
| `rubocop-performance` | `1.26.1` |
| `rubocop-rails` | `2.35.5` |

Runners supply CLI-owned configuration so target suppression files cannot silence checks by default:

- **Brakeman:** Runs with `-i <empty-ignore.json>` unless `--respect-target-config` is set. Writes JSON via `-o`.
- **RuboCop:** Runs with `BUNDLE_GEMFILE` pointed at this repository's `Gemfile`, `--config config/rails_audit/rubocop.yml`, and `--require lib/rails_audit/cops.rb`. [`config/rails_audit/rubocop.yml`](../config/rails_audit/rubocop.yml) loads `rubocop-rails`, `rubocop-performance`, and `rubocop-minitest` via `plugins:` and excludes only generated and vendored paths (`**/db/schema.rb`, `**/bin/**/*`, `**/vendor/**/*`, `**/node_modules/**/*`, `**/tmp/**/*`). Writes JSON via `--out`.
- **Reek:** Runs with `--format json`. Because Reek writes JSON to stdout with no `--out` option, `Runners.reek` writes captured stdout to `raw/reek.json` before `Normalizer` parses it.

Each subprocess runner checks exit codes against `Runners::EXIT_CODES`:

| Tool | Clean exit code | Findings exit code |
| --- | --- | --- |
| `brakeman` | `0` | `3` |
| `rubocop` | `0` | `1` |
| `reek` | `0` | `2` |

Any other exit code raises `RailsAudit::Error` (or `Runners::MissingOutputError` when RuboCop exits unexpectedly without writing JSON) with captured stderr.

## Determinism contract

For a given target commit and pinned toolchain, `audit` guarantees the same set of normalized findings:

- `Normalizer.document` strips `runtime_s` from tool summaries.
- `Normalizer.canonical_sort` sorts `findings` by `[file, start_line, tool, rule]`.
- Raw subprocess order and wall-clock duration are excluded from comparability guarantees.

## Findings schema

`findings.json` contains a single JSON object produced by `Normalizer.document`:

```json
{
  "target": "/path/to/app",
  "toolchain": { "ruby": "4.0.1", "bundler": "4.0.12" },
  "tools": [
    { "name": "brakeman", "version": "8.0.5", "raw_count": 12, "exit_code": 3 }
  ],
  "warnings": [],
  "findings": [
    {
      "id": "0123456789abcdef",
      "native_fingerprint": "01fb4692...",
      "tool": "brakeman",
      "rule": "SQL Injection",
      "category": "security",
      "impact": "critical",
      "confidence": "high",
      "message": "Possible SQL injection",
      "location": {
        "file": "app/models/user.rb",
        "start_line": 42,
        "end_line": 42,
        "column": null,
        "lines": null
      },
      "context": { "class": "User", "method": "search" }
    }
  ]
}
```

Identity and location rules:

- **Compound identity:** `Finding.identity` computes `sha256(tool|rule|file|start_line|column|discriminator)[0, 16]`. `native_fingerprint` is preserved for cross-referencing raw Brakeman output and is not used for `id`.
- **Collision handling:** Reek passes `smell["name"]` as `discriminator`; `SchemaAnalyzer` and `ResilienceAnalyzer` supply rule-specific discriminators. `Normalizer.ensure_unique_ids` appends deterministic ordinals (`|1`, `|2`, ...) when multiple findings still share an `id`.
- **Location normalization:** Paths in `location.file` are relative to the target root. Brakeman file-level warnings with `line: null` normalize to `start_line: 0` and `end_line: 0`. Reek smells spanning more than two distinct lines populate `location.lines` in ascending order; all other findings set `location.lines` to `null`.

## Ranking and taxonomy

`RailsAudit::Mappings` separates `impact` (`critical`, `high`, `medium`, `low`, `info`) from `confidence` (`high`, `medium`, `low`). Reports rank findings by `impact` and display `confidence` alongside each finding without demoting `impact`.

`Report::CATEGORY_ORDER` orders report sections as:

```text
security, correctness, resilience, rails, performance, complexity, design, style
```

Default mapping summary (`lib/rails_audit/mappings.rb` is authoritative):

| Source rules | Category | Impact | Confidence |
| --- | --- | --- | --- |
| Brakeman SQL, Command, RCE, Deserialization, XSS | `security` | `critical` | Mapped from Brakeman (`High`, `Medium`, `Weak`) |
| Brakeman Mass Assignment, Open Redirect, File Access, unmapped rules | `security` | `high` | Mapped from Brakeman |
| RuboCop `Security/*` | `security` | `high` | `medium` |
| RuboCop `Lint/*` | `correctness` | `high` | `medium` |
| Enabled `Minitest/*` correctness cops (`UnreachableAssertion`, `SkipEnsure`, `UselessAssertion`) | `correctness` | `high` or `medium` | `medium` |
| RuboCop `Metrics/*`, `RailsAudit/FatModel`, `RailsAudit/FatControllerAction` | `complexity` | `medium` | `medium` |
| RuboCop `Rails/*` schema and migration overrides | `rails` | `high` or `medium` | `medium` |
| RuboCop `Rails/*` (default) and `Performance/*` | `rails` or `performance` | `low` | `medium` |
| RuboCop `Style/*`, `Layout/*`, `Naming/*`, `Minitest/*` (default) | `style` | `info` | `medium` |
| Reek complexity smells (`TooManyStatements`, `FeatureEnvy`, `LargeClass`, ...) | `complexity` | `medium` | `medium` |
| Reek design smells (`DuplicateMethodCall`, `UtilityFunction`, `NilCheck`, ...) | `design` | `low` | `medium` |
| Reek naming smells (`IrresponsibleModule`, `Uncommunicative*`) | `style` | `info` | `medium` |
| `Schema/*` rules | `rails` or `performance` | `high`, `medium`, or `low` | `high` or `medium` |
| `Resilience/*` and `RailsAudit/*` timeout rules | `resilience` | `high`, `medium`, or `info` | `high`, `medium`, or `low` |

## Built-in analyzers and custom cops

`SchemaAnalyzer` parses `db/schema.rb` into `SchemaModel` without loading Rails or connecting to a database:

- `Schema/TableWithoutPrimaryKey`
- `Schema/MismatchedForeignKeyType`
- `Schema/UnindexedForeignKey`
- `Schema/ExtraneousIndex`
- `Schema/ShortPrimaryKeyType`

Custom RuboCop cops under `lib/rails_audit/cops/`:

- `RailsAudit/FatModel`: Flags classes under `app/models/` exceeding `MaxLines: 200` or `MaxPublicMethods: 15`.
- `RailsAudit/FatControllerAction`: Flags public methods on `*Controller` classes under `app/controllers/` exceeding `MaxLines: 15`.
- Six HTTP-client and timeout cops documented in [the resilience reference](resilience.md).

Under `AllCops: NewCops: disable`, [`config/rails_audit/rubocop.yml`](../config/rails_audit/rubocop.yml) explicitly enables seven pending plugin cops: `Rails/AddColumnIndex`, `Rails/DangerousColumnNames`, `Rails/MigrationClassName`, `Rails/ThreeStateBooleanColumn`, `Minitest/UnreachableAssertion`, `Minitest/SkipEnsure`, and `Minitest/UselessAssertion`.

## Inactivity warnings

When a static check cannot inspect files, `audit` emits a warning under `## Warnings` in `RAILS_AUDIT_REPORT.md` and in `findings.json` rather than reporting an empty result silently:

- Missing `db/schema.rb` warns that schema-dependent RuboCop cops and `SchemaAnalyzer` were inactive.
- Missing `test/**/*_test.rb` warns that `rubocop-minitest` cops had no files to scan.
- Missing or unparseable `config/database.yml`, missing `Gemfile.lock`, unsupported database adapters, and missing static `adapter` keys emit warnings from `ResilienceAnalyzer`.

## Report and annotation contracts

- **Markdown report (`RAILS_AUDIT_REPORT.md`):** Leads with `## Critical & High` listing up to 25 findings per category subgroup plus an overflow count. Per-category sections render aggregate tables (top 15 rules sorted by impact descending, then count descending) and close with totals by `impact` and `confidence`.
- **LLM digest (`DigestBuilder`):** Enforces a 15,000-character hard cap: up to 9,000 characters for `critical` and `high` individual entries and up to 40 aggregate rows (sorted by count descending) for `medium`, `low`, and `info` findings. Every dropped group or overflow emits an explicit `[TRUNCATED: ...]` or `[FINAL HARD-CAP BACKSTOP: ...]` marker.
- **Annotation (`Annotate`):** Invokes `claude -p --output-format json` with a 180-second timeout, retries once on failure, and writes `ANNOTATIONS.md` atomically with an unverified-second-opinion header.
