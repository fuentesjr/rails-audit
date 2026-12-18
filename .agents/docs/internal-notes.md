# Internal agent notes

Durable engineering context for coding agents working on `rails-audit`. Public documentation lives in [README.md](../../README.md) and [`docs/`](../../docs/architecture.md).

## Silent-false-negative pitfalls

Verify every new check or config change through the real subprocess runner, not only through unit config checks.

- **Brakeman ignore overrides:** Brakeman auto-loads `<target>/config/brakeman.ignore` with no flags. `Runners.brakeman` passes `-i <empty-ignore.json>` by default so target suppressions cannot silence findings unless `--respect-target-config` is passed.
- **RuboCop `Exclude` resolution:** RuboCop resolves relative `AllCops: Exclude` entries against the directory of the config file (`config/rails_audit/`), not the target root. Keep every pattern prefixed with `**/` (for example `**/db/schema.rb`).
- **RuboCop plugin loading:** RuboCop `1.88.2` warns on stderr when `require:` is used for plugins; keep `plugins:` in `config/rails_audit/rubocop.yml`. Inject custom in-repo cops from `Runners.rubocop` via an absolute `--require` pointing to `lib/rails_audit/cops.rb`.
- **Pending plugin cops:** Under `AllCops: NewCops: disable`, pending plugin cops stay inactive unless individually enabled. For `rubocop-minitest` `0.40.0`, 18 of 56 cops ship `Enabled: true`, 35 are `pending`, and 3 are `Enabled: false`; correctness-shaped pending cops (`Minitest/UnreachableAssertion`, `Minitest/SkipEnsure`, `Minitest/UselessAssertion`) are enabled explicitly in `config/rails_audit/rubocop.yml`.
- **CRLF `Gemfile.lock` tolerance:** Both `Runners.gem_version` and `ResilienceAnalyzer` parse `Gemfile.lock` with `\r?$` line endings so Windows-authored lockfiles do not fail version lookup or trigger false `Resilience/MissingRequestTimeout` findings.
- **Brakeman file-level warnings:** Warnings without a line number (such as `Unmaintained Dependency`) emit `line: null`; `Normalizer.brakeman` normalizes `null` to `0` so `Normalizer.canonical_sort` keeps `start_line` an `Integer`.
- **Reek memory usage:** On large repositories (10k+ Ruby files), Reek peaked at ~3.8 GB RSS in spike measurements, making it the primary memory constraint compared with Brakeman and RuboCop.

## Execution-tier deferral (`execution-audit`)

`execution-audit` (`lib/rails_audit/execution/`) is retained as an unsupported experimental artifact. Do not expand the execution tier (`database_consistency`, SimpleCov) without an explicit work order.

A 6-app real-world funnel measurement (`rubygems.org`, `lobsters`, `mastodon`, `chatwoot`, `huginn`, `discourse`) reached `schema_load` or `boot` on 0 of 6 apps. Before revisiting the execution tier, solve these five prerequisites:

1. Inject `active_record_doctor` into the target container instead of reading `Gem.loaded_specs.fetch("active_record_doctor")` from the target bundle.
2. Provide a base-image and system-library strategy for native gem extensions (`zlib1g-dev`, `libyaml-dev`, `libidn-dev`, and similar `-dev` packages).
3. Support dynamic Ruby constraints (`ruby '>= x', '< y'`) and apps missing `.ruby-version` in `TargetProfile`.
4. Fix git-URL ingestion (`transfer_target` invokes `app_exec` with `--workdir /workspace/app` before clone creates that directory; probe `/tmp` tmpfs is 256 MB and too small for large repos) and add end-to-end tests for the git-URL path.
5. Right-size container memory and tmpfs limits for real repositories.

## Open design items

These mirror the backlog in [`.trk/STATE.md`](../../.trk/STATE.md):

- **Per-rule confidence defaults:** RuboCop (except explicit resilience overrides) and Reek findings currently default to `"medium"`.
- **Category and impact table review:** Full rule-level review is incomplete; specifically, Reek's `NilCheck` and `MissingSafeMethod` currently map to `design` and may belong in `correctness`.
- **Reek exit-code stability:** Exit code `2` ("smells found") is verified on Reek `6.5.0` and must be re-verified on version bumps.
- **Confidence-gated individual listing:** `Report` and `DigestBuilder` list every `critical` and `high` finding regardless of `confidence` (including Brakeman `Weak` warnings). Gating on confidence remains an open product question.
- **Brakeman `File Access` granularity:** Brakeman rule names do not distinguish read sinks from write sinks; `File Access` currently maps uniformly to `high`.
- **Live `claude` CLI failure modes:** `Annotate` tests mock `SubprocessRunner`; live binary behavior for missing binary, expired auth, and hang recovery is not covered by automated tests.
- **Final gem name:** `rails-audit` is still unverified against final RubyGems naming before publish.

## Deferred resilience checks

Revisit a row only when target usage or a real false-negative report justifies the maintenance cost:

| Deferred check | Reason |
| --- | --- |
| Redis timeouts | Client defaults to 1s connect and read timeouts since v5; flagging unspecified is noise |
| Long-tail HTTP clients (`rest-client`, `Typhoeus`, `Excon`, `httpclient`, `open-uri`) | Add per observed usage (each needs a cop and mapping row) |
| Puma `worker_timeout`, Sidekiq | Process-level defaults rather than per-request timeouts |
| Third-party SDKs (AWS, Stripe, Twilio, Elasticsearch) | Large authoring surface and app-specific relevance |
| `ActionMailer` and `net-smtp` | Typically background delivery with lower request-path impact |
| SQLite `busy_timeout` | Embedded engine with a different failure model |
| Effective values through `ENV` or ERB | Requires executing target code |
| Multi-method or interprocedural Faraday options | Beyond same-method local options hash correlation |

## Historical archive

Read-only spike evidence and raw outputs from early exploration live in the sibling directory `../rails-audit-spike` outside this repository.
