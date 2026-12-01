---
name: let-me-take-the-wheel
description: "I write the code for one handoff step: pick a step at random by difficulty, give me the bullets and boilerplate, then review my work."
argument-hint: "easy | medium | hard | review"
disable-model-invocation: true
allowed-tools: Bash(shuf:*), Bash(git status:*), Bash(git diff:*), Bash(git rev-parse:*), Read, Edit, Write
---

# Let me take the wheel

I want to write the code for a step myself. You pick the step, set me up, then review what I wrote as you would review your own code.

Argument: $ARGUMENTS

Branch: !`git rev-parse --abbrev-ref HEAD`

Working tree:
!`git status --short`

Find the handoff file for this branch as `~/.claude/rules/handoff.md` says. If there is none, or it lists no unchecked steps, tell me and stop.

- `easy`, `medium` or `hard`: run **Start**.
- `review`, or I say I'm done after a Start: run **Review**.
- Anything else, or nothing: ask which of the four I want.

## Start

1. Collect every unchecked step under **Implementation steps** and **Review fixes**. Skip steps that wait on an earlier unchecked step, and steps already marked `(I'm driving)`.
2. Rate each one:
   - **easy:** one file or function, a pattern nearby to copy, a few test cases.
   - **medium:** a new function or two in a few files, with error paths and a table test.
   - **hard:** across packages, or with order, retry or idempotency concerns, or design calls the step leaves open.
3. Keep the steps that match my pick. If none do, show me each unchecked step with its rating and ask what to do. Otherwise number them and pick one with `shuf -i 1-<count> -n 1`. Tell me the number it drew.
4. Read the code the step touches, and the project's standards that cover it, as you would before you write it yourself.
5. Give me:
   - the step, quoted from the handoff file;
   - a bullet list of what to build, in order, each with its `file:line`, and the tests to write;
   - the existing code to copy or call, with `file:line`;
   - the standards that apply, by file and rule;
   - the check that proves the step is done.
6. Write the boilerplate: new files, function and type signatures with doc comments, and a test function with its table shape and one named case per behavior to test. Put `TODO(me):` comments where my code goes, one per bullet. Don't write the logic or the test bodies. The code must build and vet. Stubs return zero values or a "not implemented" error.
7. In the handoff file, add `(I'm driving, <difficulty>, from <HEAD sha>)` to the step and list the boilerplate files under it.
8. Stop. Tell me to run `/let-me-take-the-wheel review` when I'm done.

If the working tree had changes before step 6, tell me first: the review will include them.

## Review

1. Find the step marked `(I'm driving ...)`. Review the diff from its sha plus uncommitted changes, and read every changed file in full.
2. Run the checks you'd run on your own code before you hand it over: the steps in `~/.claude/skills/handoff/steps.md` up to the handoff update, `~/.claude/rules/coding-guidelines.md`, the project's standards and instructions, and every verify skill they require before a commit (such as `go-verify`). Also check:
   - every bullet from Start is done, and nothing beyond the step's scope;
   - no `TODO(me):` is left;
   - the tests cover each behavior, and fail when the code is broken;
   - the code matches its neighbours' style.
3. Don't change my code. Report:
   - **Checks:** each command, pass or fail, with output for failures.
   - **Fixes:** what to change, with `file:line`, why, and the rule or test behind it. Put must-fix first, then should-fix, then nits.
   - **Done well:** one or two lines, only if true.
   - **Verdict:** ready, or not ready.
4. Update the handoff file with the verdict and the open fixes. Ask whether I'll fix them or you should.
5. When I've fixed them, run Review again. Once the verdict is ready, drop the `(I'm driving ...)` marker and follow `steps.md` from the handoff update on.
