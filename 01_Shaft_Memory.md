# Part I — Shaft Memory: A Ledger-Backed, Frequency-Tiered Memory Architecture for Small Local LLM Companions

**Author:** cba26370-sys
**Date:** 2026-12-10
**Status:** Conceptual design. Rule-level simulation only (December 2026). Not implemented on a live model. No empirical results are claimed.
**Revised:** 2026-12-12 (wording fixes; write-back rule 6 added; known issues from an external review in §13)
**Series:** Part I of V (I: Memory · II: The Cage · III: Embodiment, Affective Rarity and Identity · IV: Affective Engine · V: Ring Architecture)

---

## Abstract

Shaft Memory is a memory architecture for a small, locally-run LLM companion (target: ~8B-parameter models on a single 16 GB consumer GPU). It was designed after an earlier eight-module prototype collapsed when the model kept promoting its very first utterance into locked long-term memory and could never release it. The central design decision is therefore structural: **all scoring, decay, promotion and deletion are computed by an external program, never by the model itself**, and every change to memory must first be written to an **append-only ledger** that serves as the single source of truth. On top of this skeleton the architecture defines frequency-based tiers, decay that fades rather than deletes, a protected "remember this" flag, archival of historic moments, validity periods for corrections, follow-up on unresolved events, a split "sleep" (boot-time settlement plus an interruptible maintenance window), consolidation measured by retrieval cost, and a gated path toward internalization into model weights. The user — not the model — acts as the judge of whether a memory was recalled correctly.

---

## 1. Motivation

The predecessor system stored memories in five independent layers (short-term, temporary, long-term, moral self-learning, habit detection) and let the model tag its own memories (e.g. `[MEM:LOCK]`). The failure mode was simple and fatal: the model repeatedly locked its first sentence into long-term memory, nothing could release it, and memory as a whole degraded.

Two lessons were drawn:

1. **A model must not be the authority over its own memory weights.** Small models make silent judgment errors; if they can lock memories, one error becomes permanent.
2. **Forgetting must exist, but it must be safe.** Fading should move a memory out of the way, not destroy it, unless it is genuinely trivial.

## 2. Design principles

| Principle | Meaning |
|---|---|
| External computation | Scores, decay, promotion and deletion are computed by a program, not by the model. |
| Fading ≠ deletion | Faded memories are moved to a less-used place (as a summary); only trivial ones are eventually deleted. |
| Single source of truth | The append-only ledger is the only authoritative record (see §4). |
| User as judge | Correctness of recall is judged by the user's behaviour (correction or confirmation), not by the model. |
| Minimal model judgment | Any rule that would require the small model to make a semantic judgment is avoided or deferred. |

## 3. Structure: the shafts

### 3.1 Tiers
Memories live in five tiers ordered by frequency of use:

**high-frequency → frequent → normal → occasional → present**

("Present" translates the author's term 當下; earlier drafts said "momentary". The word is a label for the lowest tier, not a decision about its second role — see §13.)

Unlike the predecessor, the tiers are not independent boxes but one continuous "shaft": a memory moves up (promotion = remembered more deeply) or down (demotion = fading) along it.

### 3.2 Baseline rules (version "3", fixed 2026-12-07)
Numbers are starting values only.

1. **Decay** is proportional to the current score (~4% per day).
2. **Protection shield** depends on the number of *distinct days* a memory was mentioned, not the raw count.
3. **Same-session repetition counts once.**
4. **"Remember this" flag:** jumps +55 points, decays slowest, keeps full detail even when faded, is never auto-deleted, and is recalled in full when triggered.
5. **Fading ≠ deletion.**
6. **Archive:** historic moments (e.g. the first time the companion was named) are archived and never modified.
7. **Jump promotion:** strongly salient memories may skip tiers.
8. **Cue-triggered recall:** sunken memories surface only when a related cue appears in conversation (talking about childhood surfaces childhood memories).

### 3.3 Version 1.1 additions
- **Validity periods.** Each fact records when it became valid and when it was superseded. A conflicting new statement is not merged or overwritten; it is marked *conflict – pending confirmation*, the user is asked once, and only then is the new version made official. The old version is kept as history. Only one official version of a fact may exist. Fixed facts (birthday, name) change only on the user's explicit confirmation.
- **Open-loop follow-up.** Each event has its own rhythm. If it has been silent for more than 3× its usual interval (offline days excluded), it is marked unresolved and the companion asks about it once. The answer is written back into the original memory (e.g. "exam → taken, passed"), and the event is closed.
- **Hybrid retrieval (tentative).** Keyword plus semantic matching, so a paraphrase can still trigger recall ("nuts" → "allergy"). Deleted memories are never resurrected. Thresholds must be re-tuned once a real embedding model is attached.

Rejected for now (too heavy for an 8B model, or require model judgment): dream replay, memory "gravity fields", emotion filters, global ranking schemes.

### 3.4 Summary-first recall
Each memory carries a one-line summary. Recall scans summaries first, expands full detail only on a hit, then follows links sideways. This mirrors how the author reports recalling her own memories ("pour out the box, scan the summaries, follow the line that fits, let it branch") and saves tokens.

## 4. The ledger and write-back rules

The ledger is an append-only event log. Nothing in it is ever edited; corrections are new entries. Every memory structure (tiers, links, summaries, internalized weights) is a *derived view* that can be rebuilt from it (event sourcing).

**Write-back rules:**

1. **Automatic recall is read-only.** When the system retrieves memories on its own to answer, it may not modify them.
2. **Active recall may propose changes.** When the user recalls something herself ("I think it was…") or says "you remember that wrong", a change may be *proposed*.
3. **Every write records before, after, reason, and trigger** (which conversation, which sentence). A change with no reason is not written; it is marked pending.
4. **Fixed facts are separate.** Confirmation applies only to that single fact; related memories go through their own correction flow.
5. **Nothing changes the derived views except through the ledger** (Patch 1-1, §11).
6. **Embodied writes at the moment of production go through the same gate.** In embodied deployments (Part V), recall may re-weight a memory at the moment of production — this is how forgiveness works there. Such a change is written as a ledger entry with before, after, reason and trigger, like any other change. Rule 1 still holds outside this gate: automatic recall cannot modify memory directly.

This preserves reconsolidation ("recall rewrites memory") while preventing silent drift: recall can rewrite, but only through the same gate.

## 5. Curve plus links

Pure curves (each memory scored independently) are readable and debuggable but lose important-yet-unmentioned memories. Pure matrices (associative weights) resemble the brain but are hard to debug and prone to interference that looks like hallucination or false memory.

Shaft Memory uses both, with a division of labour:

- **Curve (base layer):** each memory's own score, decay and tier.
- **Links (upper layer):** strengths between memories. A link strengthens **only** when two memories are actually recalled together in the same session, or the user confirms they concern the same thing. Mere semantic similarity never strengthens a link. Links not co-activated for a long time weaken.

Interference is thereby confined to the link layer and cannot drag scores with it. (This parallels the complementary learning systems view: a fast, episodic store alongside a slow, integrating one.)

## 6. Sleep, split in two

A model that is switched off does not sleep; it does not exist. A model idling in VRAM is frozen, not consolidating. There is no "low-power" mode. Sleep is therefore redefined as **input closed, internal processing open**, and split:

**A. Boot-time settlement (pure program, model not involved).**
Using the timestamp of last shutdown, compute decay, fading, deletion, and the program-computable part of link changes. Output a *candidate list* (suspected duplicates, clusters frequently co-recalled, high-score memories unmentioned for a long time). Nothing is finalized here.

**B. Maintenance window (model awake, not talking to anyone).**
Summarization, merging and conflict marking happen here, and outputs are proposed changes, never overwrites. The window runs in small chunks, saves after each chunk, can be stopped by the user at any moment, and never starts by itself — only when the user allows it or the machine is idle (it competes with the user for the same GPU).

A model-free fallback exists for B: extractive summaries (selecting representative sentences rather than rewriting) and external similarity scoring that only *flags* suspected duplicates for confirmation.

## 7. Memory types by behaviour

Different memory kinds forget at different speeds (events fast, knowledge slowly, habits barely). Classification is done from observable behaviour, never by asking the model:

- **Habit:** an action recurring over a longer period on at least 3 distinct days, with no single pending outcome.
- **Knowledge:** something later *used as a premise* or explicitly stated as a fact to remember — not merely mentioned.
- **Event:** everything else. **When unsure, default to event** — it fades fastest, so misclassification is cheapest.
- **Unresolved event, not habit:** something mentioned repeatedly in a short period with an outcome still pending (e.g. talking about an exam before it happens).

Type is a *current decay profile*, not an identity; it can change (a birthday starts as an event and becomes a fixed fact).

## 8. Consolidation measured by retrieval cost

"How strong is a memory" is defined by how much effort recall takes:

1. **Not yet firm:** full detail must be expanded.
2. **Becoming firm:** the one-line summary suffices.
3. **Firm:** answerable without looking anything up — this is internalization.

Correctness is judged by the user, not the model:
- No correction for a while after summary-only use = **weak evidence** of correct recall.
- The user explicitly saying "yes, that's right" = **strong evidence**.
- A later correction **revokes** prior credit and marks the memory unstable.

## 9. Internalization (gated)

Internalization is the long-timescale continuation of nightly consolidation.

1. **Stable pool.** Entry requires: survival for a sufficient time (starting value 30 days), several correct recalls, no conflict record, stable links (not a one-time spike).
2. **The user selects.** Entry into the pool never triggers training automatically.
3. **Train on meaning, not verbatim text.** ("She likes coffee in the morning", not a quoted sentence.) Verbatim text is what locks.
4. **Cap per memory.** At most 1–3 paraphrases per memory, mixed with other data, light training.
5. **Rigidity test.** After training, if the model persists in the old answer when corrected, it has learned too rigidly → roll back.
6. **The ledger stays the ground truth.** When internalized weights disagree with the ledger, the ledger wins and triggers correction or retraining.

Internalization happens in the per-user layer (the "cage", Part II), never in the frozen base model.

## 10. Asking the user

- At most **3** questions per round, highest risk first (fixed facts changed, conflicting versions), then duplicates/merges, then internalization choices.
- Ask inline, in normal conversation; no separate review session.
- If a wrong memory would affect the **next reply**, ask now (briefly); otherwise defer to the maintenance window.
- If the user is in the middle of something important, or emotional intensity cannot be determined: **do not interrupt; avoid using the doubtful memory** in the reply, and ask afterwards.
- Low-risk items left unhandled for more than **2 weeks** stay unchanged and are no longer asked. (Automatic *non*-change is safe.)

## 11. Patch for Hole 1 (from external review)

**Hole 1: can the ledger really rebuild the memory?** If link strengths, frozen rankings or audit results are not in the ledger, a rebuild will differ.

- **Patch 1-1.** Derived structures may change only through the ledger. Every change (link strengthening/weakening, ranking freeze, audit finding) is first recorded as an entry; unrecorded changes do not count.
- **Patch 1-2.** For embodied systems (Part III), the ledger records the *weight* of an affective event, not the feeling itself. A rebuild reproduces the same weights, not the same experience.

## 12. Starting parameters

| Parameter | Starting value |
|---|---|
| Daily decay | ~4% of current score (may later become power-law) |
| "Remember this" jump | +55 points |
| Open-loop threshold | 3× the event's own rhythm |
| Habit threshold | ≥ 3 distinct days over a longer period |
| Stable pool | ≥ 30 days |
| Questions per round | ≤ 3 |
| Low-risk expiry | 2 weeks |
| Paraphrases per internalized memory | 1–3 |

Research on autobiographical memory suggests power-law retention (fast early loss, slow later loss); the proportional 4%/day rule behaves exponentially and may be replaced.

## 13. Limitations

- Never run on a live model. The three judgments still delegated to a small model — *does this count as a mention*, *is this the same thing*, *is this a confirmation* — may silently fail.
- The pass criterion is not "never wrong" but: **errors do not spread, and they are visible and correctable.**
- Important-but-unflagged memories are handled only by candidate signals (user returning to a topic on later days, long discussion, explicit emotion words) that are marked as candidates for user confirmation.
- The core experiment — rebuilding an identical memory state from the ledger alone — has not been performed.

**Known issues raised in external review (2026-12-12), not yet resolved:**

- **Resolved: write-back rule 1 versus the ring (Part V).** The ring writes back at every moment of production, which conflicted with rule 1. Rule 6 now routes those writes through the ledger gate ("recall can rewrite, but only through the same gate").
- **The present tier has two roles.** Here the tiers are ordered by frequency of use. Part V also uses the present tier as a holding area for the day's events until settlement after sleep. Whether this is one tier with two roles or two separate structures is not yet settled.
- **"Sleep" has two senses.** In this part, sleep is a program behaviour (boot-time settlement plus a maintenance window). In Parts IV–V it is also the companion's rest cycle (fatigue, night wash, wake-up fog). How the two map onto each other in an embodied deployment is not yet specified.

---

*Disclosure: The concepts and design decisions are the author's. The text was drafted in English with the assistance of Claude (Anthropic) from the author's design notes; parts of the design were stress-tested in discussion with Claude and with Muse (Meta). The author is responsible for the content.*

## Inspirations and related work

**Direct inspirations (ideas the design borrowed from):**
- **NVIDIA HBM stacked memory** — the image of vertically stacked layers joined through the stack inspired turning five independent memory layers into one continuous "shaft".
- **Claude's memory feature (Anthropic)** — how persistent, explicitly saved memories are stored informed the "remember this" flag.
- **Zep (temporal knowledge graph memory for agents)** — the idea of facts carrying valid-from / superseded-at times informed the v1.1 validity periods.
- **The author's own recall process** — "pour out the box, scan summaries, follow the line that fits, branch" informed summary-first recall.
- **Neuroscience of memory:** Hebbian learning (Hebb, 1949: connections used together strengthen) for the link layer; complementary learning systems (McClelland, McNaughton & O'Reilly, 1995: fast episodic store + slow integrating store) for curve-plus-links and consolidation; the synaptic homeostasis hypothesis (Tononi & Cirelli) for the idea that sleep rescales connections so strong links cannot monopolize; the forgetting curve (Ebbinghaus, 1885) and later findings that autobiographical memory follows power-law retention, with childhood amnesia and a reminiscence bump, for decay design and for protecting a companion's earliest period.
- **Event sourcing** (Fowler, 2005) — the append-only ledger and rebuild pattern.
- **LoRA** (Hu et al., 2021) — the lightweight per-user adapter assumed for internalization.

**Related work found during the design discussion (independent, not sources of the design):**
- Google Research and Cornell University's "Sleep" paradigm for LLMs (Google Research blog, 27 Oct 2026; arXiv:2606.03979): the model pauses new input and consolidates memory into weights, aiming to avoid catastrophic forgetting.
- The open-source **DAI** project (github.com/iSonik/DAI): a local model that updates its own weights through sleep cycles and tests itself before committing changes.
- **ZenBrain** (arXiv:2604.23878): emotional arousal modulates encoding strength; high-valence experiences receive higher initial weights and slower decay.
- **ZifaMem** (arXiv:2607.17564): structured memory for AI companions in which affect tags take part in consolidation and retrieval; an additional emotion state machine gave no measurable gain in its tests.
- **GAAMA** (arXiv:2603.27910): raw conversation turns kept verbatim as episodes beneath a concept-mediated knowledge graph.
- **REMem** (arXiv:2602.13530, ICLR 2026): a hybrid memory graph of time-aware gists and time-scoped facts.
- Cognitive architectures (SOAR, ACT-R) and recent work applying their design patterns to LLM agents.

References were checked against their original sources on 2026-12-10. Most 2026 items are preprints and had not been peer-reviewed at the time of writing.
