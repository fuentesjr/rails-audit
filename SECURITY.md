# Security Policy

## Reporting a vulnerability

Report security issues privately via GitHub's
[private vulnerability reporting](https://github.com/fuentesjr/rails-audit/security/advisories/new)
for this repository rather than opening a public issue. Include a description, affected version or commit, and reproduction steps if available.

## Trust model: `audit` vs. `execution-audit`

`rails-audit` has two execution profiles with different security boundaries.

### Static pipeline (`audit`)

The default `audit` command runs pinned static-analysis tools (`brakeman`, `rubocop`, `reek`) and reads source files (`db/schema.rb`, `config/database.yml`, `Gemfile.lock`) without evaluating ERB or booting the target application. Its trust surface matches running those static analyzers locally.

### Experimental execution tier (`execution-audit`)

The experimental `execution-audit` command runs target application code (`bundle install`, schema load, and app boot) inside a Docker container to run `active_record_doctor`. Executing a target's `Gemfile`, native extensions, and initializers carries arbitrary code execution risk. Two safeguards apply:

1. **Explicit confirmation:** The command refuses to run without `--i-understand-untrusted-code-runs`.
2. **Container isolation:** The target is cloned or copied inside a non-root container (`--cap-drop=ALL`, `no-new-privileges`, no host bind mount) with throwaway database and Redis services and an `--internal` network during schema load and boot.

**Known boundaries and limitations:**

- Network egress during `bundle install` is open to the Docker bridge network (an install-time egress allowlist is not implemented).
- Shared-kernel containers mitigate accidental damage, host filesystem access, and run-phase egress, but do not defend against kernel exploits from actively hostile code. Run `execution-audit` in an isolated or disposable environment when auditing untrusted code.
- `execution-audit` output is not warranted reproducible and is unsupported; see [`docs/execution-audit.md`](docs/execution-audit.md).

## Supported versions

This project is pre-release (`0.1.0`). Security fixes apply to `main`.

## Findings disclaimer

`rails-audit` reports potential issues in a target codebase. A finding is not a proven exploit, and static analysis can produce false positives. Treat output as input to human review rather than a security certification.
