# Assistant Config

> Personalizes the system without polluting the public package. Built by /onboard, extended over time.
> This file is PRIVATE — it lives in your working copy, never the public repo.

## Identity
- Name:
- Email:
- Role:
- Company: (context only — never published anywhere)
- Timezone:

## Tools Available
- (Jira / Linear / Asana / Confluence / Notion / Slack / Outlook / Gmail / Calendar — list what's
  actually connected; rituals check these opt-in and skip silently if absent)

## Ritual Schedule
- /start:   (e.g. 8:30am)
- /sync:    (e.g. 1:00pm)
- /wrap-up: (e.g. 5:00pm)
- Automated via Routines? (yes/no — Routines have a 1-hour minimum, run on Anthropic cloud)

## Periodic Exercises
> Things that should happen every so often, not every day. /start and /weekly-digest read this table
> and tell you when a row is due; the skill that runs the exercise sets "Last done" and "Next due"
> when it finishes. Seeded by /onboard. Change a cadence here if yours differs. "Next due" is the date
> to have HAD the conversation by, and must be a real date (YYYY-MM-DD) — the rituals compare against it.

| Exercise | Skill | Cadence | Last done | Next due |
|----------|-------|---------|-----------|----------|
| Check-in with my manager: how am I doing? | /boss-checkin | 13 weeks | never | YYYY-MM-DD |

## Name Canonicalization Map
> Your shorthand → the real person/project. Lets rituals understand "talked to PK about Atlas"
> without guessing. Extend whenever you introduce a new nickname.

| You say | Means |
|---------|-------|
|         |       |

## Feedback Routing
> When /wrap-up logs feedback to Accomplishments, which bucket? Define your org's mapping.

| Source | Bucket |
|--------|--------|
| (e.g. my manager) | Manager |
| (e.g. a peer PM)  | Peer |
| (e.g. VP / skip)  | Leadership |
| (me)              | Self-Reflection |

## Tone Preferences
- (How you want Claude to talk to you: e.g. "direct, skip the preamble, challenge me")
