# Backup + Dry Run Safety

Add a safety mode for the workspace bootstrap process:

- `--dry-run` (or `WORKSPACE_BUNDLER__DRY_RUN=1`) that prints clone/update actions
  without changing the filesystem.
- Optional backup/snapshot step before checkout/pull to avoid surprises when updating
  or re-running bootstrap.

## What this allows
- Preview clone/update actions before touching disk.
- Reduce risk of accidental changes when running bootstrap on a workspace root.
- Provide a rollback point if a repo update goes wrong.

## Costs vs benefits
- Benefits: safer reruns, clearer intent, easier troubleshooting.
- Costs: more logic to maintain, extra disk usage, longer runtimes during backup.

## Limitations
- This does not help with moving files or directories, because the tool only clones
  or updates repos in place and does not perform relocations.
