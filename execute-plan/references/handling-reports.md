# Handling a report

Part of the `execute-plan` skill. Every worker report ends with the status line. Read both the status word and the block.

**DONE:** verify it yourself (focused tests, read the diff), then write the review package and dispatch the reviewer.

**DONE_WITH_CONCERNS:** read the concerns. If they are about correctness or scope, resolve them before review. If they are observations ("this file is getting large"), note them in the run log and proceed.

**NEEDS_CONTEXT:** supply the missing context and re-dispatch.

**BLOCKED:** assess the blocker.
1. Context problem: add context, re-dispatch on the same model.
2. Needs more reasoning: re-dispatch one tier up.
3. Task too large: split it.
4. Plan is wrong: decide on the correction, log it, re-dispatch with the decision in the brief. If every path forward is a guess, it is a hard block and goes to the user.

Never ignore an escalation and never make the same model retry unchanged.

**Disagreement:** if the report states a position against the plan, brief or a reviewer, read both sides with their evidence and rule. Log the decision.

**Cannot verify from diff:** the reviewer may list requirements that live in unchanged code or span tasks. Resolve each yourself before marking the task done, since you hold the cross-task context. A confirmed gap counts as a failed spec review and enters the fix loop.

**Batching:** several small same-shape edits (the same one-line fix or field addition across files) go in one brief listing every file and its change, one subagent, one reviewed diff.
