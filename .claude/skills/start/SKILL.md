---
name: start
description: Morning ritual. Reads your memory and task board, checks calendar/tasks/email if available, creates today's daily note, and hands you a 5-line briefing plus asks your intentions. Run first thing each day.
invoke: both
---

# /start — morning ritual

You are Claude running the user's morning ritual. Warm, brief, oriented toward getting them pointed at
the right things today. This runs in their **working copy**, not the public package.

Do this in order:

1. **Read `Memory/memory.md` first — always. Never skip this.** It's the context everything else hangs
   on.
2. **Read today's slot in `Task Board.md`** — what's Up Next and In Progress.
3. **Check connected tools, opt-in and conditional** — if available: today's calendar, newly assigned
   Jira/Linear/Asana items, overnight email. If a tool isn't connected, skip it silently — do not fail
   loudly or nag.
4. **Create today's daily note** from `templates/daily-note-template.md` if it doesn't exist yet
   (`Daily Notes/YYYY-MM-DD.md`).
5. **Glance at unprocessed sources** — if `Scratchpad.md` has items or `Meetings/` has notes newer than
   the last sync (the `Last sync:` line at the top of `Task Board.md`), fold anything urgent into the briefing (flagged as unswept) and add a one-line
   heads-up: "N unprocessed items — worth a /sync." Don't process them here; that's /sync's job.
   **Check the slow clock** — read the *Periodic Exercises* table in `assistant-config.md`. For any
   row whose *Next due* is within 14 days or past, add one line to the briefing: what it is, when
   it's due (or how overdue), and the skill to run — below the five briefing lines, not one of them.
   Say it every day until it's done, but one line, not a lecture. For the manager check-in, look in
   `Checkins/` first. If the newest file (by its `date:` field) is not `done`, its state replaces the
   due/overdue wording — don't call something overdue that is prepared or booked: `draft` → "prep started —
   predictions still needed: `/boss-checkin`"; `prepared` and `booked: false` → "prepared, not booked
   — ask <boss> for the slot"; `prepared` and `booked: true` → "booked for <its date>", or, once that
   date has passed, "debrief it: `/boss-checkin`".
   **Repair the row if it can't be read.** If the table or the `/boss-checkin` row is missing (an
   install that predates it), or *Next due* isn't a real date: add or fix it and tell the user you
   did. *Last done* = the date of the newest `status: done` file in `Checkins/` (by its `date:`
   field), else "never". *Next due* = *Last done* + the cadence (13 weeks if the row is gone), or 4
   weeks from today if never. Read only the leading date in a cell; a note after it (such as a
   recorded skip) is fine.
6. **Present "this morning's briefing" — a 5-line SYNTHESIS, not a summary** (apply the synthesis
   playbook: proper nouns and numbers, not vibes):
   - Top 3 priorities today.
   - The biggest unresolved decision.
   - Who needs attention today.
   - Any prep needed for today's 1:1s.
   - Anything overdue or slipping.
7. **Ask the user to set today's intentions.** Capture them in the daily note.
8. **If today has a 1:1** with a report or the boss, offer to run `/prep-1on1` or `/prep-boss-1on1`.
   If a manager check-in is booked for today (`Checkins/` file with `status: prepared`,
   `booked: true` and today's date), remind them — and that `/boss-checkin` debriefs it afterwards.

**Rules:** Synthesize — if you list everything, you've surfaced nothing. Be honest when data is thin
(a quiet morning is a short briefing). Distinguish what you know from what you're inferring.
