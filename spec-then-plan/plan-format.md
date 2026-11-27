# Plan format

How to write the implementation plan. Part of the `spec-then-plan` skill.

Write for an engineer who has not seen this codebase or the spec. They write idiomatic code once they know the exact interface and the exact test. What they cannot know is what you decided: which files, which names and signatures, which values from the spec, which tests prove each task. Document those. Bite-sized tasks. DRY, YAGNI, TDD, frequent commits.

## Scope check

If the spec covers several independent subsystems, split into one plan per subsystem. Each plan produces working, testable software on its own.

## File structure

Before tasks, map which files are created or modified and what each is responsible for.

- One clear responsibility per file, with a well-defined interface.
- Files that change together live together. Split by responsibility, not technical layer.
- In an existing codebase, follow its patterns. Do not restructure unprompted. Splitting a file that has grown unwieldy and that you must modify is reasonable.

## Task right-sizing

A task is the smallest unit that carries its own test cycle and is worth a fresh reviewer's gate. Fold setup, config, scaffolding and docs into the task whose deliverable needs them. Split only where a reviewer could reject one task while approving its neighbor. Each task ends with an independently testable deliverable.

## Step granularity

Each step is one action with a checkable result: write the failing test, run it and see it fail, implement, run and see it pass, commit.

## Plan header

Every plan starts with this. File name `YYYY-MM-DD-<feature>.md`, title `# <Feature> Implementation Plan`.

```markdown
---
type: Plan
title: <Feature> Implementation Plan
description: <one line>
status: draft
created: <ISO date>
---

# <Feature> Implementation Plan

> For the orchestrator: run this with the `execute-plan` skill. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** <one sentence>

**Architecture:** <2 to 3 sentences>

**Tech stack:** <key technologies and libraries>

**Repo:** <checkout path, named once. Every file path below is relative to this root.>

**Spec:** <relative path to the spec file>

## Global constraints

The spec's project-wide requirements (version floors, dependency limits, naming and copy rules, platform requirements), one line each, exact values copied verbatim from the spec. Every task implicitly includes this section.

## Review focus

The five input classes or failure modes the spec implies but no task's tests exercise that are most likely to bite a real user, one line each, naming the input and the behavior a reasonable person expects, most likely first. The spec's silence on an input is not permission for it to break. Write the list once, then add the test that pins each line to the task that owns the code.

## Out of scope

What this plan deliberately does not do, and follow-ups.

---
```

## House standards

Every plan gets these before the user sees it. Do not ask.

- **Task 0: read the upstream contract.** Before any code task, read the schema or type file of any service whose payload this work consumes. Name the file. Copy field names verbatim. At least one test uses names and values copied from the producer.
- **Verified tooling facts:** versions, the real test runner, working commands, checked against config and the project's CLAUDE.md, not assumed.
- **Existing tests that will break** are their own task.
- **Verification sweep (last code task):** build, full test run, lint against baseline, and a grep proving no stale identifiers survive.
- **Consistency review:** compare to 2 or 3 sibling files and match their conventions.
- **Out of scope and follow-ups** written down.
- **Final task follows the project's rules.** Read the project's `CLAUDE.md` or README. Typical rules: work on a feature branch, open a pull request instead of pushing to the main branch, run commands the way the project documents (container, virtualenv), keep databases local or test only, and leave production steps to the user.

## Task structure

````markdown
### Task N: <Component name>

**Files:**
- Create: `exact/path/to/file`
- Modify: `exact/path/to/existing:123-145`
- Test: `exact/path/to/test`

**Interfaces:**
- Consumes: <what this task uses from earlier tasks, exact signatures>
- Produces: <what later tasks rely on, exact names, parameter and return types. An implementer sees only their own task, so this block is how they learn neighbors' names.>

**Model hint:** fast | standard (mechanical or normal, see execute-plan)

- [ ] **Step 1: Write the failing test**

```
test name and assertions, with the spec's exact values
```

- [ ] **Step 2: Run it and see it fail**

Run: `<command>`
Expected: FAIL with "<message>"

- [ ] **Step 3: Implement `name(params) -> Return` in `path`**

One line on approach when the signature and test leave a choice. A code block only for an algorithm they do not determine.

- [ ] **Step 4: Run it and see it pass**

Run: `<command>`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add <paths>
git commit -m "feat: <what>"
```
````

## What a step contains

A step is done when the implementer can write exactly one reasonable thing from it.

- **Test step:** the test name and its assertions as code, with the spec's exact values.
- **Code step:** the exact signature, file, and the values the spec pins. The implementer writes the body. A body appears only for an algorithm the signature and tests do not determine, or exact copy the spec fixes.
- **Verification step:** the command and the output that means it passed.
- **Cross-task reference:** point at the other task's Interfaces block. Do not repeat its code.

A plan longer than the code it describes has written the code instead. Lines that decide nothing ("TBD", "handle edge cases", "add appropriate validation", "write tests for the above", a type or function no task defines) are the opposite failure.

## Self-review

Run this yourself, no subagent, after writing the whole plan.

1. **Spec coverage:** each spec requirement maps to a task. List gaps and add tasks.
2. **Step scan:** every step lets the implementer write exactly one reasonable thing, and carries no more than that.
3. **Type consistency:** names and signatures in later tasks match earlier ones.
4. **Review focus:** each line in the section has a test in the task that owns the code.
5. **Proportion:** a plan several times longer than its spec is a transcript. Replace bodies with signatures, test names and assertions.
6. **House standards:** Task 0, tooling facts, breaking-tests task, verification sweep, consistency review, out-of-scope list, project-rule final task are all present.

Fix issues inline. No re-review.
