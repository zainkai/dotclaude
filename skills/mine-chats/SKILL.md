---
name: mine-chats
description: "Reads my past Claude Code chats and suggests changes to my dotclaude skills, or new skills."
argument-hint: "[days to look back; default 30] [project path substring]"
disable-model-invocation: true
context: fork
---

# Mine chats

Read my past chats and suggest changes to the skills in `~/src/github.com/zainkai/dotclaude/skills/`, or new skills. Report only. Don't edit any file.

## 1. Read what exists

Read every `SKILL.md` in `~/src/github.com/zainkai/dotclaude/skills/`, then `CLAUDE.md` and `rules/` in that repo, and the memory files under `~/.claude/projects/*/memory/`. List the other skills in `~/.claude/skills/` by name only; they live in other repos.

## 2. Build the digest

```sh
~/.claude/skills/mine-chats/digest $ARGUMENTS > /tmp/mine-chats.md
wc -c /tmp/mine-chats.md
```

Each chat starts with `## <date> <session id> <title>`. Lines starting `>` are my prompts, `ai:` lines are the end of your reply before each prompt, and the bracketed lines mark skill calls, rejected tool calls and interrupts. Read the whole file, in parts if it's large. To see more of one chat, read `~/.claude/projects/*/<session id>*.jsonl`.

## 3. Look for

- **Corrections after a skill ran:** I rejected, interrupted or redid what a skill did. The skill needs a change.
- **The same ask in two or more chats:** the same steps, the same instructions typed out, the same follow-up after a task. That's a new skill, or a step missing from an old one.
- **Rules I repeat:** the same correction in several chats ("don't commit", "cut it down"). Say whether it belongs in a skill, a rule file or `CLAUDE.md`. Skip it if a rule or memory already covers it and you followed it.
- **Skills I never call:** say so, with the date range checked.

Ignore one-off requests and ticket details. Each suggestion needs evidence from at least two chats, or one clear correction of a skill.

## Report

- **Skill updates:** for each, the skill, the change as a short diff or the exact lines to add, and the evidence.
- **New skills:** for each, the name, what it does, when it should run (on demand only, or by Claude too), a draft `description`, and the evidence.
- **Other:** rule or `CLAUDE.md` changes, and unused skills, one line each.

Evidence is the date, the first 8 characters of the session id, and my words quoted short. Rank each list by how often the pattern shows up. Say how many chats and what date range you read. Redact secrets.
