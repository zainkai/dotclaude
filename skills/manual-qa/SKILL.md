---
name: manual-qa
description: Writes manual QA steps for the change on this branch, waits for the user to approve them, then runs them locally and reports what worked and what didn't. Use when asked to write, check or run manual QA, and whenever you write or update a PR's Manual QA section.
argument-hint: "[\"run\" to run an approved plan; or notes on what to test]"
---

# Manual QA

Notes from the user: $ARGUMENTS

## Snapshot

Branch: !`git rev-parse --abbrev-ref HEAD`

Base: !`~/.claude/scripts/base-branch`

Files changed vs the base:
!`git diff --stat "$(git merge-base HEAD "$(~/.claude/scripts/base-branch)")"`

Working tree:
!`git status --short`

PR (if one exists):
!`~/.claude/scripts/branch-pr number,url,body`

The plan lives in `manual_qa_<ticket>.md` at the repo root (ticket named as for the handoff file, e.g. `manual_qa_abc_123.md`; `manual_qa.md` without one). Never commit it.

If `$ARGUMENTS` is `run` and the plan exists, go to step 2. Otherwise start at step 1.

## 1. Write the plan, then stop

If the PR already has a Manual QA section, start from it: keep its steps and fix only what is wrong or out of date.

Read the diff, the handoff file and the PR description. Find out what each change does from the outside: which endpoint, queue message or job, and which error codes. Read the handlers for real ports, paths, field names and error codes; don't guess them.

If the change consumes an event, grep the publishing service for the event name and read every place that publishes it, not just the one the ticket names. A route may publish it in cases the code doesn't expect. Give each publisher a test, and tell the user about any case the code handles badly before you finish the plan.

Ask where the plan runs if you don't know: this machine, or a server the user names. For a server, leave out deploy steps; the user deploys.

Write the plan in this shape:

````markdown
Run every step on <this machine, or the server>.

Env vars: <the test data in plain words, e.g. an account with two extra users>.
```bash
# Test data
ACCOUNT=<account_id>
USER=<login>

# Services
API=http://127.0.0.1:<port>
```

Helpers: calls that many tests use. Calls that change state print the HTTP status code.
```bash
# add_thing NAME: create a thing called NAME
add_thing() { curl -s -o /dev/null -w '%{http_code}\n' -X POST "$API/<path>" -d "{\"name\":\"$1\"}"; }
```

Setup: <one line>.
```bash
# <what this call does>
curl -s -o /dev/null -w '%{http_code}\n' -X POST "$API/<path>" -d '...'
```
**Expected result:**
- Status code: `201`.

---
- Happy path: <one line>
```bash
# Create the thing
add_thing qa-thing
# <what this call reads>
curl -s "$API/<path>?..." | jq '...'
```
**Expected result:**
- Status code: `201`.
- `<field>`: `<value>`.

---
- Sad path: <one line>
```bash
# <what this call does>
curl -s "$API/<path>?..."
```
**Expected result:**
- Status code: `400` with `<ERROR_CODE>`.
````

Rules:

- Keep the template's shape. No checkboxes, numbers, pass/fail functions or Cleanup section. The plan goes in the PR's Manual QA section as is.
- Never tell the tester to run unit tests or other code checks (`go test`, `pytest`, lint): CI runs them, and manual QA covers only what a person checks against running services.
- Start every service the plan needs with one call of the project's run command, not one call per service.
- The env vars section holds only variables. Service URLs go there, not in the steps.
- Put a call that more than one test uses in Helpers, with a one-line comment giving its arguments. Keep calls used by one test inline.
- Cover the happy path, the edges (window bounds, empty results, repeats) and the sad paths (bad input, missing data, a dependency's error).
- Every command runs as written, after Setup. Placeholders go only in the env vars section.
- Every **Expected result** gives status codes and exact values, so pass or fail needs no judgment. A dev database holds other data, so describe a list by what it holds ("holds the new item"), not as an exact list like `[]`.
- A step that changes state leaves nothing active behind, or a later step undoes it.
- Send the fields a create call needs; read the handler and DB code for defaults.
- Never tell the tester to run a Claude skill: describe the test data in plain words. When you run the plan, create it with the project's tools, and create everything up front, since adding data later can hit limits.
- Events or queue messages: record them to a file, clear it at the start of each test, and filter by the test's user, so a retry of an earlier message doesn't change the count. Check retries with the queue's own counters: save the count before, print the difference after. Put a test that leaves a message retrying last.
- Prefer API calls over log greps. If a test must grep a log, check first with `pgrep -af <service>` which process logs where: a local run may sit beside a supervised copy.
- Leave out a test that needs a browser, a settings change, a service restart or prod data, and tell the user why. Ask before planning a settings change or restart.

Save the plan, show it to the user in full, and **stop**. Don't start a service, create data or run a command until the user approves it. Make the changes they ask for and show it again.

## 2. Run the approved plan

If the plan runs on a server you can't reach, say so and stop.

Keep a Markdown transcript in `manual_qa_<ticket>_transcript.md` beside the plan (`manual_qa_transcript.md` without a ticket). Start it fresh on each run, and never commit it. Add to it after each step, not at the end.

The transcript matches the QA section line by line. Copy the plan's QA section (or the PR's, if the user gave you that) word for word: the same headings, numbered steps, checklist items, commands, prose and **Expected result** blocks, in the same order. Add only the following:
- A header: the PR or ticket, the host, the date, the deployed commit, the line "Under each expected response is the **Actual result** from this run, then PASS/FAIL. Tokens are redacted.", and an overall line with counts per section, e.g. `**Overall: Setup 3/3 PASS, Happy path 5/5 PASS, Sad path 1/2 PASS, 1 FAIL.**`
- In the env vars block, real values in place of the placeholders. Replace a token with `<redacted: token for <user>>`. A short line under the block says where the test data came from (e.g. existing accounts, and why).
- After each numbered Setup step, an indented `**Actual result:** <what you saw> **✅ PASS**` line.
- Under every **Expected result** (or `Expect:`), an **Actual result** block, then the verdict:

````markdown
- [x] <step title, word for word>
```bash
<commands, word for word>
```
Expected response: <word for word, with its example body>

**Actual result** (<test data used>, <time, e.g. 22:21Z>):
```
$ <command as run, when the step has more than one>
HTTP 200
{
  "<field>": "<value>"
}
```
**✅ PASS**: <one line tying the output to each expected point>.
````

- A step with stages (e.g. before and after a manual action) gets an **Actual result** block under each stage's expected response, and an `**Actual result:**` line for the manual action itself (who did it, when).
- Tick a checklist item (`- [x]`) once it has run, pass or fail. Leave `- [ ]` for a step not run.
- Verdicts: `**✅ PASS**: …`, `**❌ FAIL**: <field> was <actual>, expected <expected>.`, `**⚠️ Not run**: <reason>.` A pass that needed a retry or has a caveat is `**✅ PASS, with a note**: …`, saying what happened and why.
- Show the bodies a step checks in full, pretty-printed, and the real HTTP status. Shorten long bodies it doesn't check with `…`. Include supporting checks (a direct upstream call, a log grep, a `diff`) in the same block under a `# ` comment.
- A `# ` line inside the block explains anything off-plan: a rerun, a step fix, a workaround, a log line that matters.
- If a step ran more than once, show the run that counts, and mention the others in the verdict line.
- No other sections: no raw log dumps, pause/resume notes or separate summary table. Keep anything else (test data creation, full logs) out of the transcript, or in a separate file.
- Redact tokens and passwords.

1. Setup: start the plan's services with `run-local` (or the project's own run skill). Create the test data the plan describes, and write the real values into the env vars section.
2. Run each step in order, as written, and compare the output with every line of **Expected result**:
   - all match: passed;
   - any differs: failed; keep the command, the expected value and the actual output;
   - can't run (service down, missing data): **not run**, with the reason.
3. If a step itself is wrong (a bad port, path or field name), fix it, run it again and note the fix. Never change an **Expected result** to match the output, and never change code: a code bug is a failure to report.
4. Check that nothing the steps created is still active.
5. Stop the services and background shells you started, as `run-local` says.

## Report

- **Setup:** where it ran, services and test data.
- **Worked:** each step that passed, one line each, marked **PASSED**.
- **Didn't work:** each failed step, marked **FAILED**, with the command, each value that differed (expected and actual), and whether the code or the step is at fault.
- **Not run:** each step skipped and why, and any test left out of the plan.
- **Step fixes:** each step you changed, and why.
- **Transcript:** the transcript file's path. It follows the QA section line by line, with each actual result under its expected response.

Redact tokens and passwords. If the user asked to update the PR, or asked to "verify and update" and the run passed, copy the plan into the PR's Manual QA section. Otherwise offer to; don't edit the PR without a yes.
