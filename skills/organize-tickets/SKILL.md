---
name: organize-tickets
description: Moves handoff, manual QA and transcript files from the repo root into one 000_claude/<ticket>/ folder per ticket, reports tickets stuck in In Progress, In Review or In Test for more than 3 days, and offers to delete folders of Done tickets. Only when I type /organize-tickets.
disable-model-invocation: true
allowed-tools: Bash(git rev-parse:*), Bash(git status:*), Bash(ls:*), Bash(mkdir -p 000_claude/*), Bash(command mv -n *), Bash(rmdir .claude/*), Read
---
# Ticket files

Each ticket's working files live in `000_claude/<ticket>/` at the repo root, as `~/.claude/rules/handoff.md` says. `<ticket>` is the Jira key in lower case, with an underscore for the hyphen (`SQ-5055` → `sq_5055`).

Work from the repo root (`git rev-parse --show-toplevel`).

## 1. Sort loose files

List the untracked files at the repo root: `git status --short --untracked-files=all -- ':(top,glob)*'`. Move each into its ticket's folder with `mkdir -p` and `command mv -n`, renaming as below:

| At the root | In `000_claude/<ticket>/` |
| :-- | :-- |
| `handoff_<ticket>.md` | `handoff.md` |
| `manual_qa_<ticket>.md` | `manual_qa.md` |
| `manual_qa_<ticket>_transcript.md` | `manual_qa_transcript.md` |
| any other `*_<ticket>*.md` | its name with `_<ticket>` cut out |

- Move each old `.claude/<project>_<number>/` or `.claude/notes/` folder's files into the same folder under `000_claude/`, then remove the empty old folder with `rmdir`.
- If the target already exists, don't overwrite it. Tell me and leave the file where it is.
- For a root file with no ticket in its name (such as `notes.md`), ask me which ticket it belongs to, or whether to leave it. Ask about all of them in one question.

## 2. Check Jira

Collect the ticket keys from the folders in `000_claude/` whose names look like `<project>_<number>` (`sq_5055` → `SQ-5055`). If there are none, say so and stop.

Get the Atlassian cloud ID with `getAccessibleAtlassianResources`, then run two searches with `searchJiraIssuesUsingJql`:

1. Every key's status, with fields `summary` and `status`:
   `key in (<keys>)`
2. The stale ones, with fields `summary`, `status` and `changelog`:
   `key in (<keys>) AND status in ("In Progress", "In Review", "In Test") AND NOT status changed AFTER -3d`

Use the changelog to find the date each stale ticket entered its status. If a key doesn't exist in Jira, report it and leave its folder alone.

## 3. Report stale tickets

List each stale ticket as `KEY (status, since YYYY-MM-DD, N days): summary`. If none are stale, say so in one line.

## 4. Offer to delete Done tickets

For each ticket whose status category is Done, list the files in its folder (`ls -la 000_claude/<ticket>/`). Ask me in one multi-select question which folders to delete, showing each folder's files. Delete only the folders I pick, with `command rm -r 000_claude/<ticket>`. Never delete anything I didn't pick, and never delete without asking.

## 5. Sum up

In a few lines: what moved where, what stayed and why, the stale tickets and what you deleted.
