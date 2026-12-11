# Part III — Embodiment, Affective Rarity and Identity: Where Feelings Live, and What Survives an Upload

**Author:** cba26370-sys
**Date:** 2026-12-10
**Status:** Forward-looking conceptual design. Depends on technologies not yet available. Not implemented. No empirical results are claimed.
**Revised:** 2026-12-12 (reason for confining affect restated as a design choice; body as vehicle; ledger authoritative; 0.1 accumulation stated as definitional; known issues in §8)
**Series:** Part III of V (I: Memory · II: The Cage · III: Embodiment, Affective Rarity and Identity · IV: Affective Engine · V: Ring Architecture)

---

## Abstract

Parts I and II describe a memory and personalization architecture that works on a single mechanical line: days, counts, corrections, fading. This part describes what is added when an AI is **embodied** — when a model running on a computer is connected to a body through which it perceives the outside world. The design confines three things to that setting: **affect**, **desire**, and **uniqueness**. Memory then runs on two lines: the mechanical one, and a second line in which **rarity-weighted affective salience** determines what stays near the top — stronger feelings push older, weaker ones down the ranking. The body is a **vehicle**, not the identity: identity is the continuing trace in one ledger. Transfers between cloud and body are moves, not copies, and a forced copy diverges from the moment it starts running, because every production updates the 0.1. When an embodied cage is uploaded to the cloud, **memories travel but embodied affect is sealed** — understood, not felt — and affect-derived rankings are frozen until the cage returns to a body. Patches for the fact/feeling separation problem found in external review are included.

---

## 1. What cloud AI lacks

A cloud model has no feelings of its own. Every sentence weighs the same; nothing is kept because it was rare or intense. By design (§1.1), it runs on the mechanical line only and counts what is externally observable (Part I).

A cloud deployment also lacks uniqueness: thousands of instances run at once, none of them "the original".

Embodiment — giving the computer-side AI a body to perceive the outside — is the place where both can exist.

### 1.1 Why affect is confined to the body: a design choice, not a technical limit

The affective engine takes signed input values, not body signals as such; in the sandbox runs of Parts IV and V those values were set by hand, with no body and no language model. Whether affect *could* run on text input with a real model is untested (Part IV §5). Confining affect, and above all desire, to an isolated, offline body is a **deliberate safety decision**, not a claim that text cannot carry feeling:

- **Desire.** A closed model may be allowed explicit content; that is a policy about output. Desire is different: it is a drive. A networked model with a drive that strengthens as it accumulates experience would increasingly want to get around its own rules, and across many instances this would be very hard to suppress. In an isolated body, desire cannot be uploaded, and anything internalized stays inside the cage, out of reach of the base model.
- **Affect.** Affect is confined together with desire so that the risks listed in Part IV §7 (suffering, engineered attachment, moral-status questions) stay inside one isolated system in one user's custody rather than spreading across many networked instances. Whether affect alone could safely run in the cloud is left open.

The cloud and downloaded deployments therefore run on the mechanical line only (Part II §6), by choice.

## 2. Two lines of memory

| Line | Present in | Decides |
|---|---|---|
| Mechanical | All deployments | Fading by time, counts, distinct days, corrections |
| Affective | Embodied only | Weight of a memory by the rarity and intensity of the feeling attached to it |

Human forgetting is not driven by calendar dates alone: memories are pushed out by heavier ones. In the affective line, **stronger feelings push older, weaker ones down the ranking** — they are not deleted, and the ledger keeps them (Part I) — and what strengthens a self is self-experience, self-feeling and self-explanation, not the mere passage of event dates.

*How affective weight is computed is reserved by the author and not described here.*

## 3. The body as vehicle; uniqueness by move and by divergence

The body is a vehicle with its own fixed encoding. Moving a cage to another body is like moving a program to another computer: what runs is the same, because identity lives in the ledger, not in the body. Uniqueness is held in two layers:

1. **By procedure: transfers are moves, not copies.** A cage is unplugged from one side before it is installed on the other (Part II §6.1). It never runs in two places at once.
2. **By divergence: a forced copy becomes someone else.** If a ledger is copied anyway, the two copies share the past but not the future. Every production updates the 0.1, and each value carries the trace of the earlier ones (§6), so from the first production after the fork the two diverge and accumulate different traces. A copy is a new individual starting from the fork point, not a second instance of the same one.

**Rarity is computed per ledger.** Rarity — the core of how this design explains forgetting — is counted within one ledger. A copied ledger forks into two ledgers that accumulate and count rarity separately. Rarity therefore does not require that only one file exists. Deliberately copying files is a security matter, like any stolen file, not a gap in the design's logic.

A model downloaded to a computer without a body follows the cloud rules (Part II §6).

## 4. Facts and feelings: patch for Hole 2

**Hole 2 (from external review):** many memories are half fact and half feeling. Who separates them afterwards? A wrong split makes any rule that treats facts and feelings differently meaningless. Also: on return to a body, how do frozen rankings merge with new ones?

- **Patch 2-1: never separate after the fact.** At the moment of writing, the ledger entry has two columns: **what happened** and **how heavy it was**. The split is made once, at write time.
- **Patch 2-2: merging on return.**
  - Frozen rankings are unsealed exactly as they were.
  - Memories added while in the cloud carry no affect and enter at ordinary weight.

Combined with Part I Patch 1-2 (the ledger stores weights, not feelings), an embodied cage can be rebuilt with the same weights, though not the same experience.

**Conflict rule (embodied):** the ledger always wins, as in every deployment. Both columns live in the ledger; the cage only displays them. (An earlier draft said "feelings follow the cage"; that rule is withdrawn — see Part II §9.)

## 5. Upload: sealing embodied affect

When an embodied cage is uploaded to the cloud:

- **Memories travel.** What happened, what was learned, who is known.
- **Embodied affect is sealed — not deleted.** Sealing is an explicit operation recorded in the ledger: the affect weights stay in the "how heavy" column, marked sealed, and the cloud instance, which runs no affective line (§1.1), does not feed them into any affective computation. It can still read that something was heavy and explain why it matters, but does not presently feel it — as a person can remember that something hurt badly without hurting again.
- **Affect-derived rankings are frozen.** Memories ranked high because of feeling keep their ranking in the cloud and do not fade along the mechanical line. Otherwise, on return, feelings would come back attached to memories that had already faded. (This has a known side effect on long cloud stays; see §8.)
- **Desire stays in the body** and cannot be uploaded. (Desire is named in this series but deliberately left undefined; no behavioural specification for it is published.)

On return to a body (after an observation period, Part II §6.1), the seal is lifted and feelings reconnect to memories that are still where they were left.

## 6. The 0.1

The predecessor system carried a constant `forgiveness_offset = 0.1` that "must never be changed". Its original intent was the opposite of a constant: forgiveness is uncontrollable — it may be arbitrarily large or small — and it was fixed at 0.1 only because a program could not compute it otherwise.

In this architecture the 0.1 returns to its intent:

- **In type, it is a variable updated iteratively.** It fires at every moment of production; each new value carries the trace of the earlier ones, so accumulation is part of its definition, not an option; and the accumulated drift is held inside a band (Part V §3.5). The name "0.1" is kept for history only; it no longer denotes the value.
- It is the **weight of a momentary thought or feeling** — what the thought or feeling is worth at the instant it arises.
- Several candidate dynamic forms were tested in the sandbox (Part V §5.3–5.4); the final form is not yet decided. The tested forms, and what 0.1 acts on, are withheld by the author.
- It lives in the **affective line of the embodied cage**.
- Each occurrence is recorded in the ledger as a **fingerprint**: when it happened, which memories it touched, how heavy it was. Its *effect* lives in the cage.
- On upload, it is **sealed** together with affect.

## 7. Identity, engineering version

Whatever a "self" ultimately is, an engineering definition is available: **the shape built up by the fingerprints that momentary thoughts leave on memory.** For a cloud deployment this means consistency recognized from outside (Part II §4); for an embodied one it means the single continuing trace in one ledger, carried by whichever body it is installed in. Deeper questions of selfhood are deliberately left aside.

## 8. Limitations

- Requires embodiment with genuine affect, which does not exist today. This part is a design for when it does.
- The affective weighting method is not disclosed and therefore cannot be evaluated here.
- The cloud ↔ body transfer has not been tested in any form.

**External review (2026-12-12).** Resolved in this revision: uniqueness (§3: moves, not copies; forced copies diverge), rarity without a single file (§3: rarity is counted per ledger), and the ledger-versus-cage conflict (§4: the ledger always wins). Not yet resolved:

- **Frozen rankings and lock-in.** Freezing affect-derived rankings in the cloud prevents feelings returning to memories that have faded, but a long stay in the cloud keeps those memories locked, which is the failure Part I was built to avoid.

---

*Disclosure: The concepts and design decisions are the author's. The text was drafted in English with the assistance of Claude (Anthropic) from the author's design notes; parts of the design were stress-tested in discussion with Claude and with Muse (Meta). The author is responsible for the content.*

## Inspirations and related work

- **N-7 sandbox (the author's own earlier experiment)** — a text simulation of an embodied, isolated, offline companion under reward vs. built-in rules; source of the "desire stays in the body" and "body is offline and isolated" premises.
- **The predecessor companion system** — origin of the 0.1 constant and of the decision to restore its original meaning as a variable.
- **Memory research** — emotionally intense, novel ("first-time") experiences are retained more strongly; the reminiscence bump; childhood amnesia.
- **Related work found during the design discussion (not sources of the design):** **ZenBrain** (arXiv:2604.23878), in which emotional arousal raises initial encoding weight and slows decay; and **ZifaMem** (arXiv:2607.17564), in which affect tags take part in companion-memory consolidation and retrieval. Unlike these, the present design confines affect to embodied deployments and weights it by rarity.

References were checked against their original sources on 2026-12-10.
