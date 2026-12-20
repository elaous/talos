# Continuous integration

Workflows in `.github/workflows/`:

- `pr.yml`, on pull requests to `main`:
  - runs `golangci-lint` v2.15.0 through `golangci-lint-action` (the same checks as `make lint`);
  - runs `scripts/targeted-tests.sh`, which vets and tests the packages touched by the change plus the packages
    that import them. It runs the full `make test` instead when `go.mod`, `go.sum`, `Makefile`, `Dockerfile`,
    `scripts/targeted-tests.sh`, `.github/dependabot.yml` or a workflow file changes;
  - checks that generated code is current: runs `make generate` and fails on any diff.
- `nightly.yml`: runs the full `make test` every night and on demand.
- `security.yml`: CodeQL (Go), `govulncheck` and `gosec` (report-only, uploaded as code scanning alerts) on pull
  requests, pushes to `main` and weekly.

`.github/dependabot.yml` proposes weekly updates for Go modules, Docker, Docker Compose and GitHub Actions.

Third-party actions are referenced by major version tag, not by commit SHA.

To run locally what CI runs, see the commands under [Tests](../README.md#tests).
