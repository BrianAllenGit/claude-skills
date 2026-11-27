---
name: execute-plan
description: Use when the user says to execute, run, implement or build an approved plan ("execute the plan", "run it", "go build this plan"). The main session orchestrates - one fresh cheap subagent per task, sealed reviewers, disputes bubbled up to the orchestrator, progress in a run log.
---

# Execute plan

The main session is the orchestrator. It dispatches one fresh subagent per task with a complete brief, reviews each with a sealed reviewer, verifies against the real system (tests, diff), and logs progress so a crash can resume. Cheap models wherever possible. Disputes bubble up to the orchestrator. Only real forks go to the user.

Adapted from obra/superpowers (7.0.2). See the repository README and `LICENSE-superpowers` for attribution and the upstream MIT license. Plans come from the `spec-then-plan` skill.

## Setup

- Set `DOCS_DIR` (default `./docs`), the same folder `spec-then-plan` uses. Run logs live in `$DOCS_DIR/plans/<plan-basename>-run-log.md`.
- Model tiers: this skill talks about `fast`, `standard` and `strongest` tiers. With Claude Code, map them to `haiku`, `sonnet` and your session's own model (omit `model`). Adjust to whatever you have.
- Status line: every worker and reviewer ends its final message with one line in this shape, which the orchestrator reads with the status word:
  `STATUS · <one line, verified state> · EVIDENCE · <report path, commit shas> · WAITING ON · <who or nothing> · NEXT CHECK · <when or none> · RISK · <one line or none>`

## Rules of the run

- **Central string.** Read the plan's `## Central string`. Every brief starts with it. After each task, and again on the final result, check the work against it before calling it done. A task that passes its tests but does not serve the central string is not done.
- **Run end to end.** No check-ins between tasks, no "should I continue?", no progress summaries. The user asked for execution, so execute.
- **The orchestrator does not implement.** Exception: a trivial one-line edit that a dispatch would cost more than. Never fix review findings yourself, resume or re-dispatch the implementer.
- **Verify, never relay.** A worker saying "done" is a claim. Before marking a task done, run the task's tests yourself (focused, not the full suite) and read the diff. A reviewer's "approved" is a claim too.
- **One implementer at a time.** Never run implementers in parallel on the same checkout.
- **Workers never dispatch subagents.** The dispatch says so. A reviewer a worker spawned duplicates yours and counts for nothing.
- **Project rules bind.** Read the repo's `CLAUDE.md` or README before Task 1 and put the binding rules in every dispatch. Typical ones: work on a feature branch created at the start of the run, push the branch only in the final step and open a pull request for the user to merge, never push to the main branch, run commands the way the project documents (container, virtualenv), databases local or test only. **Never touch production**: no production connections, credentials or deploy actions in any dispatch; production steps are the user's.

## Models (set at dispatch, always explicit)

An omitted model inherits your own, the most expensive. Always set the model on the dispatch.

| Work | Tier |
|---|---|
| Mechanical: renames, find-replace, boilerplate, docs, moving files, simple tests from a spelled-out spec, single-file fixes | `fast` |
| Normal implementation, multi-file integration, every task reviewer and re-reviewer | `standard` |
| Final whole-change review, and resolving disputes | `strongest` (your own model; say so in the run log) |

Turn count beats token price: when a `fast` implementer is working from prose rather than spelled-out code and keeps stalling, move it up a tier rather than looping. Fix-loop rounds 3 and 4 go one tier above the stuck implementer.

## Disputes bubble up

Implementer vs reviewer disagreement, a plan that turns out wrong, a deviation, or a blocker: the worker reports both positions with evidence, the orchestrator reads them and decides.

- **Code-level calls are yours.** Decide, write `Decision: <what> | <why> | <cost if wrong>` in the run log, carry it into the next dispatch, keep going. The spec is the binding authority, the plan is its argument, your judgment settles what neither answers.
- **Go to the user only for:** an architectural fork, anything visual they should look at, or a hard block (including an irreversible or destructive action, a security-sensitive action, an outside-the-repo side effect the project rules do not allow, or a plan so broken every path forward is a guess). Pushing the feature branch and opening a pull request at the final step is allowed when the project rules say so; pushing to the main branch never is. Batch these into one numbered message with a recommendation each, and finish every task not blocked by them first.

## Setup steps

1. Read the plan once, plus its linked spec. Note the Global constraints and Review focus. Create a todo per task.
2. Find the run log: `$DOCS_DIR/plans/<plan-basename>-run-log.md`. If it exists, follow `references/run-log.md` to resume. Otherwise create it (first line `# Run log: <plan path>`).
3. Run the pre-flight scan, `references/preflight.md`. Table and decisions go in the run log.
4. Make a work dir for briefs, reports and diffs (a scratch directory, else `mktemp -d`). Never inside the repo, never commit these.

## Per task

1. **Record BASE:** `git -C <repo> rev-parse HEAD`. Log `Task N: started (base <sha7>, tier <fast|standard>)`.
2. **Write the brief** to `<work>/task-N-brief.md`, first line the plan's central string, then: the task's full text copied from the plan, the plan's Global constraints, interfaces from earlier tasks that the task text cannot know, your decisions that touch it, the project rules, and what proves it done (exact commands and expected output). Never make the worker read the whole plan. Do not paste prior-task history into it.
3. **Dispatch the implementer** (a fresh general-purpose subagent, tier per table) with `implementer-prompt.md`. Several small same-shape edits across files go in one dispatch, reviewed as one unit.
4. **Handle the report**, see `references/handling-reports.md`. On DONE, verify yourself: run the focused tests, read the diff.
5. **Write the review package:** `git -C <repo> log --oneline BASE..HEAD`, `git diff --stat BASE..HEAD`, and `git diff -U10 BASE..HEAD`, all into `<work>/review-<base7>-<head7>.diff`. Use the recorded BASE, never `HEAD~1`.
6. **Dispatch the sealed reviewer** (`standard` tier, read-only: a planning or review agent type with no write tools if you have one, else general-purpose with the read-only rule) with `task-reviewer-prompt.md`. Findings as text. Check afterwards that it left no stray files. Do not pre-judge findings and do not tell it what to ignore.
7. **Fix loop** if the review has spec FAIL, any Critical or Important finding, or a "cannot verify" item you confirmed as a gap: follow `references/fix-loop.md`, re-reading it each round. Bounded: 2 rounds with the same implementer, rounds 3 and 4 with a fresh one a tier up, then you adjudicate.
8. **Complete:** when the review is clean (or open findings are parked with decisions), append `Task N: complete (<base7>..<head7>, review clean | K parked)` to the run log, tick the task's checkboxes in the plan file, mark the todo done, move on.

Minor findings go in the run log as `Task N: minor (deferred): <one-liner>` and are handed to the final review. They never enter the loop.

## Waiting on workers

Do not poll with short timeouts, and do not sit in one open-ended wait. Do local work while they run (log updates, writing the next brief). When idle, wait in bounded stretches and chase any worker that finished without reporting.

## Final step

After the last task, follow `references/final-review.md`: whole-change review on your own model, one fix wave, full test suite, commit and push per project rules, set the plan status, update the log. Then the after-ship stages of the definition of done: schedule a monitor check (error tracker, logs, health check, for example a day after deploy) and a measure check (collect the plan's success metric) and write both results back to the plan. Report "shipped" until those pass, "done" after.

## Common rationalizations

| Excuse | Reality |
|---|---|
| "Close enough on spec compliance" | Spec gaps mean not done. Fix, or hit the cap and adjudicate. |
| "I'll fix it myself, dispatching is overhead" | Your fixes skip review and fill your context. Re-dispatch. |
| "One more round will converge" | Past the cap, rounds do not converge. Adjudicate. |
| "The reviewer will just find something new" | Re-reviews are scoped to the findings and the fix diff. New findings elsewhere are logged, not looped. |
| "The worker said it passed" | Run it. |
| "Run log is overhead" | It is what survives a crash or compaction. Without it, finished tasks get re-dispatched. |
| "I'll ask the user, it's a small call" | Code-level calls are yours. Only forks, visuals and hard blocks go to them. |
