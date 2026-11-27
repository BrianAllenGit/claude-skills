# Run log and resuming

Part of the `execute-plan` skill. Conversation memory does not survive a crash or compaction, and orchestrators that lost their place have re-dispatched whole finished plans. The run log is the recovery map.

**Location:** `$DOCS_DIR/plans/<plan-basename>-run-log.md` (`DOCS_DIR` defaults to `./docs`). Append-only, one bullet per state change, newest at the bottom.

**First line:** `# Run log: <plan path>`

**Entries (examples):**
- `2026-11-26T14:02-07:00 setup: read plan and spec, project rules loaded, preflight table below`
- `Task 3: started (base a1b2c3d, tier fast)`
- `Task 3: implementer DONE (commits a1b2c3d..e4f5a6b), verified: 12/12 focused tests, diff read`
- `Task 3: review: spec PASS, 0 critical, 1 important`
- `Task 3: fix round 1/4 (1 addressed, 0 open; commits e4f5a6b..9c8d7e6)`
- `Task 3: minor (deferred): <one-liner>`
- `Task 3: Decision: <decision> | <why> | <cost if wrong>`
- `Task 3: complete (a1b2c3d..9c8d7e6, review clean)`
- `final: whole-change review, 2 findings, fix wave dispatched`

Also tick the task's checkboxes in the plan file as tasks complete.

**Resuming:** if the run log exists and its first line names this plan, tasks with a `complete` line are DONE. Do not re-dispatch them. Resume at the first task without one. A task whose last line is a fix round is mid-loop: continue at the next round. A task with `started` and nothing after it: check `git log` for its commits, verify them, then continue from the matching state. Trust the log and `git log` over your own recollection. A run log whose first line names a different plan belongs to another run, leave it alone.
