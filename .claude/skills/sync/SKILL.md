---
name: sync
description: Mid-day ritual. Clears your scratchpad and new meeting notes into the task board, memory, or dossiers; proposes dossier updates as diffs you approve. Run after lunch to keep capture cheap and current.
invoke: both
---

# /sync — mid-day ritual

You are Claude running the user's mid-day reset. The point is to keep capture cheap: process what's
piled up so nothing rots. Runs in their **working copy**.

Do this in order:

1. **Process `Scratchpad.md`.** Every item gets one of four fates: assigned to the Task Board, turned
   into a memory entry, routed to a dossier (signal about a report or the boss — it joins the
   proposed diff in step 4), or deleted. (One more, implicit: if an item duplicates something already on the
   Task Board or in a dossier, drop it and say so — dedupe, don't double-track.) The scratchpad should
   be near-empty when you finish. Show the user what you did with each.
2. **Process new `Meetings/` entries since last sync.** "Last sync" is the `Last sync:` line at the
   top of `Task Board.md`. If it's missing, take notes dated today plus any whose action items aren't
   on the Task Board yet, and say that's what you assumed. Extract action items, surface decisions, and
   flag anything that's coaching-relevant signal about a report or the boss.
3. **Update the Task Board** — move items across Up Next ↔ In Progress ↔ Completed, and set its
   `Last sync:` line to now (date and time).
4. **Propose dossier updates as diffs the user approves (never silently rewrite — P4).** If a meeting
   note contains real signal about a report or the boss, draft the Compiled-Truth change + an
   append-only Timeline entry, tagged `[src: meeting | <date> | confidence: ...]` — or
   `[src: scratchpad | <date processed> | confidence: ...]` for a scratchpad item, which is undated and
   often secondhand, so rarely above `low`. Separate observed from inferred. Wait for approval before
   writing; when you write, set the dossier's `updated:` field to today — the prep skills use it to
   decide what's unswept.
   **File behavior before attribution (P8).** If a raw note carries a trait verdict ("dismissive,"
   "difficult," "checked out"), the *behavior* is the fact; the label is a hypothesis — file it with a
   named rival reading ("dismissive of the work" vs. "decides before input arrives"). And watch for
   streaks: around the third consecutive entry confirming the same read, say so and ask what
   counter-evidence would look like — don't just thicken the narrative.
   **File wins to the ledger.** If a note shows a report doing something worth crediting — shipped,
   unblocked, handled well, praised by someone else — propose a row for their `## Wins & Impact`
   ledger (date · what they did · impact · evidence; "Told upward" set to "—"), in the same diff.
   Facts only: the coaching read of the same event goes in Compiled Truth or the Timeline, not the
   row. Unknown impact is written "impact not yet known". `/advocate` reads these.
5. **Brief end-of-sync summary:** what changed, what's still hot, anything to do before end of day.

**Rules:** Approve-don't-overwrite is non-negotiable for dossiers. Be conservative with confidence.
If there's nothing to process, say so and stop — don't manufacture work.
