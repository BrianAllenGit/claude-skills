# claude-skills

Four small skills for Claude Code that turn loose ideas into filed notes, and approved plans into reviewed code.

| Skill | What it does |
|---|---|
| `future` | Files a one-line idea into a backlog folder without derailing what you are doing. |
| `infodump` | Takes one long multi-topic message, splits it, files each item, answers questions and asks approval for the rest. Nothing dropped. |
| `spec-then-plan` | Runs one flow: investigate, ask numbered questions, write a spec, then a plan. No code until the spec is approved. |
| `execute-plan` | Runs an approved plan with one fresh subagent per task, sealed reviewers, a bounded fix loop and a run log you can resume from. |

## Install (Claude Code)

Each skill is a folder with a `SKILL.md`. Copy the folders you want into `~/.claude/skills/`:

```bash
git clone https://github.com/BrianAllenGit/claude-skills.git
mkdir -p ~/.claude/skills
cp -r claude-skills/future claude-skills/infodump ~/.claude/skills/
# the pair below also needs LICENSE-superpowers kept alongside for attribution
cp -r claude-skills/spec-then-plan claude-skills/execute-plan ~/.claude/skills/
```

Restart Claude Code, then trigger them by talking ("let's plan X", "execute the plan", "/future <idea>", "/infodump").

## Setup

Each skill has a short Setup section. Two folders are configurable, set them once in your `CLAUDE.md`:

- `NOTES_DIR` (default `./notes`): where `future` and `infodump` file notes.
- `DOCS_DIR` (default `./docs`): where `spec-then-plan` writes specs and plans and `execute-plan` keeps run logs.

`execute-plan` talks about `fast`, `standard` and `strongest` model tiers. In Claude Code these map to Haiku, Sonnet and your session model.

## Credits

`spec-then-plan` and `execute-plan` are adapted from [obra/superpowers](https://github.com/obra/superpowers) by Jesse Vincent (brainstorming, writing-plans and subagent-driven-development skills, version 7.0.2), used under the MIT license. The upstream license text is in `LICENSE-superpowers`.

## License

MIT for the original work, see `LICENSE`. The adapted skills also carry the upstream license in `LICENSE-superpowers`.
