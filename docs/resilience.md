# Resilience and timeout auditing

`rails-audit` audits database, request, and HTTP-client timeouts under the `resilience` category. All checks are static: `config/database.yml` is parsed without evaluating ERB, and target application code is never executed.

## Configuration checks (`ResilienceAnalyzer`)

`ResilienceAnalyzer` inspects `config/database.yml` and `Gemfile.lock`.

### `config/database.yml` rules

`ResilienceAnalyzer` parses `config/database.yml` using `Psych.parse`, resolves YAML anchors and `<<` merges, and inspects the `production` environment only (including multi-database entries such as `production.primary`).

Supported adapters:

- `postgresql` and `postgis`
- `mysql2` and `trilogy`
- `sqlite3` (skipped with no warning because embedded SQLite has no network connection path)

Any other adapter triggers an inactivity warning for that entry.

Duration parsing rules:

- **PostgreSQL `statement_timeout`:** Bare integers are milliseconds. Duration strings (`ms`, `s`, `min`) are also accepted.
- **MySQL `max_execution_time`:** Bare integers are milliseconds. Covers read-only `SELECT` statements only; write statements stay unbounded.
- **MariaDB `max_statement_time`:** Numbers (integers or floats) are seconds.
- **`connect_timeout`:** Numbers are seconds; duration strings (`ms`, `s`, `min`) are also accepted.

| Rule | Trigger | Impact | Confidence |
| --- | --- | --- | --- |
| `Resilience/MissingStatementTimeout` | PostgreSQL entry with missing, `0`, or negative `statement_timeout`; MySQL or MariaDB entry with missing, `0`, or negative `max_execution_time` and `max_statement_time` | `high` | `high` |
| `Resilience/StatementTimeoutTooHigh` | Resolvable statement timeout exceeding 30 seconds (`Mappings::RESILIENCE_THRESHOLDS[:statement_timeout_max_seconds]`) | `medium` | `high` |
| `Resilience/MissingConnectTimeout` | Entry with missing, `0`, or negative `connect_timeout` | `medium` | `high` |
| `Resilience/UnresolvableTimeoutValue` | Checked key present with ERB (`<%`) or an unrecognized value format | `info` | `low` |

### `Gemfile.lock` rules

| Rule | Trigger | Impact | Confidence |
| --- | --- | --- | --- |
| `Resilience/MissingRequestTimeout` | Neither `rack-timeout` nor `slowpoke` appears in `Gemfile.lock` (supports LF and CRLF line endings) | `high` | `high` |

## Call-site RuboCop cops

Six custom cops under `lib/rails_audit/cops/` inspect HTTP clients, Ruby's `Timeout` module, and `Rack::Timeout` configuration:

| Cop | Flags | Impact | Confidence |
| --- | --- | --- | --- |
| `RailsAudit/TimeoutModuleUse` | Explicit `Timeout.timeout` calls | `medium` | `high` |
| `RailsAudit/NetHttpDefaultTimeouts` | `Net::HTTP.get`, `Net::HTTP.get_response`, and `Net::HTTP.post_form` (fixed 60-second defaults with no timeout options) | `medium` | `high` |
| `RailsAudit/NetHttpMissingTimeout` | `Net::HTTP.new` or `Net::HTTP.start` with no timeout keyword on `.start` and no correlated `open_timeout`, `read_timeout`, or `write_timeout` setter | `medium` | `low` |
| `RailsAudit/FaradayMissingTimeout` | `Faraday.new` with no `request: { timeout: ... }` or `open_timeout:` hash (inline or same-method local variable) and no block `options` timeout assignment | `medium` | `medium` |
| `RailsAudit/HttpartyMissingTimeout` | Class or module body calling `include HTTParty` without `default_timeout`, `read_timeout`, or `open_timeout`, and `HTTParty` HTTP calls without `timeout:` | `medium` | `medium` |
| `RailsAudit/RackTimeoutDisabled` | `Rack::Timeout` `service_timeout` set to `0`, `0.0`, or `false` | `high` | `high` |

Correlation details:

- `Net::HTTP.new` accepts no options hash in Ruby, so timeout-looking keyword arguments on `.new` still trigger `RailsAudit/NetHttpMissingTimeout`; only `Net::HTTP.start` accepts timeout keyword arguments directly.
- `NetHttpMissingTimeout` correlates lexical setter assignments within the enclosing method (or top-level file outside any `def`) across plain assignment, `||=`, `.tap` blocks, configuration blocks with named, `_1`, or `it` parameters, and attribute `||=`.
- `FaradayMissingTimeout` accepts inline `request:` hashes, same-method local variable assignments of an options hash, and block assignments via `options.timeout=`, `options.open_timeout=`, or `options[:timeout]=` (including `_1` and `it` block parameters).

## Inactivity warnings

`ResilienceAnalyzer` emits a warning under `## Warnings` in these seven cases:

- `config/database.yml` is missing.
- `config/database.yml` fails YAML parsing or contains ERB outside value positions.
- A `production` entry declares an unsupported adapter.
- A `production` entry has no statically visible `adapter` key.
- The `production` key is absent or `null` in `config/database.yml`.
- A YAML alias inside one `production` entry cannot be resolved (sibling entries stay audited).
- `Gemfile.lock` is missing.

## Limitations

- Values injected dynamically via `ENV` or ERB expressions cannot be resolved statically and report `Resilience/UnresolvableTimeoutValue`.
- Timeout options configured through wrapper classes, `Faraday.default_connection_options`, or helper methods outside the call-site method are not traced.
- Process-level timeouts (such as Puma `worker_timeout`), Redis, background mailers, and third-party SDK clients are outside the current scope.
