---
name: infodump
description: Use when the user runs `/infodump`, or sends a long multi-topic message (several topics, ideas, preferences, tasks and questions mixed together). Splits it into items, classifies and files each, answers questions, and asks approval for the rest. Never drops an item.
---

# Infodump

Sometimes one long message mixes ideas, tasks, preferences and questions. Claude holds the structure so nothing is lost. Single ideas go through the `future` skill.

## Setup

Set `NOTES_DIR` to your notes folder (default `./notes`), for example in your `CLAUDE.md`. Ideas are filed as in the `future` skill. Standing preferences and rules go in `$NOTES_DIR/preferences.md` (one dated bullet each), or wherever you prefer. If `$NOTES_DIR` is a git repo, the skill commits.

## Central string

The user can dump a wall of thoughts in any session and every item is filed, answered or queued for approval, with nothing lost and no derailing.

## Procedure

1. **Split** the message into items. One concept each. If the user says "ignore this part", mark it noise and skip it.
2. **Classify** each item:

| Type | Action |
|---|---|
| Idea | File with the `future` procedure (note, index). |
| Task for now | Do it, or queue it as the next step if it needs approval. |
| Preference or standing rule | Add a dated bullet to `$NOTES_DIR/preferences.md` with the reason and how to apply it. |
| Question | Answer it, short, answer first. |
| Noise | Ignore, but list it so the user sees it was heard. |

3. **Never drop an item.** Unsure of the type: pick the best guess and flag it for approval.
4. **Reply in this order:**
   1. A short synthesis table: item, type, where it went or what happens next.
   2. Answers to the questions, numbered.
   3. Items needing approval, numbered, each with a recommendation, so the user can reply "1 yes 2 no".
5. **Commit** changes to `$NOTES_DIR` if it is a git repo: add the exact paths, commit. Do not push unless asked.

## Rules

- Outward actions (messages, posts, anything sent under the user's name) are never done from an infodump. Draft and ask.
- Typos and run-ons are normal in dictated text. Read for intent.
- No secrets in the notes.
