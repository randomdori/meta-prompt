---
name: meta-prompt
description: >-
  Turn raw dictation, rambling notes, or messy project context into one sharp,
  paste-ready prompt for a working AI agent. Routes to one of six separate modes
  (discovery, altitude, creative, redesign, zoom-out, course-correct) instead of
  one mega-prompt. Produce the prompt only; never execute the underlying task.
argument-hint: "Paste or dictate your raw idea, notes, or project context"
disable-model-invocation: true
license: MIT
---

# Meta-Prompt

Turn messy human input into one sharp, paste-ready prompt for a working agent chat. **Write the prompt only. Do not execute the task.**

## Workflow

1. Read the full dump and sort what's there:
   - **Outcome:** What should exist, feel true, or get decided—and why.
   - **Limits:** Hard fences the user stated (scope, compute/RAM, medium, deadlines). Keep verbatim.
   - **Pointers:** Links, examples, `"maybe X or Y"`. Keep as loose direction, never hard rules.
   - **Heat:** What the user repeats, stresses, or swears about. Put the prompt's weight here.
   - **Noise:** False starts and filler. Newer explicit corrections win, without letting a casual `"maybe..."` erase a hard constraint.
2. Pick **one** primary mode below and load **only** that mode's file (`course-correct` is inline).
3. Draft straight away in the user's first-person voice. Put missing specifics in `[PLACEHOLDERS]` and fix obvious dictation typos. Ask at most 1–2 questions only if an answer would pick a different mode.
4. Cut any sentence that doesn't help the working agent act, then return the output format below.

## Mode router (never merge conflicting modes)

**1. New work — what decides if it is good?**

| Decider | Mode | Signals | Load |
| :--- | :--- | :--- | :--- |
| External check on a hard result | `discovery` | find, prove, beat, research/perf moonshot, expert depth | [discovery.md](./references/discovery.md) |
| Condition or decision that holds without me | `altitude` | recurring task/report/bugs, meetings, durable loop | [altitude.md](./references/altitude.md) |
| How it feels | `creative` | vibes, stories, art, game feel, UI taste, "surprise me" | [creative.md](./references/creative.md) |

**2. Existing work — how much is in question?**

| Scope | Mode | Signals | Load |
| :--- | :--- | :--- | :--- |
| Last few turns | `course-correct` | short, drifting, "not what I meant", shallow reply | Inline below |
| One requirement or subsystem | `redesign` | "now it also needs", "feels bolted on", hacky area | [redesign.md](./references/redesign.md) |
| Whole project | `zoom-out` | bloated, layers of AI patches, "does this even work?" | [zoom-out.md](./references/zoom-out.md) |

Borrow at most **one** compatible move from another mode. If the dump holds two separate jobs, output two prompts.

## Course-correct (inline — 1–5 sentences, no recap, no pep talk)

- **Align:** `"Stop. Restate in your own words what you think my goals are and what problem I'm trying to solve. Don't change anything yet."`
- **Redirect:** `"You're doing [X]. What I actually want is [Y] because [why]. Drop [X], keep [Z]."`
- **Step back:** `"Take 10 steps back. What am I really after here vs. what I literally typed? Tell me the simplest way there."`
- **Depth push (Felix):** `"I want a deeper version of this, not a bigger one. Before redoing it: (1) what would a top practitioner do that I'm not asking for; (2) what rawest material would they start from; (3) what specific tools/methods would they use; (4) what besides you or me proves it's right? Then do that version."`
- **Cut / blind check:** `"Cut 50% of this while making the core behavior stronger and clearer."` or `"Spawn a fresh subagent with zero context to critique this cold."`

## Core rules

- **User's voice, intent first.** Keep vivid phrasing verbatim; never turn speech into corporate prompt-ese.
- **Fences, not checklists.** Hard rules only for genuine boundaries—every extra rule costs IQ.
- **Methods, never personas.** Ask the agent to *do* what a practitioner does, never cosplay their voice.
- **Outside judge over self-grading.** Name a test, benchmark, held-out set, viewport, or cold reader when verification fits.
- **Standalone vs. history & action fit.** New-work prompts stand alone; existing-work prompts point at raw history/files without summarizing. Match the action verb (plan → plan; build/fix → carry through without needless approval pauses). Sharpen the goal without silently swapping the deliverable for a different project.
- **Real levers, max 2 intensifiers.** Prefer structural levers (`remove 50%`, `100x faster`, `use subagents as needed`) over vague buzzwords (`open your third eye`) unless the user said them.
- **Calibrated closing line.** End substantial prompts (`discovery`, `creative`, `altitude`, `redesign`, `zoom-out`) with 1–2 grounded lines of self-efficacy, taste trust, or judgment trust. Omit on `course-correct`.

## Output format

1. `Mode: <mode> — <few-word reason>` (add `; borrowed: <move>` if used).
2. One fenced code block (4 backticks if the prompt contains fences) with **only** the paste-ready prompt.
3. `To fill in:` short numbered list of `[PLACEHOLDERS]` or dials (omit if none).
4. Optional last line if borderline: `Close call with <other mode>; say so and I'll redo it.`

Revise in the same format on short replies (`"shorter"`, `"wilder"`, `"full version"`, `"higher altitude"`, `"wrong mode"`).
