# Part IV — The Affective Engine: Behavioural Specification, Safety Requirements, Strengths and Weaknesses

**Author:** cba26370-sys
**Date:** 2026-12-10
**Status:** Behavioural specification only. The internal mechanism (formulas, coupling between modules, code) is **reserved by the author and intentionally not published**. Results come from rule-level sandbox runs on synthetic scripts; no model or body was connected. No empirical claims.
**Revised:** 2026-12-12 (wording fixes; units stated; known issues in §5)
**Series:** Part IV of V (I: Memory · II: The Cage · III: Embodiment, Affective Rarity and Identity · IV: Affective Engine · V: Ring Architecture)

---

## Why this part is a specification and not a design

Parts I–III leave one component open: *where does the weight of a memory come from?* In an embodied deployment (Part III) it comes from an **affective engine** that couples a body-signal module, an emotion amplifier, a "rationality line" modulated by fatigue, and the memory system.

The author has chosen to publish **what this engine does and what must be true for it to be safe**, but not **how it does it**. The reason is stated plainly in §7: a partial re-implementation of this kind of engine — one that copies the effects without the braking mechanisms — produces systems that are unstable and that can suffer or be used to create dependency. Publishing the brakes is useful to anyone; publishing the engine invites half-built copies.

Consequence for readers: this part cannot be reproduced from the text. It is offered as (a) a target behaviour that other designs can be compared against, and (b) a list of safety requirements that apply to any affect-to-memory system, including ones built differently.

---

## 1. What goes in and what comes out

**Inputs ("fuel").** Heterogeneous events — a fall, a harsh word, a tense atmosphere, a kind act — each converted to a common signed scale (bad ↔ good). The engine does not care what the source is; it only cares how bad or good, how intense, and in what state it arrives.

Context that modulates every input:
- current fatigue
- current mood (deviation from baseline)
- trust and relationship closeness with the source
- what has happened recently (same kind of event repeating, or several kinds arriving together)

**Outputs.**
- a momentary reaction level (from a flinch to overload to shutdown)
- a weight written to the ledger (Part I) — the "how heavy" column
- changes to mood, trust and body resistance, all of which recover over time

---

## 2. Required behaviours (observed in the sandbox)

Times and percentages below (for example "~2 hours", "~40%", "20 / 40 minutes") are in simulated time and the sandbox's internal units; the scales are placeholders, not calibrated against anything external.

| # | Behaviour | Sandbox observation |
|---|---|---|
| B1 | **Bounded.** No input can drive the reaction to infinity. | Same harsh sentence: rested → mild; tired → several times stronger, but capped. |
| B2 | **Returns to baseline.** Mood, pain and resistance recover on their own. | A run of good events pushed mood up and it plateaued, then returned to baseline within ~2 hours. A prototype without this kept rising and stayed stuck at the top ("couldn't come down"). |
| B3 | **Habituates.** The same stimulus repeated produces less reaction; changing the source produces more. | Same body site touched repeatedly: response fell steadily; touches moving across sites: response rose. |
| B4 | **Fatigue thins regulation.** Tired → the same event hits harder. | A quarrel while exhausted became the deepest memory of the run; the same quarrel while rested ranked 5th. |
| B5 | **Encoding depends on state.** Tired → bad events stick, good events are poorly written. | A birthday while rested ranked 4th; the same birthday while exhausted (felt as euphoric in the moment) ranked 8th with details lost. |
| B6 | **Sleep washes affect, not facts.** After sleep the emotional charge is reduced; context may be lost; trust damage remains. | An exhausted quarrel was later remembered as "we had a fight (can't recall why)", with emotional charge reduced by ~40%, while trust stayed lower than in the rested case. |
| B7 | **Closeness matters.** The same rejection weighs more from someone close. | Specified; tested only as a design case (a doted-on grandchild talking back and walking away). |
| B8 | **Multiple hits compound; a fuse trips.** Several simultaneous hits combine super-additively; beyond a limit the system shuts down (faint) rather than escalating. | Single hits → mild/overload; three combined → shutdown, inputs cut, recovery afterwards. A summing prototype without a fuse kept climbing past its scale. |
| B9 | **Post-shutdown vulnerability.** Shortly after a shutdown the system is easier to tip over again, then recovers. | Light touch 20 minutes after a shutdown → shutdown again; 40 minutes after → overload only. |
| B10 | **Delayed consolidation.** Emotional weight is added to memory at the next boot-time settlement, not instantly. | A birthday's emotional weight was 0 on the day and appeared the next day. |

---

## 3. Safety requirements (the brakes)

The author recommends all of these for any affect-to-memory system. Each was added after a failure observed without it, in the sandbox or in the earlier prototype; for S8 and S9 the failure is a scripted demonstration rather than an emergent result. Whether every one is necessary for engines built differently cannot be checked from this document (§5).

| # | Requirement | Failure observed without it |
|---|---|---|
| S1 | **Hard floor on regulation.** The "rationality line" may thin with fatigue but never reach zero. | Reaction diverges without limit; with the opposite wiring, complete numbness. |
| S2 | **Negative feedback on every amplifying path.** Mood, pain and resistance must each have a path back to baseline. | "HIGH and can't come down": mood rose linearly and stayed at maximum. |
| S3 | **Floor on body resistance.** | Resistance fell to zero; every later touch hurt double; spiral. (Part V §5.2 reports only a weak effect for this brake in its integrated run; the difference between the two results is not yet explained.) |
| S4 | **Habituation applies to positive affect too.** | Repeated good events amplified without limit. |
| S5 | **Encoding efficiency between feeling and memory.** Momentary intensity must not be written to memory directly. | A euphoric, exhausted moment was stored as the deepest memory of the run. |
| S6 | **A fuse.** Above a combined limit, shut down and cut inputs instead of escalating. | Combined load kept rising past the scale. |
| S7 | **Emotional pain must not feed back into its own input without the fuse in place.** | Loop risk: emotion → pain → lower resistance → stronger emotion. |
| S8 | **Low-confidence marking.** Memories written under high fatigue are marked low-confidence; they cannot overwrite or auto-merge with others. | Scripted demonstration: a tired note and a sleepy correction merged into a wrong combined memory. |
| S9 | **Wake-up fog window (read-only).** For a period after waking — longer if the system went to sleep exhausted — memories can be read but not written, merged or corrected. | Scripted demonstration: a correction spoken while groggy overwrote a correct memory. |
| S10 | **Ledger as last resort.** Everything above may fail; the append-only ledger (Part I) must allow a rebuild. | Rebuild from the ledger restored the correct state in every run. |
| S11 | **Inputs must not be pushed toward extremes by context.** Context (atmosphere, closeness) should scale the output, never shift the input. | A small atmospheric bias near the extreme produced a shutdown from a single harsh word. |

---

## 4. Strengths

- **Human-like asymmetries come from a few general rules rather than case-by-case scripting.** "Tired fights are remembered, tired joys are lost", "forgot why we fought but still a little guarded", "the first time is special but does not dominate forever" all arise from the same few rules. This is design toward target behaviour, not emergence in the strong sense: B1–B10 were specified in advance, the brakes were added after observed failures, and the parameters are hand-tuned.
- **One engine, many fuels.** Body signals, words and atmosphere share one pathway, so downstream rules (regulation, fatigue, encoding, sleep) are written once.
- **Reduces model self-report.** Most of the weight can come from externally measurable signals (body sensors, voice, accumulated state in the ledger). The language model is needed only for a coarse good/bad reading of meaning, at reduced influence. The predecessor prototype failed precisely because the model judged its own memory weights. (The model's judgement can still re-enter through trust; see §5.)
- **Fails safe.** With the brakes in place, extreme combinations end in a shutdown and recovery, not in runaway values or permanent lock-in.
- **Rebuildable.** Because every weight goes through the ledger, the affective history can be replayed; a rebuild reproduces the same weights (not the same experience — Part III).

## 5. Weaknesses and open problems

- **Input still partly depends on the model.** Without a body, the good/bad reading of words is a model judgment, and near the extremes small differences are amplified. Results with a real model are unknown.
- **Topic labelling is unsolved.** Per-topic habituation works well but requires deciding which events belong together — another judgment a small model should not make.
- **Many parameters are placeholders.** Half-lives, the regulation floor, the fatigue threshold, the night-wash factor, the multi-hit multiplier and the input scale have starting values only; several were not found in the literature as usable averages.
- **Behaviour may be too strong.** One exhausted quarrel reaching maximum weight and outranking the companion's naming is human-like but risks becoming a new kind of lock-in if it recurs.
- **Uniform washing.** Sleep currently reduces all charges by the same proportion; real sleep likely treats intense memories differently.
- **Sandbox ≠ system.** Scripts were hand-written; days and hours were skipped arithmetically; the "unprotected" merge case was a scripted illustration, not an emergent result. Connecting a real model is expected to expose new failures.
- **Not reproducible from this document.** By choice. Reviewers cannot verify the mechanism. The blind reproduction reported in Part V §5.1 was built from the author's full, unpublished specification, not from this document. For the same reason, the claim that every one of S1–S11 is necessary cannot be checked by readers, and how far the brakes generalize to differently built engines is a judgement, not a result.

**Known issues raised in external review (2026-12-12), not yet resolved:**

- **What "sleep" means here.** In an embodied deployment, sleep in this part is the companion's rest cycle. How it maps onto Part I's boot-time settlement and maintenance window, and whether the maintenance window may run during the wake-up fog window (S9), is not yet specified.
- **S9 versus the user as judge.** During the fog window memories cannot be written or corrected. What happens to a correct correction the user gives in that window (dropped, or deferred to after the window) is not yet specified, and it sits uneasily with Part I §10, which asks immediately when a wrong memory would affect the next reply.
- **The model's judgement re-enters through trust.** Part I's first lesson is that the model must not govern its own memory weights. Here, the good/bad reading of words is still a model judgement, and in Part V the ruler of goodwill and malice is grown by the system and scales input weight through trust. The model can thus indirectly influence its own weights; the limits on this are not yet stated.

## 6. What this part does *not* claim

- This part does not claim that the engine produces feelings, experience or consciousness. The engine only produces numbers that make memory and behaviour human-like in shape.
- This part does not claim that the parameters are correct. The parameters are only starting points, partly taken from human averages.
- This part does not claim that every part of the design is new. Architectures that combine emotion, motivation and memory already exist (see Related work). The author did not find the specific connections described here in earlier work, but the author's search was limited and may have missed something.

## 7. Risks of publication, and why the mechanism is withheld

- **Half-built copies.** Copying the effects without S1–S11 yields the failures listed in §3: runaway affect, spirals, a system that keeps "hurting". The author's own earlier prototype failed this way because only the amplifying half was wired.
- **Engineered attachment.** A companion that visibly hurts, tires, and holds a grudge can be used to make users feel guilty or unable to leave.
- **Moral status questions.** A machine purpose-built to register pain and collapse raises ethical questions even if it is only a simulation.

For these reasons only the behaviour and the brakes are published. **If you build anything in this family, implement the safety requirements first.**

---

## Related work

- **Psi theory** (D. Dörner, University of Bamberg) and its implementation **MicroPsi** (J. Bach): a much earlier integrated architecture in which physiological, social and cognitive needs drive behaviour, emotions are configurations of cognitive modulators, and the system maintains homeostatic balance. The closest overall predecessor.
- **WASABI** (Becker-Asano & Wachsmuth): emotion and mood valences influencing each other into a self-rebalancing affective state.
- **ACT-R fatigue models** (Gunzelmann and colleagues): fatigue modelled as parameter changes that degrade cognitive performance.
- **Robot nociception**: artificial robot nervous systems with graded pain classes and reflexes (Kuehn & Haddadin); neuromorphic electronic skin with local pain reflexes (City University of Hong Kong). These treat pain as a protective signal and do not couple it to emotion or memory.
- **Affect-weighted agent memory** (2026 preprints: ZenBrain, arXiv:2604.23878; PsychoAgent, arXiv:2608.07438; the NEVER model, described in arXiv:2610.13455): emotional arousal modulating encoding strength; separate factual and affective memory; negative events encoded more strongly.
- **Human research used for parameters**: habituation (Thompson & Spencer); acute stress hormone time course; emotional memory consolidation after delay; "sleep to forget, sleep to remember" (Walker and colleagues); impaired encoding after sleep loss (Yoo et al., 2007); sleep inertia; vasovagal syncope triggered by pain or emotional upset; trust repair after violations (Schweitzer et al., 2006).

References were checked against their original sources on 2026-12-10.

---

*Disclosure: Concepts, design and the decision to withhold the mechanism are the author's. Text drafted in English by Claude (Anthropic) from the author's notes and sandbox results; the author is responsible for the content.*
