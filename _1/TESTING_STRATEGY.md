# Workspace Bundler - Testing Strategy

## Goals
- Avoid the ice-cream-cone by keeping fast, local tests dominant.
- Keep CI hermetic (no GitHub/SSH access required).
- Catch validation and git-flow regressions with minimal runtime.

## Test Pyramid (Target Mix)
- 70% validation/unit-style tests (no cloning, no network).
- 25% local integration tests (local bare repos).
- 5% optional end-to-end runs (real SSH URLs, manual or nightly).

## Layers

### 1. Validation Tests (Fast)
- Exercise manifest parsing and hard-fail rules without cloning.
- Examples:
  - Missing required repos (`descriptions_repo` or `code_repo`).
  - Duplicate repo names.
  - Missing `default_branch`.
  - Non-absolute `root` after expansion.
  - Repo folder exists but is not a git repo.

### 2. Integration Tests (Local Git)
- Use local bare repos and `WORKSPACE_BUNDLER__ALLOW_NON_SSH=1`.
- Validate clone/update, branch enforcement, and dirty checkout failure.
- Current coverage lives in `tests/integration/bootstrap_local_git.sh`.

### 3. Optional End-to-End (Real SSH)
- Runs against real repos only when needed.
- Keep minimal: one happy-path run and one dirty-checkout run.
- Never required for local dev or CI unless explicitly enabled.

## Guardrails
- Default test command uses only local repos.
- CI runs only layers 1 and 2.
- Keep total runtime under 1 minute.
- Add tests to lower layers first; escalate to higher layers only if necessary.

## Current State
- Unit coverage: `tests/unit/manifest_validation.sh` covers core manifest failures.
- Integration coverage: `tests/integration/bootstrap_local_git.sh` exercises clone/update, optional `lab`, and dirty checkout failure.

## Next Additions
- Add a manifest fixture set for negative cases.
- Add optional end-to-end scripts under `tests/e2e/`.
