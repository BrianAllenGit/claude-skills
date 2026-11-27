---
name: future
description: Use when the user runs `/future <text>` or says things like "add this idea", "throw this in the backlog", "idea:", "remind me later to", "for the future", "park this". Files the idea as one note in a backlog folder without derailing the current conversation.
---

# Future

Capture an idea into a backlog folder in one quiet step, then carry on with whatever was in progress. Works well with the `infodump` skill for long multi-topic messages.

## Setup

Set `NOTES_DIR` to the folder where notes live (default `./notes`). Ideas go in `$NOTES_DIR/ideas/`. Tell Claude once, for example in your `CLAUDE.md`: "NOTES_DIR is ~/notes". The folder can be a git repo; if it is, the skill commits.

## Central string

The user drops an idea in any session, by command or by talking, and it lands organized in the backlog without derailing the conversation.

## Procedure

1. **Do not derail.** No questions, no discussion of the idea, no starting work on it. Keep doing the current task.
2. **Triage in one line:** what it is, rough size (S, M or L), project or "general", priority if given (else `normal`). Priorities: very-high, high, normal, low.
3. **Check for a duplicate:** `grep -ril "<2 or 3 key words>" "$NOTES_DIR/ideas"`. If an existing note covers it, append the user's words under a dated `## Added YYYY-MM-DD` heading, bump priority if they raised it, update the index, and stop there.
4. **Create one note** `$NOTES_DIR/ideas/<lowercase-hyphenated-name>.md` (unique filename):

```
---
title: "<short title>"
description: "<one line>"
tags: [idea, <project-or-general>, <topic>]
status: draft
priority: <very-high|high|normal|low>
created: <ISO date>
---

# <title>

## Raw
<the user's words, verbatim>

## Triage
- What: ...
- Size: S|M|L. Project: ...
- Why it might matter / first step (2 to 4 lines total, no design work)

## Related
- links to existing notes that share key words
```

   Link only notes that exist.
5. **Index:** add `- <name> (priority): one line.` to the Backlog list in `$NOTES_DIR/ideas/index.md` (create it if missing), sorted very-high, high, normal, low.
6. **Commit (only if `$NOTES_DIR` is a git repo):** `git -C "$NOTES_DIR" add <the exact paths touched>`, then commit. Never `git add -A`. Do not push unless asked.
7. **Reply with one line:** `Filed: <name> (priority)`. Then continue the work that was in progress.

## Rules

- Never start work on the idea. Capture only.
- Keep the user's words in Raw. Triage is light.
- No secrets in the note.
- Several ideas in one message, or a long mixed message: use the `infodump` skill instead.
