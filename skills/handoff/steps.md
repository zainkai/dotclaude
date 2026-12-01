# Finishing a step

1. If the step changed more than 250 lines of code, ask me whether to run `/simplify` on the diff, and run it only if I say yes. For smaller steps, don't run it or ask.
2. Run the tests that cover the code you touched, and fix any failures.
3. Update the handoff file: note the test results and mark the step in progress for review.
4. Stop. Tell me what changed, what you simplified (if anything) and how the tests went, then wait for my review.

Don't start the next step until I've reviewed this one. Tick the step `[x]` once I approve it. If I ask you to stage or commit a step's changes, treat that as my approval.
