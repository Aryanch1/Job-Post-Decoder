---
name: Job Post Decoder
description: "Translates a job posting into plain words: the real requirements, the nice to haves, the day to day work hidden in the text, and red flags worth checking. Use before deciding whether to apply."
author: Aryanmouli Cherupalli
---

# Job Post Decoder

Author: Aryanmouli Cherupalli

Job postings are written to sound bigger than the job. This skill separates what the employer will actually test for from wish list language, translates jargon into plain duties, and flags wording that deserves a question, without deciding for the user whether to apply.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/job-post-decoder`
- `/job-post-decoder` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Decode this job post"
- "What does this job really want"
- "Is this posting a fit"
- "Explain this JD in plain words"
- "Red flags in this job ad"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /job-post-decoder"
- "What does /job-post-decoder do?"
- "Explain the Job Post Decoder skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. The full job posting (required): pasted text or the posting's own details.
2. The user's background summary (optional): enables an honest fit note against real experience only.

## How to read a posting

- **Required vs wish list:** language like 'must', 'required', and a short core stack usually marks the real bar. Long tool lists under 'plus' or 'nice to have' are wishes.

- **Experience years:** treat the stated years as the employer's stated bar and report it as stated, never softened or inflated.

- **Hidden duties:** phrases like 'fast paced', 'wear many hats', and 'on call' translate to plain duties and are listed as such.

- **Red flags:** unpaid trial work, salary ranges far below the stated level, a posting open for many months, or responsibilities from three different jobs. Flag the wording, quote it, and let the user judge.

- Fit notes use only the user's supplied background. No skill is assumed.

## Workflow

Follow these steps in order.

1. Split the posting into required, preferred, and duties sections as written.
2. Translate jargon and hidden duties into plain words.
3. Quote and flag any red flag wording exactly as written.
4. If a background was supplied, map it honestly and list gaps.
5. Close with questions to ask the recruiter.

## Output format

Produce the output in exactly this structure:

```
JOB POST DECODED — [role] at [company]
The job in one line: [plain words]

REALLY REQUIRED (as written)
- [requirement]
NICE TO HAVE (as written)
- [item]
THE DAY TO DAY, TRANSLATED
- [duty in plain words]

RED FLAGS TO CHECK
- "[quoted wording]" — [why it deserves a question, or 'None found']

FIT NOTE (only if background supplied)
- Matches: [from supplied background only]
- Gaps: [requirements with no evidence]
QUESTIONS TO ASK: [short list]
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
