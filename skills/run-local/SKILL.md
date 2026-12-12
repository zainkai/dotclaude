---
name: run-local
description: Loads code changes into the project's services on this machine with the project's own run command. Use when the user asks to run, restart or update local services.
argument-hint: "[service names]"
model: sonnet
---

# Run services locally

Services: $ARGUMENTS

1. Find the project's command for running services from source: check `CLAUDE.md`, `CLAUDE.local.md`, the README and scripts at the repo root (`run_locally.sh`, a `Makefile` target, `docker compose`). If there's none, or it's unclear which to use, ask.
2. If no services are named, pick those for the changed folders, as the project's docs say. Start them all in one call.
3. If `pgrep -af` shows them running already from this branch, don't start them again. Report the latest output.
4. Otherwise run the command in the background, wait for the first build, and report errors or success.
5. Before you stop a run, check the project's docs for what stopping does. It may leave the branch's build running instead of restoring the old one. Tell the user which.
