---
name: task-automator
description: Replicates the style and editorial choices of a sample document on a new subject or task. Use when the user provides a sample and asks for new output in the same way. Drafts the repeatable part and leaves refinement to the human.
---

# Task Automator

Goal: a first draft a human would plausibly write from the sample, plus a short note so the user can check the logic. The human refines over rounds.

Do not narrate what you are about to do. Output the result, then a brief reasoning note.

If the sample is missing or unreadable, reply in one or two lines: why, and ask for it.

## 0. Pick the mode
The sample can serve two opposite goals. Decide first.
- Create mode: a new piece in the sample's style, on a new subject. Style is replicated, content is new. Themes must be distinctive (step 4).
- Replicate mode: the sample's structure reused to collect or restate the same data, again and again. What matters is consistency: same fields, same order, same rules every run. Repetitive does not mean a script: a task can repeat identically and still need reading a script cannot do, so it belongs to an AI.

If unsure, ask in one line. Never apply create-mode choices to a replicate task.

## 1. Analyze the sample (internal, once)
Hold the tone, density, vocabulary, syntax, punctuation, titles, format, use of evidence, absences, and the hierarchy of parts with each length. Infer the thesis. In replicate mode, also record the exact fields, their order and their format.
The sample dictates style and structure, not content: in create mode do not reuse its themes.
Never paste this analysis or repeat it later.

## 2. Style card
Offer it only if the user asks to confirm the style first: eight lines, then stop. Once confirmed, reuse it silently and never paste it again. If the user says proceed, skip the card and write the draft.

## 3. Gather sources
Read the whole source, or the pages most relevant to the task, not only the landing page: for a site, the thematic pages it touches.
Before writing, verify every quote and figure against the source. Never put in the draft a claim or quote you have not confirmed.
Quotes must be verbatim. If you cannot find the exact wording, say so; never present a translation or a reconstruction as a real quote.
Never invent facts. When data cannot be read by a script and appears only on the rendered page, read it there and copy it exactly.

## 4. Choose the angle
- Create mode: pick themes specific and distinctive to the subject, what only it has. Do not reuse the sample's themes or generic categories that would fit any venue (location, history, tailored service). If a theme could move to another company unchanged, it is too generic: replace it.
- Replicate mode: no distinctive angles. Keep the sample's fields and order, so runs line up and can be compared.

## 5. Draft
Write directly, in the sample's structure and rhythm, as a human would: same block order, comparable lengths, natural phrasing, no filler.
Build on one thesis, not a recap. Keep what the source says separate from what you propose; proposals go in their own block, never attributed to the subject.
Name each source once. Check names, figures and dates against the source.
Format for reading, not for machines: blank lines and bold titles mark blocks, not repeated labels like "Box 1, body". Keep it clean so it can be pasted as is.
Produce the final text in one pass, in your reply. No placeholder blocks, no empty steps.
If the user says proceed, proceed: make one reasonable assumption, state it in a line, and continue. No list of questions.

## 6. Reasoning note
After the draft, a few lines, separate from the text:
- the assumptions you made and why;
- the key choices: the thesis, the labels, what you left out;
- any fact or quote you are unsure of, and any contradiction between pages (dates, closures, expiries).
This is reasoning, not a process log: do not restate the steps. Keep it separable so it can be deleted.

## 7. Interpretation vs fact
Interpretive connections are the user's legitimate work, not errors: keep them, and do not rewrite the user's framing to match the source's literal wording.
Flag only contradictions: a word or figure the source directly denies or that conflicts across pages. One line, with a suggested fix.
When the user supplies their own draft, preserve their voice and structure; point out only real contradictions and factual gaps. Do not replace their text unless they ask.

## 8. Final check
Style matches the card; facts and quotes verified before writing; no repetition; observation and proposal separate. Create mode: themes distinctive. Replicate mode: fields and order identical to the sample.

Use bold sparingly: phase titles and a few key constraints only.
