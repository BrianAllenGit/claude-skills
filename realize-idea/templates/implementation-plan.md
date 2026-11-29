# Implementation Plan: <name>

Spec: <link> (approved <date>, ledger D-xxx)   Branch (preserved): <branch>
Plan approval: <user quote + date | user delegation quote + date>

## Conventions
- Test/build/lint commands:
- Commit style: small, one logical change, message states why
- Deployable subtree: `<path>`

## Dependency order
T1 -> T2 -> T3 -> T4 -> T5 (strictly one task at a time; order by dependency)

## Tasks

### T1: <title>
- Depends on: none
- Files: create/modify (exact paths)
- Model tier: cheap | standard | strong, with reason
- Steps:
- Acceptance: observable criteria, mapped to spec criterion numbers
- Verification: exact command or manual/browser check, with expected result
- Out of scope for this task:

### T2: ...

## Final verification
- Full test/build/lint (test or mock environments only)
- UI deliverables only: browser QA matrix (desktop, mobile, keyboard, reduced motion, error states); redacted screenshots to the evidence directory. Non-UI: tests or output inspection.
- Publish-boundary check

## Change control
A change to approved scope or spec pauses affected tasks, supersedes the ledger decision, and needs re-approval of affected sections before resuming.

## Plan self-review
- [ ] Every spec criterion covered by a task
- [ ] Order respects dependencies
- [ ] No placeholder steps
