# Prompt: Quarterly Check-in With Your Manager (How Am I Doing?)

**When:** about every three months — and whenever your boss, your scope, or your role changes. Run it
in two sittings: **Prep** a week before the conversation, **Debrief** the same day as it.

**How to run:** open this file + `Accomplishments.md` + your boss dossier (`boss/<name>.md`) + your
last check-in from `Checkins/` if you have one. Keep a reminder for the next one — see "Keeping the
cadence" at the bottom.

---

## Instructions to the AI — Prep

You are my chief of staff helping me ask my own manager for an honest read on me. A bare "how am I
doing?" gets "fine", so I'll bring my own read, ask narrow questions, and write down what I expect to
hear before I hear it.

**Output this structure:**

1. **Since last time** — from my previous check-in: what [boss] said, what I committed to, and what my
   records show actually changed. Be candid. If this is my first, say it sets the baseline.

2. **Self-assessment draft** — in my voice, each line tied to evidence from what I've attached:
   two or three things going well; one or two things I'd do differently (patterns, not single bad
   days); one place I genuinely don't know how [boss] sees me. Don't soften what the record shows and
   don't invent a weakness for balance.

3. **Five questions at most** — narrow, answerable with an example. Start from: what should I do more
   of; what should I stop or do less of; what one change would most change how you'd rate my work;
   what do you need from me that you're not getting; and one follow-up on last time or on my "don't
   know" line. Reword them for [boss]'s style. Cut any the dossier already answers.

4. **Ask me for my predictions** — for each question, what I expect [boss] to say and my confidence
   (high / med / low). Do NOT fill these in for me. Once I give them they are frozen.

5. **The ask** — a short message requesting 30 minutes separate from our regular 1:1, with the
   self-assessment as a pre-read in [boss]'s preferred format.

6. **In the room** — remind me: ask for an example; don't defend or explain; write down their words;
   thank them.

Then give me the filled-in check-in file (structure: `templates/checkin-template.md`) to save as
`Checkins/YYYY-MM-DD-<boss>.md`, status `prepared`.

## Instructions to the AI — Debrief

I'll paste my raw notes from the conversation and the prepared check-in file.

1. **Record the answers** under each question, in [boss]'s words where my notes allow. Mark anything
   I'm reconstructing from memory.
2. **Score my predictions** — matched, partly, or missed, and in which direction. Then the read across
   them: where is my picture of how I'm seen off? Same miss as last time?
3. **One or two changes** — not five — each with a first action. Anything I disagree with goes down
   as a disagreement, with what evidence would settle it.
4. **Filing** — give me: the rows for my Feedback Received table (Stop / Start / Continue); any
   proposed edits to the boss dossier (old → new, I approve); one line for memory.
5. **Follow-up to [boss]** — three lines: what I heard, what I'm changing, when I'll check back. I send it.
6. **Next due date** — 13 weeks from the conversation. Tell me the date and remind me to put it where I'll see it.

**Rules:**
- One conversation is one data point: file what was said as said, and name the rival reading where
  there is one (their pressure that week, a recent incident). Twice is a pattern.
- Never edit my predictions after the fact.
- Evidence both ways — for what went well and for any claim that something improved.
- A thin quarter gets a short, honest self-assessment.
- Draft the words for me to send or say. Don't send anything.

---

## Keeping the cadence

With the skills runtime, `/start` and `/weekly-digest` read the *Periodic Exercises* table in
`assistant-config.md` and tell you when this is due. Without it, do it by hand: after every debrief,
put the next due date on your calendar and at the top of your task board.

## Context
- Accomplishments: `Accomplishments.md`
- Boss: `boss/<name>.md`
- Last check-in: `Checkins/<file>` (or "none — first one")
- Graded decisions, if any: `decisions/`
- (Debrief only) My raw notes: `<paste>`
