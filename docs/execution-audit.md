# Execution audit (experimental)

Status: **experimental and unsupported**. The static `audit` pipeline is the primary supported product; broader execution-tier work is deferred.

## Purpose

`execution-audit` copies or clones a target Rails application into a disposable Docker container, runs `bundle install`, loads the committed schema into a throwaway database, boots the application, and runs `active_record_doctor` to detect runtime schema and model issues.

## Usage

Requires Docker and an explicit acknowledgement flag because executing a target's `Gemfile`, native extensions, and initializers runs untrusted code:

```sh
bundle exec exe/rails-audit execution-audit PATH/TO/RAILS/APP --i-understand-untrusted-code-runs
```

Options:

| Flag | Default | Purpose |
| --- | --- | --- |
| `--i-understand-untrusted-code-runs` | required | Mandatory confirmation before running target code |
| `--output PATH` | `execution-findings.json` | Where to write execution findings JSON |
| `--report PATH` | `EXECUTION_AUDIT_REPORT.md` | Where to write the execution Markdown report |

`execution-audit` refuses to overwrite `findings.json` or `RAILS_AUDIT_REPORT.md`. Its JSON output sets `pinned_by_us: false` and `warranted_reproducible: false` and records each provisioning stage (`clone_or_copy`, `bundle_install`, `schema_load`, `boot`, `active_record_doctor`).

## Security boundaries

- **No host bind mount:** The target is cloned or copied into container tmpfs (`/workspace/app`), and no host directory is mounted into the container.
- **Hardened runtime options:** Containers run as a non-root user (`uid 10001`), drop all capabilities (`--cap-drop=ALL`), set `no-new-privileges`, and cap CPU, memory, and PIDs.
- **Two-phase networking:** `bundle install` runs with bridge network egress so RubyGems and git sources can be fetched (an install-time egress allowlist is not implemented). Before schema load and boot, the container switches to an `--internal` Docker network with only throwaway Postgres and optional Redis containers.
- **Container-class isolation only:** Shared-kernel containers do not protect against kernel exploits. See [`SECURITY.md`](../SECURITY.md).

## Known limitations

`execution-audit` fails structurally on many real-world Rails applications:

- **Target bundle coupling:** The harness currently reads `active_record_doctor` from the target's own bundle rather than injecting it, so targets that do not already bundle `active_record_doctor` fail after `bundle install`.
- **Missing system build dependencies:** The minimal container image ships `build-essential`, `git`, `libpq-dev`, and `postgresql-client`; apps with native gems needing headers such as `zlib1g-dev`, `libyaml-dev`, or `libidn-dev` fail during `bundle install`.
- **Ruby version resolution:** `TargetProfile` requires a concrete version in `.ruby-version` or `Gemfile` (`ruby "3.x.y"`); constraint expressions such as `ruby ">= 3.4.0"` fail profiling.
- **Git URL ingestion:** Cloning a remote URL inside the container fails on directory creation and runs inside a 256 MB probe tmpfs that overflows on large repositories.
- **Committed-schema baseline:** Loading the throwaway database from the target's committed `db/schema.rb` or migrations checks models against committed schema rather than deployed database drift, while pure `db/schema.rb` checks already run statically in `audit`.
