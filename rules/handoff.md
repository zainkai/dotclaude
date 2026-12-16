# Handoff file (`000_claude/<ticket>/handoff.md` at repo root)

Each ticket's files (handoff, manual QA plan, transcripts, notes) live in one folder named after the Jira ticket: key lowercased, hyphen → underscore (`SQ-5002` → `000_claude/sq_5002/`). Take the key from my message or the branch name, and drop part suffixes (`kturk/sq-5002-3-...` → `SQ-5002`). Without a ticket, use `000_claude/notes/`. The handoff file is `handoff.md` in that folder. Put any other file you write for the ticket there too, not at the repo root.

**Before starting any work:** check whether the handoff file for the current ticket exists (also glance at other `000_claude/*/handoff.md` files if the ticket is unclear).

- If it exists, read it first and treat it as the context for the current work.
- If its **Branch** doesn't match the current branch, it belongs to other work. Tell me, and don't act on it until I confirm.

**If there's no handoff file for the ticket and the work comes from a Jira ticket** (a ticket key like `SQ-1234` in my message or the branch name), create one with the `handoff` skill before writing any code. Fill it from the ticket, the branch and the conversation so far.

**Keep it current as the conversation goes on.** Update the handoff file when any of these happen, without being asked:

- a decision is made (or an approach is rejected), with the reason
- a task is finished, or a new one is found
- a gotcha, blocker or open question comes up, or is resolved
- review feedback arrives or is addressed
- the next steps change

Keep edits small and remove anything stale. Never commit anything in a ticket folder.

## Working through steps

Put the plan in the handoff file's **Implementation steps**. Work through them and the **Review fixes** one at a time. When a step's check passes, read `~/.claude/skills/handoff/steps.md` and follow it before you do anything else.

## Asking me to choose

When you ask me to pick between options, give each its pros, cons and a rough count of lines changed, added and removed (`~40 added, ~10 removed`). Record open choices the same way under **Open questions** in the handoff file.
