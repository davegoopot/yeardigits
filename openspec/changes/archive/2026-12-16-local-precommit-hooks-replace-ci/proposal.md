# Proposal

## Why

The project's tests currently run in GitHub Actions (`.github/workflows/ci.yml`) on every push and pull request. The maintainer does not want tests executing in the cloud, and the check results arrive late — after a push — rather than at commit time, when a fix is cheapest. Local pre-commit hooks provide immediate, offline enforcement at the moment a commit is made.

## What Changes

- Remove `.github/workflows/ci.yml` entirely: no automated commands run in the cloud on commits to main (or anywhere else).
- Add a `.pre-commit-config.yaml` defining local hooks managed by prek, including a hook that runs the pytest suite on every commit.
- Include lightweight hygiene hooks (trailing whitespace, large files) alongside the test hook.
- Document the one-time setup (`uv tool install prek` and `prek install`) in the README so every clone activates the hooks.
- Remove the redundant `test.bash` script, superseded by the hook flow and `uv run pytest`.

## Capabilities

### New Capabilities
- `local-commit-checks`: Automated checks (test suite and file hygiene) that run locally in the developer's Git environment when a commit is made, blocking commits that fail; no remote/cloud execution of project commands.

### Modified Capabilities

(none — the project has no existing specs)

## Impact

- Deleted: `.github/workflows/ci.yml`, `test.bash`.
- Added: `.pre-commit-config.yaml`; README setup section.
- Dependencies: prek (installed per-developer via `uv tool install prek`); the project's existing uv/pytest toolchain runs unchanged.
- Consequence to accept: pushes to GitHub no longer run any checks. Enforcement exists only on machines where `prek install` has been run; clones without the hooks commit unverified code.
