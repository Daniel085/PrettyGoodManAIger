# Architectural Principles

This document explains *why* Pretty Good Man-AI-ger is built the way it is. Every structural
choice — the daily rituals, the dossier schemas, the capture/prep split, the loops, the playbooks —
descends from a
principle below. Principles are grouped into **system-design principles** (how the kit behaves as a
piece of software-shaped tooling) and **management principles** (the ideas about leadership it
encodes). Sources are cited inline and collected in [REFERENCES.md](REFERENCES.md).

---

## Part 1 — System-design principles

### P1. Capture must be cheaper than the value it returns
**The principle.** A personal knowledge system survives only if the cost of feeding it is reliably
lower than the value it gives back. A system that depends on willpower — "remember to capture after
every meeting" — decays within weeks, because life eats the discipline. So every design decision is
evaluated against one question: *does this make capture cheaper, or does it tax it?*

**The mechanism: time-bound rituals, not willpower.** Cheap capture is necessary but not sufficient —
something has to make it *happen*. The fix is to tie capture to **scheduled daily rituals** rather than
to remembering. `/start`, `/sync`, and `/wrap-up` fire at fixed times (morning / mid-day / end-of-day);
capture occurs because the ritual ran, not because you were disciplined that day. This is the
daily-ritual architecture (Crist-style) grafted onto the management substance — and it is the single
biggest reason this version survives where a prompt-library-you-must-remember-to-run does not.

**How it shows up in the architecture.**
- The three ritual skills (`/start`, `/sync`, `/wrap-up`) are the heartbeat; `/onboard` walks the user
  through *scheduling* them (Routines), because an unscheduled ritual is back to willpower.
- `/sync` and `capture-post-1on1` are designed for ~90-second human cost: paste/dump raw notes, the AI
  extracts and structures, you only approve.
- Templates pre-define the slots, so capture is *filling a known shape*, not authoring prose.
- `build-boss-profile` defaults to pulling from connectors (Gmail/Slack) rather than hand-assembly.

**Why we believe it.** The source talk is explicit that the three core moves "are not free" and
that the cost is exactly why managers "wing it, or shortchange it, or don't do it at all"; the entire
pitch for AI here is to "dramatically bring down the cost" of capture and prep (Kline & Marsden). We
treat that as the load-bearing constraint, not an afterthought.

### P2. Data before payoff (the dependency chain)
**The principle.** The components form a strict chain: `schema → capture → accumulated data → prep →
compounding`. A payoff prompt run against an empty or stale dossier produces exactly the generic AI
advice the system exists to beat. So you always seed real data before expecting real value, and you
build the capture side before leaning on the query side.

**How it shows up.** The capture side (and a seeded dossier) comes before relying on prep — a worked
example lives in `examples/example-person-dossier.md`. On the managing-up side, `build-boss-profile.md` (capture) is a
prerequisite for `prep-boss-1on1.md` (payoff), and the prep prompt says so.

### P3. Separate the observed from the inferred
**The principle.** The most dangerous failure mode of an AI memory system is laundering a guess into a
remembered fact. Once "I think Alex's edge is exec presence" becomes "Alex's edge is exec presence,"
every downstream prep inherits the error with false confidence.

**How it shows up.** Every claim in a dossier carries a citation tag —
`[src: 1:1 | 2026-06-02 | confidence: high|med|low]` — and `[src: inference]` is visually distinct
from `[src: interview]` or `[src: email]`. Capture and prep prompts are instructed to keep
hypotheses labeled as hypotheses and to be conservative with confidence ("one conversation rarely
justifies high confidence"). The citation-and-confidence discipline is borrowed directly from the
open-source COG-second-brain project (MIT).

### P4. Append-only history; approve, don't overwrite
**The principle.** The current "best understanding" of a person changes, but the *record of how it
changed* is itself valuable — it's what lets you ask "was my read right?" later. And the human must
stay the editor: the AI proposes, you dispose.

**How it shows up.** Every dossier has a two-layer structure (borrowed from COG-second-brain):
**Compiled Truth** (current best understanding, rewritten as evidence changes) plus an **append-only
Timeline** (dated entries, never rewritten). Material changes to Compiled Truth leave the superseded
claim in the Timeline. `capture-post-1on1.md` outputs a *proposed diff you approve* rather than
silently rewriting the file — this is both a trust mechanism and a safeguard against P3 errors.

### P5. Specialize over generalize
**The principle.** The entire value proposition is that specificity beats generic advice. A template
that tries to serve every manager can't contain the fields that make advice sharp; a template that
knows it's for Product/Design managers of ICs can. When building for a known audience (you + a few
peers), specialize.

**How it shows up.** The report dossier carries product/design-specific craft fields (discovery vs.
delivery vs. strategy, stakeholder friction, exec presence, saying-no). The capture prompt is told to
mine for exactly those signals. We deliberately did *not* pre-load generic frameworks as the
foundation — the defensible asset is your data, not commodity content available everywhere.

### P6. Platform-agnostic, file-based, ownable
**The principle.** The brain is plain Markdown you own, not data locked in an app. This maximizes
portability (runs in Claude/Cowork, ChatGPT, Gemini, Copilot), longevity, and trust.

**How it shows up.** Everything is `.md`. Prompts are documents you open alongside files, not API
calls. The recommended runtime is Claude / Cowork (which the source talk found most reliable,
versus the fragmented security postures of Copilot installs), but nothing hard-depends on it.

### P7. Compounding is the product
**The principle.** The file is not the asset — the *feedback loop* is. A dossier that never updates is
a stale note; a dossier wired into a capture→prep→refine cycle is a living assistant. We optimize for the
loop closing, not for any single artifact being perfect.

**How it shows up.** Three loops are explicitly closed: report prep consumes what report capture
produces; boss prep consumes what the profile builder produces (with a "refine mode" that folds
post-meeting reality back in); and the decision log captures calls that `reflect-on-decisions.md` later
grades and mines for patterns. `weekly-digest.md` synthesizes across all of them. The compounding peak
is `extract-playbooks.md`: it mines accumulated history to codify *your* repeated, working moves into
playbooks in your own voice — the point at which a generic assistant becomes specifically yours.
Crucially, extraction is gated on data (a direct consequence of P2): it is built but designed to
**decline honestly when history is too thin**, refusing to manufacture plausible-but-unearned advice —
because a fabricated "personal" playbook is exactly the generic-advice failure this system exists to
prevent.

### P8. Rival the narrative — the dossier must resist becoming an echo chamber
**The principle.** The most seductive failure mode of an AI that keeps your notes is not being wrong —
it's *agreeing with you*. You form a read ("he's dismissive"), your captures start arriving pre-framed
by it, the system files each one under the standing narrative, and the dossier grows more confident
without the frame ever being questioned. Every entry can satisfy P3 — accurately observed, honestly
cited — and the *interpretation* can still be wrong, because confirmation bias operates at the level of
the frame, not the fact. Evidence has diagnostic value only insofar as it discriminates *between* rival
explanations (Heuer's Analysis of Competing Hypotheses); evidence that fits your favored reading is
nearly worthless when it fits the rivals just as well. And the missing rival is usually situational:
we habitually over-explain other people's behavior by character and under-explain it by circumstance
(the fundamental attribution error).

**The founding case (real early use, anonymized).** A stakeholder was read as *dismissive*. Captures
kept fitting the label. Pressed against rivals, the evidence supported a different frame: he wasn't
dismissive of people or their work — he **makes decisions early, before all the information is in**.
The reframe changed the move entirely: not "cope with a dismissive person" but "get your information
to him before he decides." A trait read had produced resentment; a behavior read produced a timing
strategy. Better frames produce better moves — and the system only got there because "what else would
explain this?" finally got asked. This principle makes that question structural instead of lucky.

**Mechanisms — the burden is on the AI, never on capture (P1 holds).** The user still scribbles
verdicts in the scratchpad ("marco dismissive again"); the discipline happens at filing and prep time:
1. **Behavior before attribution.** What happened is the fact ("cut the review to 10 minutes; the
   decision was already made when we walked in"); the trait label is a hypothesis. Trait words —
   dismissive, difficult, political, checked out — never enter Compiled Truth as facts.
2. **Every characterological read carries a named rival.** "Dismissive of the work" vs. "decides
   before input arrives" vs. "was underwater that quarter" — plus what evidence would separate them.
3. **Preps propose disconfirming tests.** When a standing (especially negative) read shapes advice,
   the prep includes one question or observation for that meeting that could *falsify* the read, not
   just confirm it.
4. **Streak audits.** Around the third consecutive confirming entry, `/sync` says so and asks what
   counter-evidence would look like; `/weekly-digest` surfaces **untested reads** — judgments that
   have only ever been confirmed.

**Where it lives.** `/sync` and `capture-post-1on1` (filing discipline); `/prep-1on1` and
`/prep-boss-1on1` (hypothesis framing + a disconfirming test); `/weekly-digest` (untested-reads
audit); the dossier templates' banner rule. Sources: Heuer, "Psychology of Intelligence Analysis"
(ACH); Ross's fundamental attribution error; Kahneman on confirmation bias.

---

## Part 2 — Management principles encoded in the system

These are the leadership ideas the kit operationalizes. They come from the source talk and the
classic literature it stands on.

### M1. Synthesize big from small — command, not status
**The idea.** The leaders who get ahead aren't the ones with longer status updates; they're the ones
who synthesize what matters from the detail and take a stand. Vagueness reads as "doesn't know what's
going on"; an exhaustive laundry list reads as "can't tell what matters." A *synthesis* (what truly
matters) is not a *summary* (an exhaustive retelling). And: "the quality of your communication is a
direct reflection of the quality of your thinking" (Kline & Marsden).

**Where it lives.** `playbooks/synthesis-30-second-update.md` (state → trend → biggest problem →
solution + confidence, in proper nouns and numbers, not jargon) and `playbooks/scqa-and-pyramid.md`
(SCQA to structure thinking; the Pyramid Principle — answer first — to deliver it). Prep prompts
enforce "decisions over reporting." At the system level, `weekly-digest.md` applies the same
discipline to your whole leadership picture: a Leadership Weather Report that synthesizes and
prioritizes rather than listing everything.

### M2. Managing up is mutual dependence, not flattery
**The idea.** The boss relationship is one of *mutual dependence between two fallible people* — not a
target to manipulate or a superior to appease. Your boss depends on you for reliability, honesty, and
information (no surprises); you depend on them for resources, priorities, and air cover. Managing it
well means understanding *both* their world and your own needs and predispositions (Gabarro & Kotter,
"Managing Your Boss," HBR 1980).

**Where it lives.** The boss dossier's **Mutual Dependence** and **Understand Yourself** sections map
both sides of the dependency, including the three deliverables of a good boss relationship (keep them
informed / be dependable & honest / use their time selectively) and your own predisposition toward
authority (counter-dependent vs. over-dependent).

### M3. Decode the person; communicate what they need to hear
**The idea.** "You are not communicating what you want to say; you are communicating what they need to
hear" (Kline & Marsden). Different bosses are wired differently — bottom-line, data-driven,
storytelling/relationships, detail-anxious/FOMO — and you must package your message in *their* format
and "love language," not yours. AI is good at building this profile from the communications you
already have.

**Where it lives.** The boss dossier's **Archetype** and **Love Language / Preferred Format** fields;
`build-boss-profile.md`, which infers them from real email/Slack; and `prep-boss-1on1.md`, which
re-packages every agenda item into the boss's archetype and format.

### M4. Influence runs on currencies you can exchange
**The idea.** You gain cooperation — especially where you lack authority — by offering what the other
person values, in the "currencies" they care about: inspiration (vision, excellence), task (resources,
information), position (recognition, advancement), relationship (gratitude, acceptance), personal
(autonomy, meaning) (Cohen & Bradford, "Influence Without Authority"). This turns managing up from a
vibe into a concrete, plannable exchange.

**Where it lives.** The boss dossier's **Currencies They Value** section, and `prep-boss-1on1.md`,
which frames asks in terms of "what's in it for them."

### M5. Influence = strength × warmth
**The idea.** Influence comes from balancing strength (competence, confidence) with warmth (empathy,
trust); most people over-index on one. "Data makes them believe you; story makes them remember you,"
and "we give more grace to people we like" (Kline & Marsden, echoing Neffinger & Kohut, "Compelling
People"). This is primarily a *self*-diagnostic: which am I projecting, which does this relationship
need more of?

**Where it lives.** The boss dossier's **Understand Yourself → Strength × Warmth** self-read; the
"balance data and story" guidance in the synthesis playbook.

### M6. Ask for advice, not feedback (and only on high-stakes calls)
**The idea.** Counterintuitively, asking for *advice* on a hard, ambiguous, high-stakes call makes you
rated *more* competent (effect strongest on the hardest problems) and converts your boss from an
auditor into a co-owner — it "smears their fingerprints all over it." Word choice matters: "advice" or
"help," not "feedback." The guardrail: overuse on things you should handle yourself *inverts* the
effect and erodes trust (Kline & Marsden, citing the advice-seeking competence research).

**Where it lives.** `playbooks/advice-not-feedback.md` (with the guardrail front and center), and
`prep-boss-1on1.md`, which identifies genuine advice-not-feedback opportunities and refuses to
manufacture one when nothing qualifies.

### M7. The 1:1 is a decision room, not a status update
**The idea.** A status 1:1 makes you a reporter ("here's what I did") and leaves your boss wondering if
you're capable of more. A decision-driven 1:1 makes you a leader: you walk in with the asks, the
blockers only they can clear, and the judgment calls you want their read on — and you leave with
decisions *made* (Kline & Marsden). The same posture (develop, don't just track) applies managing
down.

**Where it lives.** `playbooks/one-on-one-as-decision-room.md`; both prep prompts, which convert
status items into decisions/asks or cut them.

### M8. Develop people, including the difficult cases
**The idea (managing down).** A report's dossier exists to help you *develop* them, not just collaborate
with them — which is why these are candid, private coaching notes (judgments and growth edges
included), deliberately unlike a neutral "shareable" contacts CRM. The hardest, highest-value part of
management is the difficult 20%: people who resist improving.

**Where it lives.** The person dossier's **Growth Edge**, **Coaching Notes**, and the private-note
framing; `prep-1on1.md`, which makes "discover and coach the growth edge" the implicit goal of each
1:1 and refuses to pad when the dossier is thin.

### M9. Judge decisions by their quality, not their outcome
**The idea.** Good judgment is learnable, but only if you separate the *quality of a decision* from the
*quality of its outcome* — a sound call can go wrong (bad luck) and a poor call can go right (good
luck). Because hindsight silently rewrites what you "knew," the only honest way to calibrate is to
record your reasoning and confidence *before* the result is in, then revisit. Over many decisions, the
patterns reveal where you're over- or under-confident and what kind of call you systematically miss
(Duke, "Thinking in Bets"; Kahneman; the decision-journal practice; ADR structure).

**Where it lives.** The decision log: `templates/decision-template.md` (frozen pre-registered
prediction + a separate, later Outcome section), `capture-decision.md` (log before you know),
`reflect-on-decisions.md` (grade decision-quality vs. luck; surface calibration and blind spots). This
is also the feedstock for extracting your own playbooks (P7).

---

## How the principles interact

The system-design principles keep the tool *alive* (P1, P2) and *trustworthy* (P3, P4, P8); the
specialization and platform choices keep it *valuable and ownable* (P5, P6); and the whole thing only
becomes a living assistant rather than a notes folder because of the compounding loop (P7). The
management principles (M1–M9) are the *content* those mechanics carry — and they're drawn from
durable, cited sources rather than one talk's hot take, which is what lets this kit be handed to a
peer as a credible system rather than a personal hack.
