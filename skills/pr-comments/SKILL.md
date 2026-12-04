---
name: pr-comments
description: Walks through a PR's open review comments one at a time: explains each, gives options, makes the chosen fix, drafts a reply without posting it, and thumbs-ups comments already addressed. Use when asked to address, resolve or go through PR or Qodo comments.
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

1. Quote it in full, with its link. Then explain it in plain words: what the reviewer thinks is wrong and in which case.
2. Read the code it points at. Check whether the claim holds; say so if it doesn't.
3. Give the options, each with pros, cons, a rough line count and any precedent in the code (`file:line`). Include "no code change, reply only" when it fits.
4. **Stop** and wait for the user's choice. Don't edit code before they choose.
5. Add the fix to the handoff file's **Review fixes**, make it, then finish it as `~/.claude/skills/handoff/steps.md` says.
6. Draft a reply: what changed and where, or why nothing did. Run `unslop` on it and show it. Post it only if the user asks, as a reply in the thread:
   `gh api -X POST "repos/$O/$R/pulls/$N/comments/<comment id>/replies" -f body=@<file>`
7. Move to the next comment when the user says so, for example "I posted it, next".

Never resolve a thread unless the user asks.

## Thumbs-up addressed comments

When the user asks, add a thumbs-up to each open comment the code already addresses and that the user hasn't reacted to yet:

```bash
gh api -X POST "repos/$O/$R/pulls/comments/<comment id>/reactions" -f content=+1
```

List the ones you reacted to.
