---
name: go-verify
description: Proves a Go change works by running it. Checks build, vet, format and race-enabled tests, breaks each changed behavior on purpose to show a test catches it, and proves the one fact the change is safe because of. Reports; doesn't fix. Use when asked to verify Go code, and on your own after writing Go code, before you commit or stop for review.
argument-hint: "[commit, branch or path to verify; default: this branch vs its base]"
context: fork
background: false
---

# Verify Go

Prove the change works by running the real code. "It compiles", "the tests pass" and "I read it and it looks right" are not proof. Report what you ran and what it printed. Don't fix anything. The user decides what to act on.

Scope from the user: $ARGUMENTS

## How sure are you

For every claim in the report, say how far down this list it got:

1. **Said.** You claim it. Worth nothing on its own.
2. **Pointed.** You cite the `file:line` that makes it true.
3. **Traced.** You walked the bad case step by step and it can't happen.
4. **Ran.** A test or command calls the real code and would fail if you were wrong.

Aim for 4 on anything the change's safety depends on. When you stop short, say so.

## 1. Pin the scope

- With no argument, the scope is this branch against its merge base with the base branch, plus uncommitted changes: `git diff <merge base>` and `git status --short`.
- The base branch is what `~/.claude/bin/base-branch` prints. If it fails, stop and report its message.
- Fail here if the ref doesn't resolve or no `.go` file changed. Don't go on with an empty scope.
- For each changed `.go` file, find its module (the nearest folder with a `go.mod`) and its package. Run every Go command from the module folder.
- Find the packages in the same module that import a changed package: `go list -f '{{.ImportPath}}: {{join .Imports " "}}' ./... | grep <changed package>`.

## 2. State the intent

Write two to four lines on what the change should do, from the handoff file, the ticket, the commits and the PR. Each check below tests against this. If you can't tell what it should do, stop and report that, with verdict inconclusive.

## 3. Run the mechanical checks

Run these on the changed packages, plus the packages that import them for `go test`. Use the project's own test command (Makefile, test script, README) if it has one.

```sh
goimports -l <changed files>   # also covers gofmt
go build ./...
go vet <packages>
staticcheck <packages>          # skip if not installed, and say so
go test -race -count=1 <packages>
```

Paste each command and its result. If a test needs something you can't reach (a database, a network service), mark it **not run** and give the reason. Don't count it as a pass.

## 4. Prove the tests catch the change

A passing test proves nothing until you've seen it fail. For each behavior the change adds or alters:

1. Find the test that covers it. None is a finding.
2. Copy the source file somewhere safe, then break the behavior with the smallest edit: flip a condition, drop a call, return the wrong value or a `nil` error.
3. Run that test. It must fail, and fail for this reason.
4. Copy the original back with `command cp -f`, then confirm with `cmp` that the file matches the saved copy. Never leave a broken file behind, and never use `git checkout` or `git stash` on a file with uncommitted work.

A test that still passes with the behavior broken is a finding. Also flag tests that:

- Work out the expected value the same way the code does, so they can never disagree with it. Expected values come from the requirement or a known literal.
- Assert on internals (call order, private helpers), so they break on a refactor that changes no behavior.
- Fake your own code rather than a real boundary (an outside service, the clock, randomness).
- Check an error's message where callers branch on its type with `errors.Is` or `errors.As`.

## 5. Find the one fact it's safe because of

Most changes that look risky are safe because of one fact, such as "this only runs after the token is revoked" or "every caller already checks for `nil`". Name that fact, then prove it with a test or a short program that calls the real code. Spend your time here, not on a long list of maybes.

Then look where grep stops:

- Callers outside the diff, including other modules in the repo.
- Data other code reads: JSON tags, database columns, queue message shapes, settings keys.
- Error paths: what an outside service's error turns into, and what the user sees.
- Goroutines and shared state: run the touched tests with `-race -count=10`.

Keep a risk only when a run shows it. List what you checked and cleared on its own.

## 6. Check the standards

Read the project's coding standards first: whatever its `CLAUDE.md` names. Use `~/.claude/rules/go.md` where they say nothing. For each break, cite the rule and the `file:line`. Mark judgment calls as such, and skip what `gofmt`, `vet` or `staticcheck` already caught.

## Report

Keep the standards and the correctness findings apart. Don't let one hide the other.

- **Intent:** the lines from step 2.
- **Checks:** one line for each command in step 3: pass, fail or not run, with the output for any failure.
- **Tests that catch the change:** for each behavior, the test, the edit you made, and whether the test failed. List behaviors with no test that catches them.
- **Safe because:** the one fact, how sure you are (1–4), and the proof.
- **Correctness findings:** each with the command, what it printed, and what the intent needs instead. Leave out anything you didn't run.
- **Standards findings:** each with the rule, the `file:line`, and hard break or judgment call.
- **Cleared:** what you checked that turned out fine.
- **Verdict:** verified, not verified, or inconclusive, with one line on why. Say inconclusive when a check that matters couldn't run.

Write any secrets as `<REDACTED>` in commands and output.

If the verdict is verified, run `~/.claude/bin/verify-gate stamp go-verify` last. It records the pass that lets `git commit` through.
