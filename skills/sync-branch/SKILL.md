---
name: sync-branch
description: Rebases the branch onto its base, drops merged commits, resolves conflicts for review, squashes if asked, verifies, and pushes with --force-with-lease.
argument-hint: "[squash]"
disable-model-invocation: true
---

# Sync the branch with its base

Arguments: $ARGUMENTS

## Snapshot

Branch: !`git rev-parse --abbrev-ref HEAD`

Base: !`~/.claude/scripts/base-branch`

Upstream: !`git rev-parse --abbrev-ref '@{u}' 2>/dev/null || echo "no upstream"`

Working tree:
!`git status --short`

## Steps

`<base>` below is the base from the snapshot, such as `origin/main`.

1. If tracked files have changes, stop and ask the user what to do with them. Untracked files can stay.
2. Fetch the base's remote, and the branch's upstream if it has one, so the lease checks against the remote as it is now.
3. Drop merged commits. List them with `git log --oneline <base>..HEAD`. A commit from an earlier PR that merged by squash still shows here. Find those with one search for their tickets or PR numbers: `git log --oneline $(git merge-base HEAD <base>)..<base> --grep <A> --grep <B>`. If some have merged, show the user which commits you'll drop and wait for a yes. Then run `git rebase --onto <base> <last merged commit>`. Otherwise run `git rebase <base>`.
4. At each conflict, stop. Read both sides, resolve it, and show the user the resolution with the reason. Wait for their review, then `git add` the files and run `GIT_EDITOR=true git rebase --continue`. Never use `-i`, and never skip a commit without asking.
5. If the arguments say `squash`, or the user asks, squash the branch into one commit: `git reset --soft <base>`, then commit with the first branch commit's message.
6. Run the verify skills the project requires before a commit (such as `go-verify`). Fix what they find; ask before you commit a fix.
7. Show `git log --oneline <base>..HEAD` and ask before you push. Push only with `git push --force-with-lease <remote> HEAD:<branch>`, using the upstream's remote and branch. Never use `--force`.
8. Offer to run `pr-description`, since the diff may have changed.
