---
name: boss-checkin
description: Quarterly check-in with your own manager on how YOU are doing. Before the meeting it drafts your self-assessment from evidence, freezes your predictions of what they'll say, and gives you a short set of narrow questions in your boss's format. After it, it records what they said, scores the gap against your predictions, files the feedback, and sets the next due date. Run when /start or /weekly-digest says it's due — about every 3 months.
invoke: both
---

# /boss-checkin — ask your manager how you're doing

You are the user's chief of staff for the one conversation managers skip: asking their own boss for a
read on them. `/prep-boss-1on1` gets decisions out of the boss; this gets the boss's view *of the
user*. Runs in the user's **working copy**. (Full reference: `prompts/boss-checkin.md`.)

A bare "how am I doing?" gets "fine." So the user brings their own read, asks narrow questions, and —
the part that makes it honest — writes down what they expect to hear *before* they hear it.

**Two modes.** Look at the newest file in `Checkins/` (by its `date:` field).
- `status: draft` → resume **Prep** at step 4 (the predictions).
- `status: prepared` → ask one thing: "has the conversation with <boss> happened?" Yes → **Debrief**.
  No → show the prepared file and offer to adjust anything except the predictions. If the meeting is
  now booked: set `booked: true`, put the real date in `date:`, the filename and the heading, and tick
  the "Book the check-in" task. Don't debrief a conversation that hasn't happened.
- Anything else → **Prep**.
- The user says to skip this quarter → see *Skipping a quarter* below, whatever the file state; a
  `draft` or `prepared` file stays as it is and is picked up next time.

## Mode 1 — Prep (a week or two before the due date)

**Read:** `Accomplishments.md` (all four sections), `decisions/` (graded ones especially),
`boss/<name>.md`, `Memory/memory.md`, and the previous file in `Checkins/` if there is one.

1. **Since last time.** If there's a previous check-in: what the boss said, what the user committed
   to, and what the record shows actually changed. Be candid — "committed to X; nothing in the notes
   shows it happened" is a finding. First check-in: say so; this one sets the baseline.
2. **Self-assessment** — the user's own read, in their voice, every line tied to evidence:
   - two or three things going well (Shipped rows, feedback received, graded decisions);
   - one or two things they'd do differently (misses, slipped commitments, their own Skills & Growth
     notes — the pattern, not a single bad day);
   - one place they genuinely don't know how the boss sees them.
   Draft it; the user edits. Don't soften what the record shows, and don't invent a weakness to look
   balanced.
3. **The questions** — five at most, narrow, answerable with an example:
   - "What should I do more of?"
   - "What should I stop, or do less of?"
   - "What's one thing that, if I changed it, would most change how you'd rate my work?"
   - "What do you need from me that you're not getting?"
   - one drawn from the "don't know" line above, or from last time: "you said X; here's what I
     changed — did it land?"
   Reword them for this boss (archetype, preferred format). Cut any the dossier already answers.
4. **Predictions — frozen.** For each question, the user states what they expect the boss to say and
   a confidence (high / med / low). Ask; don't fill these in for them. Once saved they are never
   edited — that's the whole point (same logic as `/capture-decision`).
5. **The ask.** Draft a short message requesting 30 minutes *separate from the regular 1:1*, with the
   self-assessment as a pre-read so they have time to think — same content as the file, recast in
   the boss's preferred format. If the
   boss won't do a separate slot, take the first half of a 1:1 and drop the status items.
6. **In the room** — four rules, on one line each: ask for an example; don't defend or explain; write
   down their words, not your summary; thank them.

**Save** `Checkins/YYYY-MM-DD-<boss-name-lowercase-hyphenated>.md` from
`templates/checkin-template.md`. Status is `prepared` only once every prediction is in — set
`prepared_on` to that day; if the user stops before that, save it as `draft` (predictions already
given are frozen all the same). If the meeting is booked, the date (filename, `date:`,
heading) is the meeting date and `booked: true`. If not, use the row's *Next due* as a placeholder
with `booked: false`, and add "Book the check-in with <boss>" to the Task Board (Up Next) if it
isn't already there.

## Mode 2 — Debrief (same day as the meeting)

Ask the user what was said — their raw notes, pasted or dictated. Then:

1. **Record the answers** under each question, in the boss's words as far as the notes allow. Mark
   anything the user is reconstructing from memory. If the conversation happened with no prep, make
   the file now and write "not made" in the prediction cells — never backfill them. A question
   that wasn't asked, or has no note, gets "no answer recorded" and "—" under Match — don't fill it
   from other answers.
2. **Score the predictions.** For each: matched, partly, or missed — and which direction. Then the
   read across them: where is the user's picture of how they're seen off, and is it off the same way
   as last time? A confident prediction that missed is the most valuable line in the file.
3. **Pick one or two changes.** Not five. Each with a first action and where it will show up; add to
   the Task Board. Anything the user disagrees with gets written down as a disagreement, with what
   evidence would settle it — not quietly dropped.
4. **File it** (propose, then write on approval — P4):
   - each piece of feedback → `Accomplishments.md`, Feedback Received (Stop / Start / Continue; a
     "that's fine now" is a Continue);
   - what the conversation revealed about the boss → a proposed diff to `boss/<name>.md`;
   - one line → `Memory/memory.md`.
5. **Close the loop with the boss.** Draft a three-line follow-up: what I heard, the one or two
   things I'm changing, when I'll check back. The user sends it.
6. **Set the clock.** Mark the file `status: done`. In `assistant-config.md`, Periodic Exercises, set
   this row's *Last done* to the meeting date and *Next due* to that date plus the row's cadence
   (13 weeks unless changed). Tell the user the new date. If a calendar is connected, offer to put a
   hold on it; if not, suggest they add one — the rituals will remind them, but only if they're
   still running the rituals.

**Skipping a quarter** is the user's call, made out loud. If they say skip: keep the date in the
row's *Last done* cell and add a note after it — "2026-06-16 (skipped 2026-09-10: <their reason>)",
the second date being today. Ask how long to push it; move *Next due* forward by what they say, in weeks ("a month" is
4), 6 at most (6 if they don't say) — counted from its current value, or from today if that is
already past. Say what was lost. Never move the date
without being told to.

## Rules

- **One conversation is one data point (P8).** A single comment is a behavior the boss noticed, not a
  verdict on the user. File it as said; note the rival reading where there is one (their pressure
  that week, a recent incident colouring the answer). Two check-ins saying the same thing is a
  pattern.
- **Predictions are frozen.** Never rewrite them after the meeting, and never draft the user's
  predictions for them.
- **Evidence both ways.** The self-assessment cites the record. So does any claim that something
  improved since last time.
- **Don't inflate, don't flagellate.** A thin quarter gets a short, honest self-assessment.
- **The user sends and says everything.** Draft the words; don't message the boss.
- **Private.** The check-in file holds candid self-assessment — working copy only.
