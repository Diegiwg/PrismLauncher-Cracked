# How To Merge a New Version into This Fork

This fork keeps its own offline/crack behavior, branding, and some build/CI changes.
When upstream releases a new version, merge it into a PR branch instead of touching `main` directly.

## 1) Add upstream

If you do not already have the official repo configured:

```bash
git remote add upstream https://github.com/PrismLauncher/PrismLauncher.git
git fetch upstream --tags
```

If `upstream` already exists, just refresh it:

```bash
git fetch upstream --tags --prune
```

## 2) Start from the fork's main branch

```bash
git checkout new-12-0-0
# or whatever PR branch you are using
```

Keep the branch based on the fork's current `main` or the release commit you want to preserve.

## 3) Find the exact upstream commit

Always use the exact commit that matches the upstream tag or release you want:

```bash
git rev-parse upstream/release-12.x
# or

git rev-list -n 1 12.0.0
```

## 4) Merge upstream the way we do it

Use a merge commit, not a rebase:

```bash
git merge --no-ff --no-commit <upstream-commit-sha>
```

Example:

```bash
git merge --no-ff --no-commit 9e44e925e7c8b16e2935de3e6878483afef8b032
```

## 5) Resolve conflicts

Resolve every conflict carefully.

Important things to preserve:

- offline / crack support
- fork branding, icons, README, and executable title
- any custom build or workflow logic
- any fork-specific UI/UX behavior

Useful commands while resolving:

```bash
git status
rg -n '<<<<<<|======|>>>>>>' .
```

After fixing each file:

```bash
git add <file>
```

When everything is resolved:

```bash
git commit
```

## 6) Validate

Open or update the PR from the version branch.
Then download the PR build artifact and test it.

Typical local checks:

```bash
cmake --preset ci
cmake --build --preset ci --config Debug
ctest --preset ci --build-config Debug
```

If this fork uses the lightweight PR workflow, test that first:

```bash
cmake --preset linux
cmake --build --preset linux --config Debug
ctest --preset linux --build-config Debug
```

## 7) Finish the release

Once the PR is green:

1. Merge the PR.
2. Create the new release tag.
3. Push the tag.

Example:

```bash
git tag 12.0.0-fork
git push origin 12.0.0-fork
```

## Notes

- Use `git merge`, not `git rebase`, for version bumps.
- Never update `main` directly for the new upstream version; do it through a PR branch.
- Prefer preserving fork behavior over adopting upstream defaults when there is a conflict.
