---
name: pr-comments
description: Walks through a PR's open review comments one at a time: explains each, autofixes clear-cut ones, gives options for the rest, makes the chosen fix, drafts a reply without posting it, and thumbs-ups comments already addressed. Use when asked to address, resolve or go through PR or Qodo comments.
argument-hint: "[PR number; default: this branch's PR] [reviewer login to limit to]"
---

# PR comments

Arguments: $ARGUMENTS

This branch's PR: !`~/.claude/scripts/branch-pr`

Take the PR number from the arguments if given, else the one above. If there's no PR, say so and stop. Below, `O/R` is the repo and `N` the PR number.

## List the open comments

Fetch the open review threads:

```bash
gh api graphql -F o="$O" -F r="$R" -F n="$N" -f query='query($o:String!,$r:String!,$n:Int!){repository(owner:$o,name:$r){pullRequest(number:$n){reviewThreads(first:100){nodes{isResolved isOutdated path line comments(first:50){nodes{databaseId author{login} body url reactions(content:THUMBS_UP){viewerHasReacted}}}}}}}}' \
  --jq '.data.repository.pullRequest.reviewThreads.nodes[] | select(.isResolved | not)'
```

Bots such as Qodo also post findings as review bodies and top-level comments:

```bash
gh pr view "$N" -R "$O/$R" --json reviews,comments \
  --jq '[.reviews[], .comments[]] | map(select(.body != "")) | .[] | {author: .author.login, url, body}'
```

If the arguments name a reviewer, keep only their comments. Check the handoff file's **Review fixes** and the diff for what's already done. An outdated thread may already be addressed. Show the user a numbered list: reviewer, `file:line`, one-line summary, and whether the code already addresses it.

## Work through them, one at a time

For each comment, in order:

1. Quote it in full, with its link. Then explain it in plain words, in two or three sentences: what the code does today, what the reviewer thinks is wrong and in which case, and what they want changed.
2. Read the code it points at. Check whether the claim holds; say so if it doesn't.
3. **Autofix** when the claim holds and one fix is clearly right: the reviewer names it or the code leaves one sensible choice, it falls within the PR's scope of work (its ticket and the code it changes), and it changes no API, behaviour beyond the bug, or design decision. Say "Autofix:" and name the fix you picked in one line, with any real alternative you passed over and why. Then go to step 5.
4. Otherwise give the options, each with pros, cons, a rough line count and any precedent in the code (`file:line`). Include "no code change, reply only" when it fits. Always include "skip", which means no code change and no reply. Note each skip in the handoff file. **Stop** and wait for the user's choice. Don't edit code before they choose.
5. Add the fix to the handoff file's **Review fixes**, make it, then finish it as `~/.claude/skills/handoff/steps.md` says.
6. Draft a reply as the user would write it: one or two short sentences in the first person, naming what changed ("Renamed to `X`") or why nothing did. No code snippets or `file:line` lists. Don't state reasons, decisions, approvals or ticket text the user didn't give. Run `unslop` on it and show it.
7. Once the user approves the fix, or at once for an autofix, stage it and save its reply under the handoff file's **Next steps**, with the comment's link. Then go to the next comment.

Never resolve a thread unless the user asks.

## Finish

When the comments are done, or the user says to wrap up:

1. Commit the fixes as a new commit. Never amend. Ask whether the user wants one commit or one per comment.
2. Run the verify skills the project requires before a push. Push once they pass.
3. Post the saved replies, each as a reply in its thread:
   `gh api -X POST "repos/$O/$R/pulls/$N/comments/<comment id>/replies" -f body=@<file>`
   Post a reply that names a commit only after that commit is pushed. Then add the thumbs-ups below.
4. Offer to run `pr-description`, or the project's own, Manual QA included.

## Thumbs-up addressed comments

When the user asks, add a thumbs-up to each open comment the code already addresses and that the user hasn't reacted to yet:

```bash
gh api -X POST "repos/$O/$R/pulls/comments/<comment id>/reactions" -f content=+1
```

List the ones you reacted to.
