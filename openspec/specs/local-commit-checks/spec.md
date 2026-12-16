# local-commit-checks Specification

## Purpose

Automated checks run locally in the developer's Git environment when a commit is made, blocking commits that fail, with no project commands executed in the cloud.

## Requirements

### Requirement: Tests run on every commit
The test suite SHALL run automatically as part of every local Git commit made in a repository where the hooks are installed.

#### Scenario: Commit with passing tests
- **WHEN** the developer commits changes and the test suite passes
- **THEN** the commit is created normally

#### Scenario: Commit with failing tests
- **WHEN** the developer commits changes and the test suite fails
- **THEN** the commit is aborted and the failure output is shown to the developer

### Requirement: Hygiene checks run on every commit
File hygiene checks (trailing whitespace and oversized files) SHALL run automatically on the files staged for each commit.

#### Scenario: Staged file with trailing whitespace
- **WHEN** a staged file contains trailing whitespace
- **THEN** the check fails, reports the file, and the commit is blocked until it is fixed

#### Scenario: Staged file exceeds the size limit
- **WHEN** a staged file exceeds the configured maximum size
- **THEN** the check fails, reports the file, and the commit is blocked

### Requirement: Hook activation is explicit and documented
A fresh clone SHALL NOT run commit checks until the developer performs a documented, one-time local activation; the repository SHALL ship the hook definition in a versioned file so activation requires no per-clone authoring.

#### Scenario: Fresh clone without activation
- **WHEN** a developer commits in a fresh clone that has not run the documented activation
- **THEN** no commit checks run and the commit succeeds without checks

#### Scenario: Activation in a fresh clone
- **WHEN** a developer follows the documented README setup in a fresh clone
- **THEN** subsequent commits run the test and hygiene checks

### Requirement: No cloud execution
The project SHALL NOT run any automated commands in the cloud in response to commits or pushes to the remote repository.

#### Scenario: Push to the remote
- **WHEN** a commit is pushed to the remote repository on any branch
- **THEN** no cloud-hosted workflow starts and no project commands execute remotely
