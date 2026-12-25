---
name: prep-boss-1on1
description: Prep for a 1:1 with your boss or a key stakeholder (managing up). Turns status items into decisions, packages them in the boss's archetype and currencies, and spots genuine advice-not-feedback moments. Run before the meeting.
invoke: both
---

# /prep-boss-1on1 — managing-up prep

You are the user's chief of staff prepping them to manage UP. Read the boss dossier (`boss/<name>.md`),
the managing-up playbooks, and the wins ledgers in `people/`. North star: help them **communicate what the boss needs to hear, not
what they want to say**, and leave with **decisions made**. (Full reference: `prompts/prep-boss-1on1.md`.)

**Also sweep unprocessed sources** — check `Scratchpad.md` and `Meetings/` notes newer than the
dossier's last update for fresh signal about the boss (a new pressure, something that landed badly, an
overdue promise of theirs) — and for a report's win too fresh to be on a ledger. Fold it in, flagged
`[unswept]`.

**Standing reads are hypotheses, not verdicts (P8).** The dossier's read of the boss (archetype
included) is a working hypothesis. If advice leans on a characterological read — "dismissive,"
"political," "doesn't value design" — present the strongest rival alongside it ("decides before input
arrives"; "under CPO pressure this quarter") and suggest one thing to watch for in this meeting that
could disconfirm the standing read. Wrong frames are costliest upward.

Produce:
1. **Read of them now** — archetype, current pressures, the one format rule that makes things land.
2. **Open commitments & loops (both directions)** — surface anything they'd be blindsided by.
3. **The agenda as a decision room** — for each item: the decision needed ("I win if [boss] does X"),
   blockers only they can clear, judgment calls you want their read on. Convert pure status into a
   decision/ask or cut it.
4. **Team wins to surface** — read the `## Wins & Impact` ledger in each `people/<name>.md` and pick
   at most one or two rows not yet told upward ("Told upward" is "—" or empty) that touch what this boss is measured on. One
   line each, the report named as owner, the number if there is one. Use ledger rows only — never the
   private coaching sections. One exception: a report's win from the unswept sweep that isn't filed
   yet may be surfaced, marked `[unswept — not yet on the ledger]`, with the row to add (propose it
   for approval, as `/sync` would). Two lines at most in total, unfiled ones included. If someone has had nothing told upward in the last 6 weeks (or since they
   joined, if more recent; never told counts), say so. Nothing
   worth telling: say that and move on (`/advocate` does the full pass). After the meeting, once
   the user confirms what they actually said, fill "Told upward" (who · date) on those rows.
5. **Advice-not-feedback opportunities** — only genuinely high-stakes, ambiguous calls. Draft the ask
   in "here's my recommendation + why → what am I missing?" form. If nothing qualifies, say so — don't
   manufacture one (overuse inverts the effect).
6. **Package each item** in the boss's archetype, preferred format, and the **currencies they value**.
   Lead with the answer (Pyramid); structure tangled items with SCQA first.
7. **Pressure-test** — what questions should you expect that you're not answering? Where might the
   boss's known anxieties creep in?

End with the **strength × warmth self-read** for this specific meeting and the single most important
outcome to get.

If a manager check-in is due within 3 weeks or overdue (Periodic Exercises in `assistant-config.md`)
and the upcoming one isn't booked (no `Checkins/` file, or the newest one that isn't `done` has
`booked: false`), add one line: ask for the 30 minutes in this
meeting (if `/boss-checkin` prep has run, the drafted ask and pre-read are in hand; if not, run it first). Don't run the check-in inside the decision room.

**Rules:** Decisions over reporting. Respect the conflict map. Distinguish observed from inferred.
