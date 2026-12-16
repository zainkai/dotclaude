# dotclaude

My Claude Code setup. The layout matches `~/.claude`.

| File | Loads | Linked to |
| :-- | :-- | :-- |
| `CLAUDE.md` | every session | `~/.claude/CLAUDE.md` |
| `rules/handoff.md`, `rules/coding-guidelines.md` | every session | `~/.claude/rules/` |
| `rules/go.md` | when Claude touches a `.go` file | `~/.claude/rules/` |
| `rules/bitly-*.md` | every session; Bitly-only, gitignored | `~/.claude/rules/` |
| `skills/handoff/` | on demand, or by Claude on Jira ticket work | `~/.claude/skills/handoff` |
| `skills/go-verify/` | on demand, or by Claude after it writes Go | `~/.claude/skills/go-verify` |
| `skills/unslop/` | on demand, or by Claude before it posts text | `~/.claude/skills/unslop` |
| `skills/pr-comments/` | on demand, or by Claude when asked to go through PR comments | `~/.claude/skills/pr-comments` |
| `skills/wait-what/` | only when I type `/wait-what` | `~/.claude/skills/wait-what` |
| `skills/let-me-take-the-wheel/` | only when I type `/let-me-take-the-wheel` | `~/.claude/skills/let-me-take-the-wheel` |
| `skills/mine-chats/` | only when I type `/mine-chats` | `~/.claude/skills/mine-chats` |
| `skills/organize-tickets/` | only when I type `/organize-tickets` | `~/.claude/skills/organize-tickets` |
| `skills/manual-qa/`, `skills/run-local/`, `skills/pr-description/` | on demand, or by Claude | not linked: I use Bitly versions; copy or link to use |
| `skills/sync-branch/` | only when I type `/sync-branch` | not linked: I use a Bitly version; copy or link to use |
| `references/google-go/` | read by Claude when `go.md` points there | none |

`references/` (Google's Go guide, fetched from google/styleguide) are gitignored.

## Push gate

`scripts/verify-gate` blocks Claude's `git push` until a verify skill has passed on the branch's changes: every file that differs from the merge base with `scripts/base-branch`, committed or not. Each skill records its pass when it ends; any later edit needs a new pass. Add the hook to `~/.claude/settings.json`, and add one with `bitly-verify` to the bitly repo's `.claude/settings.local.json`:

```json
"hooks": {
  "PreToolUse": [{
    "matcher": "Bash",
    "hooks": [{"type": "command", "if": "Bash(git push*)",
               "command": "$HOME/.claude/scripts/verify-gate check go-verify"}]
  }]
}
```

The `if` also matches commands Claude Code can't parse, such as heredocs, `$(...)`, `${...}` and `export`. The script skips any command without `git push`.

`scripts/base-branch` prints the branch a repo merges into. Set it once per repo with `git config claude.base <remote>/<branch>`. `scripts/branch-pr` prints the current branch's PR in that base's repo.

## Markdown lint

`scripts/lint-md` runs markdownlint-cli2 on the tracked `.md` files, with the rules in `.markdownlint-cli2.jsonc`. Pass `--fix` to fix what it can. GitHub runs it on every push and pull request.

## Status line

`scripts/statusline` shows the model, git branch, share of the context window used, lines added and removed, and the session's total cost, such as `Opus 5.5 | main | 42% ctx | +120 -34 | $0.42`. It needs `jq`. Add to `~/.claude/settings.json`:

```json
"statusLine": {"type": "command", "command": "$HOME/.claude/scripts/statusline"}
```

## Install

```sh
R=~/src/github.com/zainkai/dotclaude
ln -s $R/CLAUDE.md ~/.claude/CLAUDE.md
ln -s $R/rules ~/.claude/rules
ln -s $R/scripts ~/.claude/scripts
ln -s $R/skills/handoff ~/.claude/skills/handoff
ln -s $R/skills/go-verify ~/.claude/skills/go-verify
ln -s $R/skills/unslop ~/.claude/skills/unslop
ln -s $R/skills/pr-comments ~/.claude/skills/pr-comments
ln -s $R/skills/wait-what ~/.claude/skills/wait-what
ln -s $R/skills/let-me-take-the-wheel ~/.claude/skills/let-me-take-the-wheel
ln -s $R/skills/mine-chats ~/.claude/skills/mine-chats
ln -s $R/skills/organize-tickets ~/.claude/skills/organize-tickets
```
