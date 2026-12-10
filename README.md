# Meta Prompt

Prompting well is difficult. This skill helps you turn your thoughts into a structured prompt that works better with models.

Inspired by:

- Felix Rieseberg (Member of Technical Staff at Anthropic): [How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)
- Gabriel Petersson (former Sora researcher at OpenAI): [the master prompt (fix any vibecoded project)](https://x.com/gabriel1/status/2130749150522114306)
- Anthropic: [A new dwarf planet, hidden in public data](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data)

## Install

```sh
npx skills add randomdori/meta-prompt --skill meta-prompt
```

Use `/meta-prompt` in Claude Code or `$meta-prompt` in Codex. Paste or dictate your notes, then copy the prompt into the chat where you want the work done.

## Modes

| Mode | Use it for |
| --- | --- |
| [Discovery](references/discovery.md) | Research or work you can test |
| [Altitude](references/altitude.md) | Getting at the goal behind a recurring task |
| [Creative](references/creative.md) | Art, design, writing, and other work where taste matters |
| [Course-correct](SKILL.md#course-correct) | Redirecting an agent mid-task |
| [Redesign](references/redesign.md) | Fitting a new requirement into existing work |
| [Zoom-out](references/zoom-out.md) | Rethinking a project from scratch |

## Example

**Input:** “The import takes five seconds. I want it way faster. Don't change the export format. Maybe try streaming? I don't want some fake benchmark.”

**Output (`discovery`):**

> Make the import substantially faster without changing the export format. Start by timing the current implementation on two representative files and checking that it produces the expected output. Profile the slow path before choosing a fix; streaming is one idea, not a requirement. Re-run the same inputs after the change and report wall time and peak memory before and after. If the apparent win disappears on the larger file, show that rather than claiming a speedup.

[More examples](examples/same-input-two-briefs.md)

[MIT License](LICENSE)
