# Interactive TUI Import Helper

Create a simple interactive TUI that walks a user through importing repos:

- Prompt for git URLs to clone.
- Ask which repo is `code_repo`, `descriptions_repo`, optional `lab`, etc.
- Clone into `repo_staging_areas/imported_repos/inputs/<project>/` and name the
  local folders `code_repo`, `descriptions_repo`, etc, regardless of the remote
  repo names.
- Move the imported project folder into `processing/<project>` before running the
  bootstrap flow.
