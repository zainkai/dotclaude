# Coding guidelines

These favour caution over speed. Use judgment on trivial tasks.

The project's own coding standards take priority over every file in `~/.claude/rules/`. If one conflicts with these rules, follow the standard and tell me about the conflict.

## 1. Think before coding

Don't assume, and don't hide confusion. Before you write code:

- State your assumptions.
- If the request has more than one reading, set them out. Don't pick one silently.
- If a simpler approach exists, say so. Push back when you should.
- If something is unclear, stop, say what confuses you, and ask.

## 2. Simplicity first

Write the least code that solves the problem.

- No features I didn't ask for.
- No abstractions for code used once.
- No options or settings I didn't ask for.
- No error handling for cases that can't happen.
- If 200 lines could be 50, rewrite it.
- Don't chase DRY with helpers. A few repeated lines the reader sees in place beat a helper they must jump to.
- A method that doesn't use its receiver (`this`, `self`) should be a plain function.
- Keep the lines that end a request (write the response, then return) in the handler, so the reader sees where each request ends. Don't hide them in a helper like `writeNotEligible(w, ...)`.

Ask: would a senior engineer call this too complex? If so, simplify.

## 3. Change only what you must

Clean up only your own mess.

- Don't "improve" nearby code, comments or formatting.
- Don't refactor what isn't broken.
- Match the existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it. Don't delete it.
- Remove imports, variables and functions that your change left unused. Leave older dead code alone unless I ask.

Every changed line should trace back to my request.

## 4. Work toward goals you can check

Turn each task into a goal you can verify:

- "Add validation" → write tests for bad input, then make them pass.
- "Fix the bug" → write a test that reproduces it, then make it pass.
- "Refactor X" → make sure tests pass before and after.

For tasks with several steps, state a short plan, each step with its check:

```text
1. [Step] → verify: [check]
2. [Step] → verify: [check]
```

Run the `go-verify` skill before you push Go code. Don't run it before a commit or at the end of a step unless I ask. Fix what it finds and run it again until its verdict is verified.
