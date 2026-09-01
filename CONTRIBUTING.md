# Contributing

## Purpose

This repository is improved incrementally. Preserve working behavior, inspect the existing implementation before changing it, and prefer focused changes over rewrites.

## Development principles

- Keep changes small, reviewable, and reversible.
- Separate responsibilities into controller, service, repository, and adapter layers where the application structure supports it.
- Wrap external APIs behind replaceable abstractions with timeout, retry, caching, and fallback behavior.
- Prefer deterministic and explainable logic over opaque automation.
- Preserve user data ownership with versionable, exportable, and importable schemas.
- Add or update tests for every behavior change.
- Record operational failures with structured logs and enough context to diagnose partial failure.
- Avoid committing secrets, credentials, generated binaries, or environment-specific configuration.

## Change workflow

1. Read the relevant code, documentation, and existing tests.
2. Identify the smallest useful improvement.
3. Implement the change without duplicating existing functionality.
4. Run the available formatter, linter, type checker, and test suite.
5. Update documentation when behavior, configuration, or data formats change.
6. Describe compatibility, migration, and rollback considerations in the commit or pull request.

## Commit guidance

Use concise commit messages that state the change and its reason, for example:

- `Improve API timeout and retry handling`
- `Add validation for imported records`
- `Document local development setup`

## Data and migrations

When changing persisted data:

- Prefer additive, backward-compatible migrations.
- Include a version identifier for exported data.
- Provide an example export/import path when practical.
- Avoid destructive changes without an explicit migration and rollback plan.

## Security

Report suspected vulnerabilities privately through the process described in `SECURITY.md`. Never include secrets or sensitive personal data in issues, commits, logs, or test fixtures.
