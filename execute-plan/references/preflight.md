# Pre-flight scan

Run once before dispatching Task 1. Part of the `execute-plan` skill.

Scan the plan for conflicts, writing down what you check:

- tasks that contradict each other or the plan's Global constraints
- anything the plan mandates that the review rubric treats as a defect (a test that asserts nothing, verbatim duplicated logic)
- Task 0 present, and the upstream contract it names actually exists on disk
- the plan's tooling facts (test runner, commands) against the repo's config and CLAUDE.md
- the project rules (`CLAUDE.md` or README) against the plan's final task

The output is a table, not a verdict. One row per pair of tasks that share a file or interface: the two tasks, what one produces against what the other consumes, what you found. One row per task: whether its own text agrees with itself (tests against code, files created against files later touched). "The scan is clean" without those rows is not a scan you ran.

Write the table to the run log. Decide on each conflict now, against the plan text that mandates it, spec as the binding authority, and write each decision beside its row. If clean, proceed without comment. The review loop remains the net for conflicts that only appear during implementation.
