# claude-skills

Five small skills for Claude Code that turn loose ideas into filed notes, and approved plans into reviewed code.

| Skill | What it does |
|---|---|
| `future` | Files a one-line idea into a backlog folder without derailing what you are doing. |
| `infodump` | Takes one long multi-topic message, splits it, files each item, answers questions and asks approval for the rest. Nothing dropped. |
| `spec-then-plan` | Runs one flow: investigate, ask numbered questions, write a spec, then a plan. No code until the spec is approved. |
| `realize-idea` | Takes a vague or ambitious idea end to end through one orchestrator: research, brief and spec (approved by you), plan, reviewed implementation, verification, and an optional publish you approve. Also works in Cursor. |
| `execute-plan` | Runs an approved plan with one fresh subagent per task, sealed reviewers, a bounded fix loop and a run log you can resume from. |

## Install (Claude Code)

Each skill is a folder with a `SKILL.md`. Copy the folders you want into `~/.claude/skills/`:

```bash
git clone https://github.com/BrianAllenGit/claude-skills.git
mkdir -p ~/.claude/skills
cp -r claude-skills/future claude-skills/infodump ~/.claude/skills/
# the pair below also needs LICENSE-superpowers kept alongside for attribution
cp -r claude-skills/spec-then-plan claude-skills/execute-plan ~/.claude/skills/
# realize-idea is self-contained (credit in Credits below); copy the whole folder, it uses templates/
cp -r claude-skills/realize-idea ~/.claude/skills/
# Cursor: copy the same folder to .cursor/skills/ (project) or ~/.cursor/skills/ (personal)
```

Restart Claude Code, then trigger them by talking ("let's plan X", "execute the plan", "/future <idea>", "/infodump"). `realize-idea` loads when you bring a big idea and want it taken end to end.

## Setup

Each skill has a short Setup section. Two folders are configurable, set them once in your `CLAUDE.md`:

- `NOTES_DIR` (default `./notes`): where `future` and `infodump` file notes.
- `DOCS_DIR` (default `./docs`): where `spec-then-plan` writes specs and plans and `execute-plan` keeps run logs.

`execute-plan` talks about `fast`, `standard` and `strongest` model tiers. In Claude Code these map to Haiku, Sonnet and your session model.

## Credits

`spec-then-plan`, `execute-plan` and `realize-idea` are adapted from [obra/superpowers](https://github.com/obra/superpowers) by Jesse Vincent (brainstorming, writing-plans and subagent-driven-development skills, version 7.0.2; `realize-idea` adapts the concepts of design before implementation, written specs and plans, a fresh subagent per task and independent review), used under the MIT license. The upstream license text is in `LICENSE-superpowers`.

## License

MIT for the original work, see `LICENSE`. The adapted skills (`spec-then-plan`, `execute-plan`, `realize-idea`) also carry the upstream license in `LICENSE-superpowers`.
