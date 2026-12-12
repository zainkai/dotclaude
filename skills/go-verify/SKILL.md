---
name: go-verify
description: Checks a Go change by running format, build, vet, staticcheck and race-enabled tests, then checks it against the coding standards. Reports; doesn't fix. Use when asked to verify Go code, and on your own before you push Go code.
argument-hint: "[commit, branch or path to verify; default: this branch vs its base]"
model: sonnet
context: fork
background: false
---

# Verify Go

Check the change by running it. Report what you ran and what it printed. Don't fix anything.

Scope: $ARGUMENTS. If empty, the diff from the merge base with `~/.claude/scripts/base-branch` plus uncommitted changes. Stop if the base doesn't resolve or no `.go` file changed. Run Go commands from each changed file's module folder.

## 1. Run the checks

On the changed packages and the packages that import them:

```sh
goimports -l <changed files>
go build ./...
go vet <packages>
staticcheck <packages>          # skip if not installed, and say so
go test -race -count=1 <packages>
```

A test that needs a service you can't reach is **not run**, not a pass. If a test fails, run it again at the base in a temporary worktree, then remove the worktree. If it fails the same way there, list it as pre-existing; it doesn't change the verdict. A changed behavior with no test is a finding.

## 2. Check the standards

Always run this step. A report without it is incomplete.

Use the project's standards first, then `~/.claude/rules/go.md`. Cite the rule and `file:line`. Skip what the tools already caught.

## Report

- **Checks:** pass, fail or not run for each command, with output for failures.
- **Findings:** test gaps and standards breaks, each with its `file:line`.
- **Verdict:** verified, not verified, or inconclusive, with one line on why.

Redact secrets. If the verdict is verified, run `~/.claude/scripts/verify-gate stamp go-verify` last.
