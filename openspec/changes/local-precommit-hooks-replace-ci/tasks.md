# Tasks

## 1. Hook configuration

- [ ] 1.1 Create `.pre-commit-config.yaml` with a pytest hook (`uv run pytest`, `pass_filenames: false`) and hygiene hooks (`trailing-whitespace`, `check-added-large-files`), then verify `prek validate` (or `prek list`) parses it and lists all three hooks
- [ ] 1.2 Run `prek install` and verify `prek list` shows the hooks installed in `.git/hooks/pre-commit`

## 2. Hook behavior verification

- [ ] 2.1 Make a trivial valid commit (e.g. whitespace-clean file) and verify the commit succeeds with the pytest and hygiene hooks having run
- [ ] 2.2 Stage a file with trailing whitespace, attempt a commit, and verify the commit is blocked with the file reported; fix the file and verify the commit then succeeds
- [ ] 2.3 Temporarily break a test, attempt a commit, and verify the commit is blocked with the pytest failure output shown; revert the break and verify the commit succeeds

## 3. Remove cloud execution and redundancy

- [ ] 3.1 Delete `.github/workflows/ci.yml` and verify no `.github/workflows` files remain and `git ls-files .github` returns nothing after commit
- [ ] 3.2 Delete `test.bash` and verify no other file references it (`grep -r "test.bash" .` excluding `.git`)

## 4. Documentation

- [ ] 4.1 Add a README section documenting the local-checks setup (`uv tool install prek`, `prek install`) and the pre-commit escape hatch, then verify by following the section's commands in a fresh sense-check (commands resolve and run)
- [ ] 4.2 Commit the whole change and verify the final commit itself passed all hooks, and confirm GitHub reports no workflow run for the pushed commit
