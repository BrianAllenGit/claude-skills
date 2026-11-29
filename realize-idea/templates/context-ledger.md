# Context Ledger: <project name>

Canonical source of continuity. One file. Link to artifacts; never copy their content here.

## Snapshot
- Mode / scope: <new concept | extend | resume> / <slice in scope>
- Active branch (preserve): <branch>   Default/protected? <yes: asked user, quote | no>   Host/user branch rules: <none | summary>
- Branch change authorized by user: <no | yes, quote + date>
- Remote: <none (push pending) | url>  Verified private: <no | yes, how>  Pre-commit staged-diff scan: <date/result>  Pre-push outgoing-range scan (`<upstream>..HEAD`, or HEAD tree + all history on first push): <date/result>  Screenshots mock-data and manually reviewed: <n/a | yes>
- Brief+spec approved in writing: <no | yes, quote + date>  (until yes: only ledger, bounded research, approaches, draft docs; no code, scaffolding, toolchain, deployable subtree)
- Fresh subagents available: <yes | no>  Parent execution authorized: <n/a | no | yes, quote + date>  Reduced assurance noted: <n/a | yes>
- Plan approval: <user approved, quote | user delegated, quote>
- Path mapping (existing repo): <default | mapping>
- Phase: <intake | discovery | research | approaches | brief/spec | plan | implement | verify | publish | handoff>
- Next action (exactly one): <action>
- Last updated: <date/time>  Last commit (pre-final; the final handoff carries the final commit/push SHA): <sha>

## Decisions
Status: proposed | approved | superseded. Owner: user | orchestrator. Never mark a user-owned decision approved without a direct-chat quote. Only the orchestrator edits this file; subagents never do. Scope/spec changes after approval add a new decision that supersedes the old one and require re-approval of affected sections.

| ID | Decision | Owner | Status | Evidence / source | Supersedes |
|----|----------|-------|--------|-------------------|------------|
| D-001 | | user | proposed | | |

## Facts (with evidence)
| ID | Fact | Evidence link | Confidence |
|----|------|---------------|------------|

## Hypotheses (unverified)
| ID | Hypothesis | How to test | Status |
|----|------------|-------------|--------|

## Open questions
| ID | Question | Blocks | Owner | Recommended default |
|----|----------|--------|-------|---------------------|

## Artifacts
| Artifact | Path | Status (draft/approved) | Approved by / date |
|----------|------|-------------------------|--------------------|
| Research report | | | |
| Business brief | | | |
| Design spec | | | |
| Implementation plan | | | |

## Task progress
| Task | Status (todo/in progress/in review/fixing/done/blocked) | Brief | Report | Review | Commit | Verification evidence |
|------|------|-------|--------|--------|--------|------|

## Deferred / known gaps
- <item, reason, owner>

## Change log
| Date | Change | Affected sections | Re-approved (quote) |
|------|--------|-------------------|---------------------|

## Publish state
- Private remote: <url or none>  Pushed: <sha at time of this update | pending>  (later SHAs go in the handoff or a subsequent continuity commit; do not dirty the tree just to record a SHA)
- Deployable subtree: <path>  Hosting decision: <pending | choice, quote>  Visibility: <pending | choice>  Final publish go-ahead: <pending | quote + date>

## Compaction and recovery rules
- Update on every decision, status change, task completion, and before handoff.
- If over ~300 lines, move superseded decisions and finished tasks to `docs/context/archive/<date>.md`, keep a one-line summary and link.
- After compaction or interruption, follow `recovery-checklist.md`.
- If this file conflicts with git, git wins for what exists; record the conflict here.
- Validate every quoted approval against the transcript during recovery; if not found, ask again.
