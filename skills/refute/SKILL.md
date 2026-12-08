---
name: refute
description: "WORK IN PROGRESS. A fresh subagent tries to break a code change against its requirement. Only findings it can reproduce survive. Use after a change that can alter runtime behavior, before reporting it done, and when asked to refute, break or stress a change."
argument-hint: "[requirement or ticket, optional]"
---

# Refute the current change

> **Work in progress.** Not linked into `~/.claude/skills` yet. Read the open
> questions at the end before relying on it.

Author and reviewer share a blind spot. A fresh agent told to break a change
finds what a review misses. It tests the change against the requirement and
reports only what it can reproduce.

Give the refuter the requirement, the change and the test command. Nothing
else: a refuter told the code is sound stops looking.

## 1. Pin the change

1. Get the base from `~/.claude/scripts/base-branch`. If it fails, ask the
   user.
2. Stop if `git rev-parse --verify <base>` fails, or if
   `git diff --merge-base <base>` and
   `git ls-files --others --exclude-standard` are both empty.
3. Note `git rev-parse --short HEAD` and whether the tree has uncommitted
   changes.

## 2. Dispatch

Spawn a fresh subagent on the strongest model available (`Agent`,
`subagent_type: general-purpose`). Its prompt is `agents/refuter.md`, followed
by:

- the requirement, verbatim: `$ARGUMENTS`, else the ticket text, else the
  user's message that asked for the change. If there is none, ask.
- the base, the `HEAD` SHA, and whether there are uncommitted changes.
- the test command: the one the user named, else the project's own
  (Makefile, `package.json`, `go.mod`, CI config).

## 3. Verify

Rerun each finding's command yourself. Keep a finding when the output shows
the failure and the failure breaks the requirement. Drop the rest. Merge
findings with the same root cause.

For each kept finding, run the command again in a worktree at the base
(`git worktree add --detach <tmp> <base>`, then `git worktree remove <tmp>`),
with repo paths pointed at the worktree. If it fails the same way there, it is
a pre-existing issue. If it can't build at the base because it calls code the
change added, the change caused it.

## 4. Report

Show the refuter's report with your changes from step 3, and add a
**Dropped** section: each dropped finding in one line, with the reason. If the
refuter could not test most clauses, say a `HELD` verdict means little and ask
for a sharper requirement.

Offer to fix confirmed defects and wait for the user. Keep each failing test
as a regression test. If you think a repro that runs is wrong, say so and let
the user decide. Pre-existing issues go to the user, not into this change.

After fixes, start again at step 1 with a new refuter. Stop after two rounds.
If round two still confirms defects, offer the fixes and stop: the design is
wrong, and that is the user's call.

## 5. PR

If the branch has a PR (`~/.claude/scripts/branch-pr`), offer to append the
verdict, the confirmed defects, what it tried and the SHA under a
`Refutation` heading. Show the exact text and wait for approval.

## Open questions

- **Worktree per refuter.** The refuter can't edit the repo, so it can't put a
  test next to unexported Go code. Its own worktree would let it write
  failing tests that become regression tests. Cost: disk and setup time.
- **Drive the running app.** Probe the path a user takes (HTTP, CLI) and check
  side effects, such as rows written and messages sent. Needs a way to start
  the app for each project.
- **Several models.** Send the same brief to two or more models and merge the
  verified findings. Different models miss different things. Cost: tokens
  grow with each model.
