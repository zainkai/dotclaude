---
name: pr-description
description: Writes or updates the PR description from the current branch in the repo's PR template, with Manual QA from manual-qa. Use when opening a PR or when asked to update a PR description.
argument-hint: "[notes for the description]"
model: sonnet
---

# PR description

Notes from the user: $ARGUMENTS

## Snapshot

Branch: !`git rev-parse --abbrev-ref HEAD`

Base: !`~/.claude/scripts/base-branch`

Commits on this branch vs the base:
!`git log --oneline "$(git merge-base HEAD "$(~/.claude/scripts/base-branch)")"..HEAD`

Files changed vs the base:
!`git diff --stat "$(git merge-base HEAD "$(~/.claude/scripts/base-branch)")"`

PR (if one exists):
!`~/.claude/scripts/branch-pr number,url,body`

## Steps

1. Read the diff vs the base, the handoff file and the current PR body. Describe the code as it is now, not as it was in earlier commits.
2. Use the repo's PR template (`.github/pull_request_template.md` or similar) or the current body's shape. If there's neither, use:

   ````markdown
   ### Ticket
   <link to the ticket named in the branch>

   ### Description
   - <one short bullet per change a reviewer should know about>

   ### Manual QA
   <the plan from manual-qa>
   ````

   - **Description:** short bullets preferred; use a short paragraph only when bullets would read worse. No checkboxes, no internals a reviewer doesn't need. Drop notes that no longer hold, such as "Stacked on #…" after that PR merged, or behavior a later commit changed.
   - **Manual QA:** run `manual-qa`, or the project's own QA skill.
3. Run `unslop` on the Description bullets.
4. Show the whole description.
5. Post it:
   - **Existing PR:** if the user asked you to update the PR, run `gh pr edit <number> -R <repo> --body-file <file>`. Otherwise ask first.
   - **New PR:** write it to a temp file for the user's PR tool (`gh pr create --body-file <file>`, or what the project uses). Don't open the PR unless the user asks.
