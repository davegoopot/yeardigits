# Design

## Context

See proposal.md for motivation. Current state: `.github/workflows/ci.yml` runs `uv run pytest` on push/pull_request; `test.bash` duplicates that locally; the project is a small uv-managed Python 3.13 project with pytest. No lint tooling exists.

## Goals / Non-Goals

**Goals:**
- All automated checks run locally at commit time, with zero cloud execution.
- Hook definition is versioned in the repository; activation is one command per clone.
- Same config remains usable by the standard `pre-commit` tool if prek is ever abandoned.

**Non-Goals:**
- Adding linters or formatters beyond basic file hygiene (future changes can add hooks).
- Any remote verification, branch protection, or status checks.
- pre-push or CI-adjacent gates; the decision is pre-commit placement for everything.

## Decisions

**prek as the hook manager.** Reads standard `.pre-commit-config.yaml`, builds Python hook environments with uv (matching the project toolchain), single binary installed via `uv tool install prek`. Alternative: stock `pre-commit` — mature but slower and adds a pip-managed tool next to uv; plain `.git/hooks/` scripts — zero dependencies but unversioned and per-clone authored, failing the explicit-activation requirement in spirit.

**pytest runs as a pre-commit hook, not pre-push.** Decision made during exploration: the suite is sub-second, so commit-time latency is negligible and it gives the tightest feedback loop. Revisit (move to pre-push) if commit latency becomes annoying.

**pytest hook runs the whole suite, not only staged files.** Staged-file filtering for pytest (`pytest {staged files}`) breaks when tests import across modules and gives false confidence on partial runs. The suite is small; run it all via `uv run pytest` with `pass_filenames: false`.

**Hygiene hooks from the `pre-commit-hooks` repo, relying on prek's Rust fast path.** `trailing-whitespace` (fixer) and `check-added-large-files` cover the common accidents. prek runs its native Rust implementations for these IDs; if that ever surprises, disable the fast path per hook and the pinned Python versions run instead.

**Delete `test.bash`.** Its content (`pip install uv && uv run pytest`) is superseded: hooks invoke `uv run pytest` directly, and the README documents `uv tool install prek` once per machine.

## Risks / Trade-offs

- [prek is pre-1.0, less battle-tested than pre-commit] → Config is drop-in compatible; `pip install pre-commit && pre-commit install` is a documented escape hatch requiring no file changes.
- [Clones without activation commit unverified code] → README states the setup step prominently; accepted consequence per proposal.
- [prek's fast path ignores pinned revs for its Rust-native hook implementations] → Behavior differences are documented per hook; fast path can be disabled per hook if a divergence bites.
- [Whole-suite pytest on every commit slows commits as the suite grows] → Move the pytest hook to a `pre-push` stage in a future change if commit latency exceeds a couple of seconds.

## Migration Plan

1. Delete `.github/workflows/ci.yml` and `test.bash` in the same commit that adds `.pre-commit-config.yaml` and the README section, so there is no window with no checks defined for clones with hooks installed.
2. Each developer machine runs once: `uv tool install prek` then `prek install`.
3. Rollback: `git revert` the change commit; re-add CI by restoring the workflow from history.

## Open Questions

None.
