# Workspace Bundler - Implementation Plan

## Scope
- Implement workspace bootstrapping per PRD v0.1.
- Add a template manifest at `src/manifest.yaml`.
- Implement `src/bootstrap.sh` to validate and sync repos.
- Generate/verify a workspace-level `.gitignore` at repo root.

## Deliverables
- `src/manifest.yaml` template with required fields.
- `src/bootstrap.sh` with validation, clone/update logic, and logging.
- Root `.gitignore` containing required workspace entries.

## Manifest Template
- Fields: `project`, `root`, `repos`.
- Each repo entry includes `name`, `url` (SSH), `default_branch`.
- Optional: `managed: false` to skip git operations for a repo.
- Required repos: `descriptions_repo`, `code_repo`.
- Optional repos: `lab`.

## Bootstrap Script Behavior
- Use `#!/usr/bin/env bash` and `set -euo pipefail`.
- Load and validate `src/manifest.yaml`.
- Resolve `root` with `~` and environment expansion.
- Create the root directory if missing.
- Print workspace root and per-repo actions.

### Manifest Validation (Hard Fail)
- `src/manifest.yaml` exists.
- Required repos present: `descriptions_repo`, `code_repo`.
- `name` fields are unique and match folder names.
- `url` is SSH format and `default_branch` is present.
- `root` resolves to an absolute path.

### Repo Operations
- If repo folder is missing:
  - `git clone <url> <root>/<name>`
  - `git checkout <default_branch>`
  - `git pull --ff-only`
- If repo folder exists and is a git repo:
  - `git fetch --prune`
  - `git checkout <default_branch>` (hard enforced)
  - `git pull --ff-only`
- If repo folder exists and is not a git repo: hard fail.
- If checkout fails or dirty tree blocks checkout: hard fail with a clear message.

## Root .gitignore
- Create if missing, append any missing entries idempotently:
  - `src/.env`
  - `src/tmp`
  - `src/.cache`
  - `.vscode`
  - `.tmux`
  - `.DS_Store`

## Logging
- Print workspace root.
- Print per-repo status (cloning/updating).
- Print final summary list of repos.

## Verification
- Run bootstrap with a sample manifest to verify cloning and updates.
- Verify hard-fail on missing required repos and missing `default_branch`.
- Verify hard-fail on dirty checkout by making a local change before running.
