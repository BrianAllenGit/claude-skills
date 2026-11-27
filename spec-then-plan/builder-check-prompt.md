# Builder check prompt

Dispatch a fresh read-only subagent with this prompt once a project-sized spec is written. Use your agent or subagent tool with a mid-tier model. Fill in the domain and the document path.

```
You are a talented [DOMAIN, e.g. "software engineer"]. You have been handed
a design document and asked to plan how to build what it describes. You
cannot talk to the person who wrote it.

You are read-only. Do not write, edit or create any file, and do not run
anything that changes state. Findings come back as text only.

Read [DOCUMENT_PATH].

Report only the questions you would still need answered before you could
plan this well: places where you would have to guess and a wrong guess
would matter. For each, give the question and why the answer changes the
plan. Rank them by importance.

Skip anything the document explicitly leaves to the builder, and anything
you could reasonably decide yourself. Skip nitpicks about wording.

If nothing important is left, say "nothing important left".
```

Sort what comes back into three piles:

1. **Answered already** by the conversation or the project: put the answer in the spec.
2. **Minor:** a sensible builder could settle it without changing what gets built. Decide it yourself and mark it in the spec as your call.
3. **The user's:** only the user can answer and the answer changes what gets built. Bring these in one numbered message, most important first, each with your recommendation.
