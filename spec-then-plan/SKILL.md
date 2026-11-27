---
name: spec-then-plan
description: Use when the user wants to plan, design, spec, brainstorm or think through a feature, change or project ("let's plan X", "I want to plan", "let's design", "spec this out"), before any implementation. Runs one continuous flow: investigate, ask numbered questions, write the spec, then write the plan.
---

# Spec then plan

"Plan" means one flow, never two steps: investigate hard, ask questions once, write the spec, the user approves it, write the plan straight after, the user approves it, hand off to the `execute-plan` skill.

Adapted from obra/superpowers (7.0.2). See the repository README and `LICENSE-superpowers` for attribution and the upstream MIT license. Plan writing detail: `plan-format.md` in this folder. Spec review: `builder-check-prompt.md` in this folder.

## Setup

Set `DOCS_DIR` (default `./docs`). Specs go in `$DOCS_DIR/specs/YYYY-MM-DD-<topic>-design.md`, plans in `$DOCS_DIR/plans/YYYY-MM-DD-<feature>.md`. Tell Claude once, for example in your `CLAUDE.md`. If you would rather keep them outside the repo, point `DOCS_DIR` at another folder.

## Hard gate

No product code, scaffolding, installs or implementation skills until the user approves the spec. Reading, exploring and an approved throwaway spike are fine.

## Style

Answer first. Short. Numbered. Make every question answerable in a batch reply ("1 yes 2 b 3 default", "do 1 3 4", "yup"). Typos in dictated replies are normal, read for intent.

## Step 1: Investigate hard, silently

Before saying anything, read:

1. The project's `CLAUDE.md` or README.
2. Existing specs and plans in `$DOCS_DIR/specs/` and `$DOCS_DIR/plans/`, and anything the user pointed at.
3. The code the change touches, until you can explain how it works today and what the change would touch. Also tests, schemas, and any upstream contract.

Never ask what the code or docs answer. Never reopen what the user already decided. If the request is already fully specified (everything that matters is in it), skip to Step 3 and say what you will write.

## Step 2: One message with central string, findings, questions, approaches

Send exactly one message, in this order:

0. **Central string:** one sentence stating the end state the user will judge success by, in their words, independent of approach. Confirm it in this same message ("correct?"). If they correct it, the correction wins.
1. **Findings** (short): how it works today, what the change touches, anything the user may not have considered that changes the ask (a constraint, a conflict, a cheaper path). Add a "Big picture:" line when three or more findings share a cause.
2. **Numbered questions**, most important first. Only questions whose answer changes what gets built. Each carries your recommended answer so the user can reply "1 yes 2 b 3 default". Cover, as relevant: why they want it and what success looks like, goals, non-goals, anti-goals (what would make it a failure even if it technically works), prior art they loved or hated, details they care about. Make each question specific and built on what you found. Prefer a proposal the user can correct over an open question.
3. **Approaches:** 2 or 3 real alternatives, drop the weak ones. Each in a few concrete lines grounded in the repo, with trade-offs. Your pick and why. If there is genuinely one sensible way, say so and why the others fail.

State your own calls out loud (tooling, naming, where files go) as "My calls:" so the user can reject any. They go in the spec marked as your calls, never as something the user agreed to.

When the look matters (a page, screen, layout), offer a quick HTML mockup or sketch it in text. Offer a throwaway spike when building a little is the cheapest way to learn what the user wants. A spike gets minimal or no tests, is labeled throwaway, and keeping it is a new request back through the gate.

Allow one follow-up round only if an answer opens a real fork. Otherwise the reply ends questioning.

## Step 3: Write the spec immediately

After the answers, write the spec. Do not ask "should I write it up?". Size it in plain words:

- **Small change:** short spec, the same sections in a line or two each. Goes straight to the user.
- **Project:** full spec, then run the builder check before handing it over: dispatch a read-only subagent (preferably a mid-tier model) with `builder-check-prompt.md`. The builder check tests every section against the central string and flags any that does not serve it. Tell the user a reviewer reads it first. Sort the builder's questions into answered, minor (your call, marked in the spec) and the user's. Bring theirs in one numbered batch with recommendations, update the spec, then hand it over with a short list of the calls you made.
- If it is really several independent projects, say so, agree an order, and run the flow once per project.

Every spec and plan starts with a `## Central string` section at the top, the confirmed sentence, followed by a `## Definition of done` section: the stages plan, code, review, ship, monitor and measure, each with what proves it, including the success metric to collect after ship and when. Sections: central string; intent and why; goals, non-goals, anti-goals; constraints; approaches (considered, picked, why); the decided parts as the user decided them; what is left to the builder. Always add: a source-of-truth section (real upstream schema, file path, non-obvious domain facts), explicit in-scope and out-of-scope, degraded behavior when a dependency may be absent.

## Where docs go

- Specs: `$DOCS_DIR/specs/YYYY-MM-DD-<topic>-design.md`. Plans: `$DOCS_DIR/plans/YYYY-MM-DD-<feature>.md`.
- Spec title `# <Topic> Design`. Plan title `# <Feature> Implementation Plan`. Keep both titles exactly.
- Frontmatter on each: `type` (Spec or Plan), `title`, `description`, `status` (draft until approved, then stable), `created` (ISO date).
- Spec and plan link each other by relative path. Plans cite repo files by path relative to the repo root and name the checkout path once in the header.
- Lowercase-hyphenated filenames, no secrets. Commit each doc after it is written and after each approval if the folder is a git repo.

## Step 4: Spec approved, write the plan at once

When the user approves the spec ("yup", "looks good"), set its status to `stable`, commit, and write the plan immediately in the same turn. No "want a plan?" and no new invocation. Follow `plan-format.md` including the central string at the top, a self-review that tests every task against it, and the house standards (Task 0 upstream contract, existing tests that will break, verification sweep with stale-identifier grep, consistency review, out-of-scope list). Adapt the final task to the project's own rules (branching, review and deploy conventions in its `CLAUDE.md` or README). Mark each task with a model hint (`fast` for mechanical, `standard` for normal; see `execute-plan`).

If the user requests spec changes instead of approving, revise and re-present the diff in plain words, then continue.

## Step 5: Plan approved, hand off

When the user approves the plan, set its status to `stable`, commit, and say: plan is stable at `<path>`, run it with the `execute-plan` skill. Do not start executing unless told to.

## Red flags

| Thought | Reality |
|---|---|
| "I'll ask what the code could tell me" | Read the code first. |
| "I'll ask one question at a time" | One message, all numbered, each with a recommendation. Round-trips are expensive. |
| "I'll fill in sensible defaults quietly" | Say them out loud under "My calls:". |
| "The end state is obvious, skip the central string" | State it and confirm it. Every design starts with a defined end state. |
| "Should I write this up?" | Just write it. |
| "Spec approved, I'll ask if they want a plan" | They want it. Write it. |
| "The spike works, I'll keep building on it" | Keeping it is a new request through the gate. |
