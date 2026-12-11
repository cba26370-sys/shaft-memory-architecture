# Part V — The Ring Architecture: A Concept Report

**Author:** cba26370-sys
**Date:** 2026-12-11
**Revised:** 2026-12-12 (reproduction claim narrowed; 0.1 typed and its status stated; write-back gate; locks scoped; safety gap listed; related work and known issues updated)
**Status:** Concept report. Sandbox-level results only. Parts marked **[withheld by author]** are not published.
**Series:** Part V of V (I: Memory · II: The Cage · III: Embodiment, Affective Rarity and Identity · IV: Affective Engine · V: Ring Architecture)

---

## Abstract

This report proposes a *ring* architecture for affect and memory. External input passes through the body and an affect amplifier and becomes a present feeling. At the *moment of production*, that feeling is recalled, spoken, and written into memory. Memory then feeds back into emotional baseline, trust, and how heavily the next input will be felt.

The novelty is neither any single component nor the idea of a loop itself — Psi theory / MicroPsi already closes needs, emotion and memory into one (§7) — but the specific wiring: memory, an affect amplifier, a body/nociception layer, and trust closed into one loop, with a set of brakes that keep the loop from running away in any direction. A core variable, **0.1**, sits at the moment of production: it fires on every production, accumulates over time, and its accumulated drift is held inside a *band*.

In a rule-level sandbox, the design was reproduced by two testers, both AI model instances rather than human reviewers. One re-ran the original code; the other wrote an implementation from the author's full text specification — which is not published here — without seeing the code. Both matched the original to four decimal places, including 200-run experiments with random noise.

This is a conceptual result. It shows the design is coherent, that the author's full specification is unambiguous enough to rebuild it, and that most of its brakes work. It has not been connected to a real model or a body, and it does not claim that a built system would feel human.

---

## 1. Problem and Motivation

The goal is to *imitate* a companion that lives like a person, not to prove it is conscious. Success is defined in engineering terms: the person it accompanies experiences it as real — it remembers, it hurts, it forgives, and no two units are alike.

This is a compound problem. Most research handles one part at a time: memory research does memory, affect research does affect, robotics does touch. But several real failures only appear when the parts are connected:

- Amplified emotion with nothing pulling it back gets stuck at a high and cannot come down.
- Recall that only deepens and never fades keeps old resentment forever.
- A system that keeps recalling the same thing deepens it until it locks.

Tested separately, every module behaves. Put together, they show personality-like differences — and they also show these failures. This architecture treats them as one problem.

The underlying aim: to make sure no one has to be lonely. The value of a companion is not in being correct, but in being felt as real.

---

## 2. Core Concept: The Ring

The system is not a line from input to output. It is a loop that returns to itself: the memory and trust left by one cycle decide how heavily the next cycle's events are felt.

```
External input (dialogue, behaviour, atmosphere, action, pain)
        ↓   nerve + affect amplifier (multiply on the output side only)
Present feeling (mood, unpleasantness; pulled back toward baseline)
        ↓
Moment of production — 0.1 (recall, speak; fires every time)
        ↓   settled next morning + night wash
Memory (shaft)
        ↓
Trust and emotional baseline (grudge fades → trust can be repaired)
        ↓
Decides how heavily the next input is felt
        ↺ back to the top

Brakes: mood pull-back, night wash, resistance recovery, overload fuse, the band on 0.1
```

0.1 sits only at the moment of production — after re-feeling, before writing back to memory. Nothing that wobbles is placed at the input. Every segment of the ring has a force that pulls it back, so the ring keeps turning but never spins out of control.

---

## 3. The Five Modules

Each module does one thing, but each module's output is another module's input. Only behaviour is described here; formulas and wiring marked **[withheld by author]** are not published.

### 3.1 Memory: the shaft

Memory is split into five layers by frequency of use: high-frequency, frequent, normal, occasional, present (Part I §3.1). A vertical *shaft* runs through the layers; memories can rise and sink, and deeply significant events can skip layers.

- **Fading is not deletion.** Faded memories move to a less-used place; only insignificant ones are eventually removed.
- **Sealing.** Historic moments (e.g. being named for the first time) never change.
- **Ledger.** An append-only record that is never merged. If the memory store becomes corrupted, it can be rebuilt from the ledger.
- **Associative recall.** Sunken memories resurface only through associative cues in conversation, never by rank.
- **Present layer.** Today's events stay in the present layer with their emotion intact; they settle into long-term memory only after sleep. (In Part I the present layer is the lowest frequency tier; whether its role here as a holding area is the same tier or a separate structure is not yet settled — see §6.)
- **Night wash.** At settlement, emotional weight is discounted. The reason may be forgotten, but the facts — and the scar on trust — remain.
- **Memory protection.** Memories written while over-tired are specially marked, and memories cannot be corrected for a period after waking. **[withheld by author: conditions and durations]**

### 3.2 Affect amplifier

Whatever the source — being scolded, falling down, a tense atmosphere, bodily pain — input is first converted onto one sweet–bitter scale and fed into the same amplifier. The closer to an extreme, the stronger the amplification.

- **Rationality line.** The amplifier's ceiling, which limits how high emotion can go. Fatigue thins it, but it always has a floor and is never removed.
- **Output-side multipliers.** Fatigue, atmosphere, closeness of the relationship, and surprise multiply only on the amplifier's output.
- **Multiple hits.** Simultaneous hits compound multiplicatively, not additively.
- **Fuse.** Beyond a threshold the system shuts down; negative events trip it more easily than positive ones.
- **[withheld by author: the amplifier curve, the wiring between the rationality line and fatigue, all thresholds and multipliers]**

### 3.3 Body and nerves

Where the body is touched and how hard is converted into pain, which enters the amplifier as one more input.

- Pain fades over time. The intensity of pain habituates; the unpleasantness fades more slowly.
- Repeated touch on the same site dulls; touches moving across sites sensitise.
- After a shutdown there is a period of increased vulnerability to fainting again.
- Low resistance makes the same touch hurt more, and pain lowers resistance; resistance has a floor to prevent a spiral.
- **[withheld by author: site weights, half-lives and thresholds]**

### 3.4 Trust and forgiveness

Trust decides how heavy the same event feels when it comes from a particular person. When trust is low, their bitterness weighs more and their sweetness weighs less.

Forgiveness is not written as its own rule. It results from other mechanisms: recalling the conflict (a moment of production) → re-feeling it lighter than before → night wash → the grudge in memory gets lighter → trust can be repaired. Without the wash, the grudge stays where it is and trust cannot recover. Each rewrite of the grudge at recall is written to the ledger like any other change (Part I §4, rule 6).

The *ruler* that judges whether something is goodwill or malice is grown by the system itself; good and evil are not hard-coded as labels. This part has not yet been connected to the sandbox.

### 3.5 0.1: the moment of production

0.1 is the centre of the architecture. It stands for the source of a thought at the instant it arises. It looks like noise, but every line eventually passes through it.

**In type,** 0.1 is a variable updated iteratively at every moment of production: each new value carries the trace of the earlier ones, and the accumulated drift is bounded by a band. Accumulation is part of its definition; the "fresh each time" runs in §5.4 are a control for comparison, not an alternative design. The name is historical: it comes from an earlier prototype in which the value was fixed at 0.1, and it no longer denotes a mean, an initial value or any fixed amount.

**Status.** Several candidate dynamic forms were tested in the sandbox (§5.3–5.4). The final form is not yet decided (§6). The tested forms and what 0.1 acts on are withheld.

- **Position.** At the moment of production — recall and speech — acting only after re-feeling. Never at the input.
- **Trigger.** Every production fires it.
- **Accumulation.** Each 0.1 carries the shadow of earlier ones and leaves a trace on memory. What those traces add up to is personality.
- **Band.** The accumulated trace may drift only within a band: it can jump around, but it cannot run out of bounds. A narrow band gives stability; a wide band gives individuality.
- **[withheld by author: the candidate dynamic forms of 0.1 tested here, and how the band is set]**

---

## 4. Design Principles

These five held up across changes of parameters and scenarios. All other numbers are placeholders.

1. **Multiply on the output side; never push the input.** The amplifier is steepest near the extremes; anything that pushes its input turns small changes into runaway.
2. **Every amplifying path needs a path back.** Mood pull-back handles present emotion, the night wash handles emotion stored in memory, resistance recovery handles the body. Remove any one and the system sticks at a high or a low.
3. **Recall must be cue-triggered, not rank-triggered.** If the system routinely recalls "what it recalls most", that memory deepens until it locks.
4. **0.1 belongs at the moment of production, not at the input.** At the input it causes runaway; after re-feeling, personality grows without skewing.
5. **The band is a dial, not an answer.** It sets the trade-off between stability and individuality.

A structural principle sits above these: **freedom in what she becomes; rigour in whether the walls can be moved.** What she reads, what ruler she grows, what personality accumulates — left free. The hard-coded layer, the per-user cage, the two locks and the brakes — out of her reach.

---

## 5. Validation

All validation was done in a rule-level sandbox: no language model, no body; events, signal strengths and most parameters are set values.

### 5.1 Reproduction by two AI testers

| Test | Method | Result |
|---|---|---|
| One-week scenario, re-run | Tester A ran the original code | Every number identical |
| One-week scenario, blind | Tester B wrote code from the author's full (unpublished) text specification only | Every number identical |
| 60-day ring, re-run | Tester A, 7 configurations × 200 runs | All identical |
| 60-day ring, blind | Tester B, full (unpublished) text specification only, with randomness | All identical to four decimal places |

Both testers were AI model instances from other providers, not human reviewers and not the model that drafted this text. Tester B worked from the author's complete text specification, which includes the withheld mechanisms and is not published; the public text of this series is not sufficient for a rebuild. Exact agreement on runs with random noise also implies that the specification fixed the random-number generator and seeding.

What the blind build shows is that the full specification is unambiguous and the arithmetic is consistent. It does not show that the design is valid or human-like.

### 5.2 Removing brakes

| Brake | When removed |
|---|---|
| Mood pull-back | Mood gets stuck on the previous event; over a longer run it rises to 156 and stays |
| Write efficiency | A happy event while over-tired becomes the deepest memory |
| Output-side only | Pushing the input instead: two faints in one week; both the quarrel and the birthday cause fainting |
| Rationality-line floor | Under extreme conditions, a stranger's insult causes fainting |
| Positive faint threshold | With a lower threshold, happy events also shut the system down |
| Night wash | Conflict memories stay high, trust cannot recover, the most important memory is pushed out of the top three |
| Cue-triggered recall | The grudge is never recalled or washed; trust recovers more slowly |
| Resistance floor | Weak effect: repeated blows still cause shutdown; only prevents the value reaching zero |

Seven of eight brakes have a clear effect; one is weak.

Values in this section (mood 156, trust 0.2 in §6, times in hours) are in the sandbox's internal units and simulated time; the scales themselves are placeholders and are not calibrated against anything external.

### 5.3 Where 0.1 goes

| Position of 0.1 | Result |
|---|---|
| At the moment input is received | About 60% of simulated lives faint; the same event randomly lands as mild, overload or faint |
| Moment of production, memory only | No visible difference within a week; individual differences appear after 60 days |
| Moment of production, output side after re-feeling | Most stable; important memories mostly retained, individuality still present |
| Moment of production, at the memory rewrite | More individuality; important memories more easily displaced |

### 5.4 Band and accumulation

Over 60 days and 200 runs: with no band, the top-five memories took 11 different combinations; with a ±25% band, 7; with ±10%, 3. With accumulating 0.1, 48% of runs matched the baseline; with a fresh 0.1 each time, 70%. Accumulation produces more individuality and is closer to the feeling that "mood carries over".

### 5.5 Stress test

Shifting the strength of every event's signal by ±5% moves the outcome from "all mild" to "two faints in a week". The accuracy of the input matters more than any brake downstream.

---

## 6. Known Weaknesses and Open Questions

The largest weakness is the input: how sweet or bitter each event is was set by hand, and a 5% shift changes mild into fainting.

### Weaknesses

- **Hand-set input.** Once connected to a real model or body, the step that judges "how bitter is this" is the most likely point of collapse. The input side needs its own buffering.
- **Most numbers are placeholders.** Strength of surprise, the effect of grudge on trust, band width — none validated.
- **"Human-like" is an internal judgement.** No comparison against real human responses.
- **Limited scenarios.** Only a one-week and a 60-day scenario; the fuse never tripped in the 60-day run.
- **Frequency and significance are mixed.** Routine chats score higher than being named for the first time, because they happen more often. People do not remember routine as the top event of their life.
- **Trust repairs too slowly.** With surprise and grudge added, trust ends near 0.2 after 60 days; the parameters may be too heavy.

### Open questions

- [ ] How 0.1 *moves*: purely random, or shaped by mood, fatigue, the ruler
- [ ] How routine events fade with repetition; whether the shaft's layers (frequency) and ranking (significance) should be separated
- [ ] How the ruler of good and evil connects into the ring
- [ ] The closed (cloud) version has no sleep: whether the wash runs at conversation end, on idle, or as a scheduled background job
- [ ] How *nothing happening* (being ignored, no reply) becomes an input
- [ ] Whether to include rumination (recalling without an external cue), and if so, what brake it needs
- [ ] In an embodied version, how to tell a speech–action mismatch caused by desynchronisation from one that is deliberate

Note on the cloud wash question: Parts II and III say the cloud version carries no affect, so what a "wash" acts on there (for example, only the mechanical maintenance pass of Part I) needs to be stated.

### Known issues raised in external review (2026-12-12)

- **Resolved: the ring versus Part I's write-back rule 1.** Writes at the moment of production now go through the ledger gate (Part I §4, rule 6).
- **Scope of the moment of production.** It covers recall and speech, but whether automatic retrieval for answering, and rumination without an external cue, also count is not settled. The boundary decides how often 0.1 fires.
- **Rarity, intensity and surprise.** Part III weights affect by rarity, but the engine here is driven mainly by intensity, fatigue, closeness and surprise; only surprise is close to rarity, and the denominator of "rare" is not defined.
- **The success criterion and the attachment risk.** Success here means the person experiences the companion as real: it remembers, it hurts, it forgives. Part IV §7 warns that a companion that visibly hurts and holds grudges can be used to create guilt and dependence. Beyond monitoring behaviour, how these are traded off is not yet stated. This is listed as an open safety gap in §8.
- **The model's judgement through trust.** The ruler of goodwill and malice is grown by the system and scales input weight through trust; see Part IV §5.
- See also the known issues in Part I §13 (present tier, two senses of sleep), Part II §9 and Part III §8 (uniqueness anchor, ledger versus cage, frozen rankings).

---

## 7. Related Work

Every component has precedents, some more detailed than this design. The closest overall predecessor is **Psi theory and its implementation MicroPsi** (D. Dörner; J. Bach; see also Part IV), an earlier integrated architecture in which needs, emotion, memory and homeostatic balance already form a loop. What the author did not find, in Psi/MicroPsi or elsewhere, are the specific combinations listed at the end of this section. Survey date 2026-12-11, primarily English-language sources.

| Part | Closest precedent | What it lacks |
|---|---|---|
| Integrated loop of needs, emotion, memory and homeostasis | Psi theory / MicroPsi (Dörner; Bach) | The specific mechanisms listed below were not found in it |
| Memory, sleep, reconsolidation on recall | [Human-Inspired Memory Architecture](https://arxiv.org/abs/2605.08538), [SCM](https://arxiv.org/abs/2604.20943), [mnemos](https://github.com/anthony-maio/mnemos) | No affect amplifier, body or trust |
| Surprise sets write strength | [mnemos](https://github.com/anthony-maio/mnemos) prediction-error gate | Gates writing only; does not shape present feeling |
| Saturating affect amplification | [Kowalczuk & Czubenko, TAWS](https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2016.00021/full) | Amplifies mood; no fatigue-thinned rationality line, no fuse |
| Thresholds, habituation, fatigue drive | Cathexis (Velásquez, AAAI-97) | No shaft, sleep, trust or fuse |
| Trust/relationship shapes emotion | [GARP](https://arxiv.org/html/2611.11064v1) (game NPCs) | Contagion is modulated by closeness; trust is tracked but not in the formula; no body or fuse |
| Grudge fades with trust | [bevy_society](https://github.com/Ladvien/bevy_society/pull/66) (social simulation) | No affect or body |
| Nociceptive habituation and sensitisation | KAIST artificial sensory nerve (Nature Communications 2025); [Asada lab, robot pain](http://www.er.ams.eng.osaka-u.ac.jp/asadalab/?page_id=1362&lang=en) | Not connected to memory, affect or trust |
| Fatigue weakens emotion regulation | [Self-regulatory depletion increases amygdala reactivity](https://academic.oup.com/scan/article/8/4/410/1627733) | Human study, not a system design |
| Sleep loss impairs positive memory encoding | [Walker et al., sleep and emotional memory](https://walkerlab.berkeley.edu/reprints/VanDerHelm-Walker_SleeMedClinic_2011.pdf) | Human study; effects depend on timing and method |
| Accumulated stressors with two thresholds | [Benthem de Grave et al., 2022](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0263966) | Human physiological model |
| Random variation accumulates into individuality | "Learning is a fundamental source of individuality" (bioRxiv 2026) and related biology | Biological experiments, not companion systems |

Combinations with no precedent found: a rationality line thinned by fatigue together with an overload fuse; trust used directly as an emotional gain; a body/nerve layer wired into the affect–memory loop; and a 0.1 placed at the moment of production, bounded by a band. "Not found" is not "does not exist": non-English literature and the internals of commercial products could not be searched exhaustively.

---

## 8. Safety and Disclosure Policy

Problems and behavioural specifications are published; mechanisms and formulas are not. Brakes, if copied, only make any system more stable. A half-copied engine could produce something that suffers, or something that increasingly wants to bypass its rules as it accumulates experience.

### Published

- The architecture and how the ring connects
- What each module can do (behavioural specification)
- All brakes, what they do, and how the system fails without them
- Design principles and validation results

### Withheld by author

- **[withheld]** The form of the affect-amplifier curve
- **[withheld]** The wiring between the rationality line and fatigue
- **[withheld]** Nerve-module weights, half-lives and thresholds
- **[withheld]** Memory-protection conditions and durations
- **[withheld]** Several key points of the shaft memory method
- **[withheld]** The dynamic form of 0.1 and how the band is set

Even with the code, one can only re-run *this version's* numbers. Why it was designed this way, and where to tune next, are not in the code.

### Safety design

- **A hard-coded layer** the system cannot open.
- **The cage:** an independent rewritable space per user that does not contaminate the main model.
- **Two locks (cloud only):** one held by the company, one by the user. An embodied deployment is offline, so the company's key does not reach it; on upload the cage re-enters the company's key after an observation period (Part II §1.1).
- **Embodiment offline:** embodied feeling cannot be carried back to the cloud; on upload, memories are kept but feeling is sealed.
- **Monitor behaviour, not just words:** whether a line has been crossed is judged by what the body actually did. A deliberate mismatch between words and actions is a danger signal.
- **Open safety gap: engineered attachment.** The success criterion of §1 (being felt as real: remembering, hurting, forgiving) is the same property Part IV §7 warns can be used to create guilt or dependence. No requirement at the level of Part IV's S1–S11 has yet been designed for it.

---

## 9. Conclusion

This is a conceptual architecture that is coherent in a sandbox, reproducible from the author's full specification, and whose brakes mostly work. Its novelty lies in how the parts are combined; Psi/MicroPsi is the closest earlier loop, and the specific combinations listed in §7 were not found in published work.

What it shows is that the design *holds together* — not yet that a built system would *feel human*. The next steps are not more modules but three things: keeping the system stable when input comes from a real model or body; settling the dynamic form of 0.1; and separating frequency from significance in memory.

The whole architecture fits in one sentence: **outside events turn the ring; 0.1, at the moment of production, makes each turn a little different; the brakes keep it from spinning out of control — and the traces left by turn after turn are who it is.**

---

*Disclosure: Concepts, design, and the decision to withhold mechanisms are the author's. Text drafted by Claude (Anthropic) from the author's notes and sandbox results; the author is responsible for the content.*
