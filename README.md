# meta-prompt

An invoke-only agent skill (~210 lines across 6 files) that turns raw voice dictation, rambling notes, or messy project context into one sharp, paste-ready prompt for a working AI agent.

## Why six separate modes instead of one mega-prompt

Good prompting modes fight each other. Pushing abstraction higher (`altitude`) ruins creative texture, post-project deletion makes no sense on greenfield work, and stacking checklists lowers frontier-model reasoning quality.

`meta-prompt` uses a short router (`SKILL.md`) plus five isolated per-mode reference files (`references/*.md`). On each invocation, the agent loads **only** the one mode file that fits (or handles `course-correct` inline):

| Stage | Mode | When it fits |
| :--- | :--- | :--- |
| New work | `discovery` | Research, science, or performance moonshots with an external check |
| New work | `altitude` | Recurring tasks or artifacts that should become a durable outcome/loop |
| New work | `creative` | Vibe-, taste-, or feel-driven work (games, visuals, UI, creative coding) |
| Existing work | `course-correct` | 1–5 sentence mid-session redirect, goal restatement, or depth push |
| Existing work | `redesign` | Integrating a new requirement from first principles instead of bolting it on |
| Existing work | `zoom-out` | Post-project reset: raw history, 10% real intent, ruthless simplification, external proof |

## Install

Clone into your shared skills directory and symlink into whichever agent CLIs you use:

```bash
git clone https://github.com/randomdori/meta-prompt.git ~/.agents/skills/meta-prompt

# Symlink to the agents you use
ln -sfn ~/.agents/skills/meta-prompt ~/.claude/skills/meta-prompt
ln -sfn ~/.agents/skills/meta-prompt ~/.codex/skills/meta-prompt
ln -sfn ~/.agents/skills/meta-prompt ~/.gemini/config/skills/meta-prompt
```

`SKILL.md` sets `disable-model-invocation: true`, so it runs only when you invoke `/meta-prompt` explicitly.

## Usage

Dictate or type your messy brain dump and invoke `/meta-prompt`:

1. The skill sorts your dump into outcome, hard limits, loose pointers (`"maybe X or Y"` stays optional), heat, and noise (newer explicit corrections win).
2. It returns one clean fenced prompt block ready to paste into your working agent chat.
3. Reply with short steers—`"shorter"`, `"wilder"`, `"full version"`, `"higher altitude"`, or `"wrong mode"`—to adjust in one turn.

## Sources & Inspiration

- Felix Rieseberg, [*How to be more ambitious: A tutorial for humans with models*](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) (Altitude, Depth, Range, and self-efficacy)
- Anthropic, [*New dwarf planet hidden in public data*](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data) (Planet 9 discovery prompt structure)
- Gabriel's post-project zoom-out, ruthless simplification, and proof-first reset pattern
- First-principles goal-restatement and anti-bolt-on redesign prompts

## License

MIT
