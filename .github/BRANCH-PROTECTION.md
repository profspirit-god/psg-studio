# Branch Protection Policy

`.github/branch-protection.json` is the canonical branch protection config for `main` and `develop`. Apply it via:

    gh api repos/profspirit-god/PSG-Studio/branches/<branch>/protection \
      --method PUT \
      --input .github/branch-protection.json

Reapply if the repo is recreated, transferred, or if protection is accidentally removed.

## Current policy

- `enforce_admins: true`
- `allow_force_pushes: false`
- `allow_deletions: false`
- `required_approving_review_count: 0` (solo workflow: PR required, self-merge allowed)
- `required_status_checks: null` (revisit at Beta when CI exists)
