# Workspace Bundler — Product Requirements Document (PRD)

**Project Name:** Workspace Bundler (Multi-Repo Project Workspace)  
**Owner:** Luke Tykz  
**Version:** v0.1 (Engineering Handoff — Updated per clarifications)  
**Target Platforms:** macOS, Linux

---

## 1. Problem Statement

Many projects intentionally separate concerns into multiple Git repositories:

- **Descriptions repository** — specifications, markdown documentation, actionables, ADRs, planning artifacts
- **Code repository** — production implementation
- **Lab repository** — experiments, demos, notebooks, presentations

These repositories must remain:

- Fully independent
- Versioned separately
- Free of Git-level coupling

However, developers still require a **bundled local workspace** that groups all related repositories under a single project directory with a reproducible setup process.

Existing approaches (submodules, subtree, monorepos) introduce coupling, workflow friction, or unwanted history entanglement.

---

## 2. Goals

The Workspace Bundler must:

- Bundle multiple independent repos into a single local workspace
- Require zero Git coupling between repos
- Be reproducible via a manifest file
- Be safe to re-run (idempotent)
- Be automation-friendly
- Remain minimal and transparent

---

## 3. Non-Goals

This system explicitly will NOT:

- Lock versions across repos
- Synchronize commits across repos
- Manage dependencies across repos
- Replace CI/CD
- Replace GitHub Issues
- Act as a build system

It is a **workspace orchestration tool only**.

---

## 4. Target Users

Primary:

- Engineers working on multi-repo projects
- Research + engineering hybrid teams
- Teams separating planning, implementation, and experimentation

---

## 5. Core User Story

> As a developer, I want to clone the project repos (descriptions, code, optional lab) and run one command that materializes the full workspace bundle and generates a `workspace_repo` to manage it.

---

## 6. Workspace Architecture

### Logical Layout (Rigid Defaults)

```
project-root/            (workspace bundle root)
├── workspace_repo/
│   ├── src/manifest.yaml
│   ├── src/bootstrap.sh
│   └── .gitignore
├── descriptions_repo/   (Git repository)
├── code_repo/           (Git repository)
└── lab/                 (Git repository, optional)
```

### Key Clarifications

- Folder names are **rigid by default** (the tool assumes `descriptions_repo/`, `code_repo/`, and optional `lab/`).  
- The workspace is still **configurable by editing the manifest** (rename folders, add more repos, etc.).  
- **Name must match path**: `name: X` implies folder `X/` at workspace root. No exceptions, no aliasing.

---

## 7. Workspace Repository Requirements

The `workspace_repo` MUST be a Git repository created/updated by the bootstrap process and is the entrypoint for managing the bundle after setup. Developers clone the project repos first, then run bootstrap to materialize `workspace_repo`.

It contains:

- `src/manifest.yaml`
- `src/bootstrap.sh`
- workspace-level `.gitignore`
- Optional future tooling

It does NOT contain project code or documentation directly (those live in sibling repos).

---

## 8. Repository Slot Model

### Required Slots (v0.1)

These slots are required:

| Slot Name | Purpose |
|---|---|
| descriptions_repo | Documentation, planning, markdown artifacts |
| code_repo | Production implementation |

### Optional Slots (v0.1)

These slots are optional:

| Slot Name | Purpose |
|---|---|
| lab | Experiments, demos, exploratory work |

### Extensibility

- Additional repositories MAY be added by adding more entries to the manifest.
- Renaming is performed by changing `name` (and thus the folder name) in the manifest.
- The tool MUST treat manifest as source-of-truth and operate purely on folder names listed there.

---

## 9. Manifest Specification

### File Location

```
src/manifest.yaml
```

### Required Fields (v0.1)

```yaml
project: <string>
root: <absolute-or-tilde-path>

repos:
  - name: <folder_name>          # MUST match folder path under root
    url: <git_url>               # SSH only (e.g., git@github.com:org/repo.git)
    default_branch: <branch>     # required; hard-enforced
    managed: <bool>              # optional; set false to skip git operations
```

### Constraints

- `name` is both the identifier and the folder name under `root/`
- **name == path**: repo is cloned into `${root}/${name}`
- No aliasing / mapping fields (no `path:` property)
- SSH URLs only
- `default_branch` is mandatory and hard-failed if missing
- `managed: false` skips clone/update and only checks that the path exists

### Minimum Required Repos

Manifest MUST include entries for:

- `descriptions_repo`
- `code_repo`

`lab` is optional. The manifest MAY include additional repos.

---

## 10. Bootstrap Script Requirements

### Entry Point

```
src/bootstrap.sh
```

### Execution Flow

1. Load `src/manifest.yaml`
2. Resolve workspace root path
3. Create root folder if missing
4. Validate manifest:
   - required repos exist (`descriptions_repo`, `code_repo`)
   - all `name` fields are unique
   - SSH URL format present
   - `default_branch` present for every repo
5. For each repo entry:

#### Case: Folder does not exist
- `git clone <url> <root>/<name>`
- `git checkout <default_branch>`
- `git pull --ff-only`

#### Case: Folder exists and is Git repo
- `git fetch --prune`
- `git checkout <default_branch>` (hard-enforced)
- `git pull --ff-only`

#### Case: Folder exists and is NOT Git repo
- **Hard fail** (exit non-zero)

### Dirty Working Tree Behavior (Hard Fail)

If `git checkout <default_branch>` fails due to uncommitted changes (or any other reason):

- Script MUST exit immediately
- Script MUST print a clear message indicating which repo failed and why
- Script MUST NOT auto-stash or reset

---

## 11. .gitignore Generation (Nice-to-have)

Bootstrap SHOULD generate or verify a workspace-level `.gitignore` (if missing) containing:

```
src/.env
src/tmp
src/.cache
.vscode
.tmux
.DS_Store
```

This is a convenience feature and non-essential.

---

## 12. Platform Support

Supported:

- macOS
- Linux

Dependencies:

- git
- bash
- python3

Windows support is out of scope.

---

## 13. Error Handling Requirements

### Hard Fail Conditions

| Condition | Behavior |
|---|---|
| Manifest missing | Exit with error |
| Required repos missing (descriptions_repo/code_repo) | Exit |
| Repo folder exists but not Git | Exit |
| Default branch missing | Exit |
| Default branch checkout fails | Exit |
| Clone failure | Exit |
| Dirty working tree blocks checkout | Exit |

---

## 14. Logging Requirements

Bootstrap output must:

- Print workspace root
- Print per-repo actions
- Print a final workspace summary

Example:

```
Workspace root: ~/Dev/AcmeWidget

Cloning descriptions_repo...
Updating code_repo...
Updating lab...

Workspace ready:
 - descriptions_repo
 - code_repo
 - lab
```

---

## 15. Security Constraints

- No credential storage
- SSH keys only
- Uses system Git auth only
- No execution of remote scripts
- No network calls beyond Git

---

## 16. Future Extensions (Out of Scope v0.1)

- tmux workspace generation
- VS Code multi-root workspace creation
- Repo health checks
- Preflight validation mode
- CLI wrapper (wb bootstrap / wb status)

---

## 17. Success Criteria

- New contributor setup time < 2 minutes
- One command setup after cloning project repos
- No Git submodules
- No repository coupling
- Repeatable, deterministic behavior

---

## 18. Acceptance Checklist

Engineering delivery is complete when:

- Manifest validation implemented (required repos, uniqueness, mandatory fields)
- Bootstrap script implemented per requirements
- Hard branch enforcement working
- Hard fail on dirty checkout verified
- Re-run safe behavior verified
- macOS + Linux tested

---

## 19. Example Project Configuration

### Folder Layout

```
AcmeWidget/
├── workspace_repo/
│   ├── src/manifest.yaml
│   ├── src/bootstrap.sh
│   └── .gitignore
├── descriptions_repo/
├── code_repo/
└── lab/ (optional)
```

### Example manifest.yaml

```yaml
project: acme-widget
root: ~/Dev/AcmeWidget

repos:
  - name: descriptions_repo
    url: git@github.com:acme/acme-widget-descriptions.git
    default_branch: main

  - name: code_repo
    url: git@github.com:acme/acme-widget.git
    default_branch: main

  # Optional
  - name: lab
    url: git@github.com:acme/acme-widget-lab.git
    default_branch: main

  # Optional additional repos (example)
  # - name: infra
  #   url: git@github.com:acme/acme-widget-infra.git
  #   default_branch: main
```

---

END OF DOCUMENT
