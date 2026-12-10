# Task Automator

A Claude Agent Skill that replicates the style and editorial choices of a sample document on a new subject or task.

Give it an example of the output you want, tell it what to produce next, and it writes a solid first draft in the same voice, structure and rhythm, then leaves the refinement to you.

## Why

Most "write like this" prompts collapse after one round: the model copies the example's content instead of its style, invents quotes, or drifts in format. Task Automator separates the repeatable part from the human part, so the first draft is already close and you spend your time on judgement, not on fixing basics.

## Two modes

The same sample can serve two opposite goals, and the skill decides which one applies before writing:

- **Create mode**: a new piece in the sample's style, on a new subject. The style is replicated, the content is new, and the themes must be distinctive to the subject, never copied from the example or reduced to generic categories.
- **Replicate mode**: the sample's structure reused to collect or restate the same data, again and again. Here consistency wins: same fields, same order, same rules every run. Repetitive does not mean a script. A task can repeat identically and still need reading a script cannot do, so it belongs to an AI.

## What it does

- Analyzes the sample once, silently, and holds its tone, density, format and structure in context.
- Verifies every quote and figure against the source before writing, so nothing is drafted and retracted later.
- Keeps quotes verbatim, and refuses to pass a translation off as a literal quote.
- Keeps interpretation separate from fact: your editorial reading stays, only real contradictions get flagged.
- Builds on one thesis instead of a recap, and keeps observation apart from proposal.
- Produces the final text in one pass, in a clean format you can paste as is.
- Closes with a short reasoning note you can delete: assumptions, key choices, and any contradiction between pages.

## When to use it

- Turning a sample deck, article or report into new output in the same style.
- Repeating a structured extraction or restatement across many sources.
- Any task where you want a strong first draft to refine, not a blank page.

## Install

Copy the `SKILL.md` file into your skills folder:

```
.claude/skills/task-automator/SKILL.md
```

Or upload it as a custom skill in Claude. The file uses the standard Agent Skills format with YAML frontmatter.

## Usage

Attach the skill and a sample of what you want replicated, then describe the new task:

> Follow the attached skill. Here are two examples of the output I want. Now produce the same kind of output for [new subject].

If the sample is missing or unreadable, the skill says so in one line and asks for it, instead of guessing.

## Design principles

- The sample dictates style and structure, not content.
- Verify before writing, never after.
- Distinctive themes in create mode, identical fields in replicate mode.
- Reasoning stays separate from the draft, so it can be removed.
- The human refines; the skill gets the draft close.

## License

MIT. Use it, fork it, adapt it.
