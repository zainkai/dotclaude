# dotclaude

My Claude Code setup. The layout matches `~/.claude`.

| File | Loads | Linked to |
| :-- | :-- | :-- |
| `CLAUDE.md` | every session | `~/.claude/CLAUDE.md` |
| `rules/handoff.md`, `rules/coding-guidelines.md` | every session | `~/.claude/rules/` |
| `rules/go.md` | when Claude touches a `.go` file | `~/.claude/rules/` |
| `skills/handoff/` | on demand, or by Claude on Jira ticket work | `~/.claude/skills/handoff` |
| `skills/go-verify/` | on demand, or by Claude after it writes Go | `~/.claude/skills/go-verify` |
| `skills/unslop/` | on demand, or by Claude before it posts text | `~/.claude/skills/unslop` |
| `skills/wait-what/` | only when I type `/wait-what` | `~/.claude/skills/wait-what` |
| `skills/let-me-take-the-wheel/` | only when I type `/let-me-take-the-wheel` | `~/.claude/skills/let-me-take-the-wheel` |
| `references/google-go/` | read by Claude when `go.md` points there | none |

`references/` (Google's Go guide, fetched from google/styleguide) are gitignored.

## Commit gate

`scripts/verify-gate` blocks Claude's `git commit` until a verify skill has passed on the current changes. Each skill records its pass when it ends; any later edit needs a new pass. Add the hook to `~/.claude/settings.json`, and add one with `bitly-verify` to the bitly repo's `.claude/settings.local.json`:

```json
"hooks": {
  "PreToolUse": [{
    "matcher": "Bash",
    "hooks": [{"type": "command", "if": "Bash(git commit*)",
               "command": "$HOME/.claude/scripts/verify-gate check go-verify"}]
  }]
}
```

`scripts/base-branch` prints the branch a repo merges into. Set it once per repo with `git config claude.base <remote>/<branch>`.

## Status line

`scripts/statusline` shows the model and the session's total cost, such as `Opus 5.5 | $0.42`. It needs `jq`. Add to `~/.claude/settings.json`:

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
ln -s $R/skills/wait-what ~/.claude/skills/wait-what
ln -s $R/skills/let-me-take-the-wheel ~/.claude/skills/let-me-take-the-wheel
```
