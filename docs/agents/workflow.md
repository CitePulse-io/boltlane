# Workflow

## Branching, PRs, and Merging

Every change — code, config, docs, CI — lands via a pull request off `main`:

1. Branch off synced `main`: `git checkout -b <type>/<kebab-description>`.
2. Commit and push to the branch.
3. Open a PR with `gh pr create` without waiting for approval.
4. **Squash-merge the PR automatically** once all tests and required CI checks on the PR are green.
5. **Pause for human OK before merging** when a PR contains high-risk or irreversible changes: destructive migrations, production cutovers/deploys, or auth/payout policy changes.

## Branch Naming & Commits

- Branches: `<type>/<kebab-description>` (`feat/`, `fix/`, `chore/`, `docs/`, `refactor/`).
- Commits: conventional commits (`<type>(<scope>): <subject>` or `<type>: <subject>`). Reference issues in the body (`Closes #<n>` or `Refs: CitePulse-io/boltlane#<n>`).

## GitHub Identity

Use `citepulse-barret <barret@citepulse.io>` for all commits, pushes, and `gh` operations on `CitePulse-io/boltlane`.
