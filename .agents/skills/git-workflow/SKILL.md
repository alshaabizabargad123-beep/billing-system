---
name: git-workflow
description: Branch from `dev`, open a PR with `gh`, merge with a merge commit, release `dev` → `main` with a tag. Use when committing, pushing, opening a PR, merging, or cutting a release.
---

# Git workflow

`main` is release-only, protected locally by `.githooks/pre-push` after `git config core.hooksPath .githooks`; the remote has no branch protection. `dev` is the integration branch. Forward-only: never rebase, reset, force-push, or amend a pushed commit. Merge commits only: never squash. Stage explicit paths, never `git add -A`.

## Once per clone

    git config core.hooksPath .githooks
    git checkout dev

If a push to `main` fails with `pre-push: direct pushes to main are not allowed`, the hook is working. The fix is a pull request, never `--no-verify`.

## Before you commit

- `git status` — the staged files must be exactly the files you changed.
- Keep the user's uncommitted files untouched. Never stage, revert, clean, or delete them.
- Add the `CHANGELOG.md` entry under `[Unreleased]` for any user-facing change.
- Write the message to a file and pass it with `-F`. Backticks in an inline message are expanded by the shell before git sees them.

## Day to day (feature → dev)

1. `git checkout dev && git pull origin dev`
2. `git checkout -b feat/<slug>`
3. Commit each logical change with a conventional message.
4. `git push -u origin feat/<slug>`
5. Write the PR body to a temporary file (for example `/tmp/pr-body.md`), then:
   `gh pr create --base dev --head feat/<slug> --title "feat(x): desc" --body-file /tmp/pr-body.md`
6. Merge with auto-delete:
   `gh pr merge <N> --merge --delete-branch --subject "feat(x): desc" --body-file /tmp/pr-body.md`
7. `git checkout dev && git pull origin dev`. `--delete-branch` already removed the branch; if a local copy remains, `git branch -D <slug>`.

## Release (dev → main)

1. `git checkout dev && git pull origin dev`
2. Cut the changelog: rename `[Unreleased]` to `[X.Y.Z] - YYYY-MM-DD` and add a fresh empty `[Unreleased]` above it. Commit as `chore(release): cut CHANGELOG.md for v<version>`. Choose the version by `fix:` → patch, `feat:` → minor, and a breaking change (`type!:` or a `BREAKING CHANGE:` footer) → major.
3. `git push origin dev`
4. Write the release PR body — that version's changelog section — to a temporary file (for example `/tmp/pr-body.md`), then:
   `gh pr create --base main --head dev --title "chore(release): merge dev for v<version>" --body-file /tmp/pr-body.md`
5. `gh pr merge <N> --merge --subject "chore(release): merge dev for v<version>" --body-file /tmp/pr-body.md`
6. `git checkout main && git pull origin main`, then `git tag v<version> && git push origin v<version>`
7. Sync back: `git checkout dev && git merge main && git push origin dev`

Two chores are the only direct commits to `dev`: the changelog cut and the post-release sync of `main`. Everything else lands by pull request.

## Stop conditions

- A push to `main` is rejected: that is the hook doing its job. Open a PR.
- A pull request conflicts: resolve on the feature branch and push again. Never force-push and never delete the branch to escape.
- CI is red: fix it. Do not disable the check, and do not merge.
