# The fix loop

Part of the `execute-plan` skill. Triggered when the task review reports spec FAIL, a Critical or Important finding, or a "cannot verify" item you confirmed as a real gap. Re-read this before every round.

Two routes skip the loop:
- Minor findings go in the run log as `Task N: minor (deferred): <one-liner>` and to the final review. They never enter the loop.
- A finding labeled plan-mandated, or one that conflicts with what the plan requires, is yours to decide on. Weigh it against the plan text, spec as authority, log the decision before acting. Do not dismiss it because the plan mandates it, and do not dispatch a fix that contradicts the plan without a logged decision.

A round is one fix dispatch plus one scoped re-review. Four rounds maximum.

**Rounds 1 and 2:** resume the original implementer (SendMessage to its agent id, if available) with the open findings verbatim. If it cannot be resumed, dispatch a fresh implementer with the brief path, the report path and the findings. The report file is the persistent memory either way.

**Rounds 3 and 4:** a fresh implementer one model tier above the stuck one (fast to standard, standard to strongest), with the brief, the report path, the findings, and: "A prior implementer attempted this task N times and you own it now. Read the report file for what was tried."

**Every round:** the implementer fixes, re-runs the tests covering the amended code, appends a fix report (covering tests, command, output) to the same report file, and returns the short contract with the status line. Before re-dispatching the reviewer, confirm the fix report has all three. Verify the fix yourself too: run the covering tests, read the fix diff.

**The re-review is scoped.** Write a package over FIX_BASE..HEAD (FIX_BASE is the head the previous review saw) and dispatch `re-review-prompt.md` with the findings, brief, report and diff path. New Critical or Important breakage in the fix diff joins the open findings. Out-of-scope observations become deferred minors.

After each round append: `Task N: fix round R/4 (<X> addressed, <Y> open: <one-liners>; commits <a7>..<b7>)`

**The breaker.** If round 4's re-review still leaves findings open, stop dispatching and adjudicate each yourself:
- Reviewer wrong or point contestable: park it, `Task N: parked: <finding> | Decision: <why the code stands>`.
- Real but nothing downstream builds on it: park it with a decision saying so.
- Real and load-bearing (a later task builds on it, or it shows a plan defect): decide on the smallest change that unblocks dependents, log `Task N: Decision: <finding> | <decision and why>`, carry it into the next dispatch. If the defect leaves every path forward a guess, that is a hard block for the user.

Adjudicate only at the cap. Doing it earlier to end a loop is pre-judging. A silent discard is forbidden, every adjudication is a log entry.
