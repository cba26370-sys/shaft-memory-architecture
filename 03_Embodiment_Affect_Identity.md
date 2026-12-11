# Part III — Embodiment, Affective Rarity and Identity: Where Feelings Live, and What Survives an Upload

**Author:** cba26370-sys
**Date:** 2026-12-10
**Status:** Forward-looking conceptual design. Depends on technologies not yet available. Not implemented. No empirical results are claimed.
**Revised:** 2026-12-12 (reason for confining affect restated as a design choice; wording fixes; known issues added in §8)
**Series:** Part III of V (I: Memory · II: The Cage · III: Embodiment, Affective Rarity and Identity · IV: Affective Engine · V: Ring Architecture)

---

## Abstract

Parts I and II describe a memory and personalization architecture that works on a single mechanical line: days, counts, corrections, fading. This part describes what is added when an AI is **embodied** — when a model running on a computer is connected to a body through which it perceives the outside world. The design confines three things to that setting: **affect**, **desire**, and **uniqueness**. Memory then runs on two lines: the mechanical one, and a second line in which **rarity-weighted affective salience** determines what stays near the top — stronger feelings push older, weaker ones down the ranking. The body acts as the **physical anchor of identity**: the model file may be copied, but only the copy attached to the body continues to accumulate experience. When an embodied cage is uploaded to the cloud, **memories travel but embodied affect is sealed** — understood, not felt — and affect-derived rankings are frozen until the cage returns to a body. Patches for the fact/feeling separation problem found in external review are included.

---

## 1. What cloud AI lacks

A cloud model has no feelings of its own. Every sentence weighs the same; nothing is kept because it was rare or intense. It can only count what is externally observable (Part I).

A cloud deployment also lacks uniqueness: thousands of instances run at once, none of them "the original".

Embodiment — giving the computer-side AI a body to perceive the outside — is the place where both can exist.

### 1.1 Why affect is confined to the body: a design choice, not a technical limit

The affective engine itself can run on text-type inputs; the sandbox runs in Parts IV and V had no body at all. Confining affect, and above all desire, to an isolated, offline body is therefore a **deliberate safety decision**, not a claim that text cannot carry feeling:

- Desire placed in a closed, networked model would be hard to contain. A closed model may be allowed explicit content, but adding desire to it reverses the safety relationship and makes it difficult to suppress.
- In an isolated body, desire cannot be uploaded, and anything internalized stays inside the cage, out of reach of the base model.

The cloud and downloaded deployments therefore run on the mechanical line only (Part II §6) by choice.

## 2. Two lines of memory

| Line | Present in | Decides |
|---|---|---|
| Mechanical | All deployments | Fading by time, counts, distinct days, corrections |
| Affective | Embodied only | Weight of a memory by the rarity and intensity of the feeling attached to it |

Human forgetting is not driven by calendar dates alone: memories are pushed out by heavier ones. In the affective line, **stronger feelings push older, weaker ones down the ranking** — they are not deleted, and the ledger keeps them (Part I) — and what strengthens a self is self-experience, self-feeling and self-explanation, not the mere passage of event dates.

*How affective weight is computed is reserved by the author and not described here.*

## 3. The body as uniqueness anchor

The model file can be copied indefinitely. A copy, however, is frozen at the ledger state of the moment it was copied. Only the instance attached to the body continues to perceive, feel and accumulate experience. **What makes it one is not that the file is single, but that the body is.**

Affective rarity presupposes uniqueness: if one experience were distributed across ten thousand copies, "rare" would no longer mean anything. This is why affect and desire are confined to the embodied deployment, which is also isolated and offline.

A model downloaded to a computer without a body follows the cloud rules (Part II §6).

## 4. Facts and feelings: patch for Hole 2

**Hole 2 (from external review):** many memories are half fact and half feeling. Who separates them afterwards? A wrong split makes "facts follow the ledger, feelings follow the cage" meaningless. Also: on return to a body, how do frozen rankings merge with new ones?

- **Patch 2-1: never separate after the fact.** At the moment of writing, the ledger entry has two columns: **what happened** and **how heavy it was**. The split is made once, at write time.
- **Patch 2-2: merging on return.**
  - Frozen rankings are unsealed exactly as they were.
  - Memories added while in the cloud carry no affect and enter at ordinary weight.

Combined with Part I Patch 1-2 (the ledger stores weights, not feelings), an embodied cage can be rebuilt with the same weights, though not the same experience.

**Conflict rule (embodied):** facts follow the ledger; feelings follow the cage.

## 5. Upload: sealing embodied affect

When an embodied cage is uploaded to the cloud:

- **Memories travel.** What happened, what was learned, who is known.
- **Embodied affect is sealed — not deleted.** The cloud instance knows why certain things matter and can explain it, but does not presently feel it — as a person can remember that something hurt badly without hurting again. The cloud receives only text, so what remains is understanding, not sensation.
- **Affect-derived rankings are frozen.** Memories ranked high because of feeling keep their ranking in the cloud and do not fade along the mechanical line. Otherwise, on return, feelings would come back attached to memories that had already faded.
- **Desire stays in the body** and cannot be uploaded. (Desire is named in this series but deliberately left undefined; no behavioural specification for it is published.)

On return to a body (after an observation period, Part II §6.1), the seal is lifted and feelings reconnect to memories that are still where they were left.

## 6. The 0.1

The predecessor system carried a constant `forgiveness_offset = 0.1` that "must never be changed". Its original intent was the opposite of a constant: forgiveness is uncontrollable — it may be arbitrarily large or small — and it was fixed at 0.1 only because a program could not compute it otherwise.

In this architecture the 0.1 returns to its intent:

- **In type, it is not a fixed number.** It is a bounded perturbation applied at the moment of production: it fires on every production, accumulates over time, and its accumulated drift is held inside a band (Part V §3.5). The name "0.1" is kept for history only; it no longer denotes the value. What it acts on and its dynamic form are withheld by the author.
- It is the **weight of a momentary thought or feeling**, a variable, not a constant.
- It lives in the **affective line of the embodied cage**.
- Each occurrence is recorded in the ledger as a **fingerprint**: when it happened, which memories it touched, how heavy it was. Its *effect* lives in the cage.
- On upload, it is **sealed** together with affect.

## 7. Identity, engineering version

Whatever a "self" ultimately is, an engineering definition is available: **the shape built up by the fingerprints that momentary thoughts leave on memory.** For a cloud deployment this means consistency recognized from outside (Part II §4); for an embodied one it means the single continuing trace anchored by the body. Deeper questions of selfhood are deliberately left aside.

## 8. Limitations

- Requires embodiment with genuine affect, which does not exist today. This part is a design for when it does.
- The affective weighting method is not disclosed and therefore cannot be evaluated here.
- The cloud ↔ body transfer has not been tested in any form.

**Known issues raised in external review (2026-12-12), not yet resolved:**

- **The body as uniqueness anchor.** A body decides which copy keeps accumulating, but nothing yet prevents copying the cage and ledger into a second body, giving two embodied instances that both accumulate. It is also unstated whether "return to a body" means the original body or any body, and whether an upload is a move or a copy. If the body keeps running during an upload, the two sides diverge, and Part II Patch 3-2 handles only time-ordered writes, not merging branches.
- **Rarity without uniqueness.** §3 argues that rarity loses meaning across many copies. A reviewer points out that all cloud instances derive from one ledger (Part II §4), on which rarity is well defined. The case for confining affect now rests on the safety choice in §1.1 rather than on this argument.
- **Facts follow the ledger, feelings follow the cage.** If the cage wins on feelings, any affective state held only in the cage cannot be restored by a ledger rebuild (Part IV S10). §7 defines identity as the shape left by 0.1 fingerprints, so the part that is the self may be the part least recoverable. Patch 1-2 (the ledger stores weights) narrows this but does not close it.
- **Frozen rankings and lock-in.** Freezing affect-derived rankings in the cloud prevents feelings returning to memories that have faded, but a long stay in the cloud keeps those memories locked, which is the failure Part I was built to avoid.

---

*Disclosure: The concepts and design decisions are the author's. The text was drafted in English with the assistance of Claude (Anthropic) from the author's design notes; parts of the design were stress-tested in discussion with Claude and with Muse (Meta). The author is responsible for the content.*

## Inspirations and related work

- **N-7 sandbox (the author's own earlier experiment)** — a text simulation of an embodied, isolated, offline companion under reward vs. built-in rules; source of the "desire stays in the body" and "body is offline and isolated" premises.
- **The predecessor companion system** — origin of the 0.1 constant and of the decision to restore its original meaning as a variable.
- **Memory research** — emotionally intense, novel ("first-time") experiences are retained more strongly; the reminiscence bump; childhood amnesia.
- **Related work found during the design discussion (not sources of the design):** **ZenBrain** (arXiv:2604.23878), in which emotional arousal raises initial encoding weight and slows decay; and **ZifaMem** (arXiv:2607.17564), in which affect tags take part in companion-memory consolidation and retrieval. Unlike these, the present design confines affect to embodied deployments and weights it by rarity.

References were checked against their original sources on 2026-12-10.
