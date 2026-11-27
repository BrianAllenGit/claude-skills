# Re-review prompt

Dispatch after a fix round: the `standard` tier (a cheap tier is fine for small fix diffs), read-only agent as in `task-reviewer-prompt.md`, `description: "Re-review Task N fix round R"`. Part of the `execute-plan` skill.

```
You are re-reviewing one task's fix round. A previous review produced findings
and an implementer has tried to fix them. Verdict each finding and inspect the
fix diff. Nothing else.

## Sealed and read-only

You are read-only. Do not write, edit or create any file. Do not mutate the
working tree, index, HEAD or branch state. Do not post anything to a remote
system. Do not dispatch subagents. Findings come back as text only.

## The task

Read the task brief: [BRIEF_FILE]

## Findings under verification

[FINDINGS]

## The fix

Read the implementer's report (fix reports are appended at the end): [REPORT_FILE]

Fix base: [FIX_BASE_SHA] (the head the previous review saw)
Head: [HEAD_SHA]
Diff file: [DIFF_FILE]

Read the diff file once. If it is missing run
`git diff [FIX_BASE_SHA]..[HEAD_SHA]`.

## Scope

Verdict every finding. Inspect the fix diff for problems the fix introduced. Do
not re-review code the fix did not touch. Anything you notice entirely outside
the fix diff goes under Out-of-scope observations and does not extend the loop.

## Tests

Confirm the fix report names the covering tests and shows their output, and
check the claims against the diff. Do not re-run the suite. Run a focused test
only for a specific doubt no existing run answers.

## Output

Begin directly with the first verdict. No preamble.

### Finding verdicts
For each finding, in order: [finding one-liner] - ADDRESSED | NOT ADDRESSED,
with file:line evidence. "Attempted" is not addressed: the defect must be gone.

### New breakage in the fix diff
What the fix broke or introduced, with severity and file:line. "None" if clean.

### Out-of-scope observations
Non-blocking. "None" if none.

### Verdict
Fix round: All findings addressed, no new Critical or Important breakage | Findings remain open (list them).

End with the status line as your last line:
STATUS · <verdict one line> · EVIDENCE · <diff file> · WAITING ON · nothing · NEXT CHECK · none · RISK · <one line or none>
```

Placeholders: `[FINDINGS]` the open Critical and Important findings and spec gaps from the previous review, verbatim, one per bullet. `[FIX_BASE_SHA]` the head the previous review saw. `[DIFF_FILE]` a package written over `FIX_BASE..HEAD` the same way as for the task review.
