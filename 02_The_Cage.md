# Part II — The Cage: Per-User Sandboxed Personalization over a Frozen Base Model

**Author:** cba26370-sys
**Date:** 2026-12-10
**Status:** Conceptual architecture. Not implemented. No empirical results are claimed.
**Revised:** 2026-12-12 (two locks scoped to the cloud; ledger made authoritative in every deployment; uniqueness by move; known issues in §9)
**Series:** Part II of V (I: Memory · II: The Cage · III: Embodiment, Affective Rarity and Identity · IV: Affective Engine · V: Ring Architecture)

---

## Abstract

The Cage is an architecture for giving every user a personal, growing AI without letting any user corrupt the shared model. It has three layers: a **frozen base model** shared by everyone; a **cage** per user — a sandboxed personalization layer where that user's memories and internalized knowledge live; and an **independent guardrail space**, outside both, whose rules cannot be pried open from inside a cage. An **append-only ledger** (Part I) is the single source of truth for each cage, so a cage can be rebuilt, rolled back, migrated to a new base-model version, or moved between deployments. The same skeleton is used for closed (cloud) and open (local) models, but the two differ in how identity is held: open/embodied deployments rely on **uniqueness** (only one instance runs), while closed deployments invert this into **multiplicity with consistency** (many instances, each recognizably the same). Three holes found in external review are patched.

---

## 1. Layers

| Layer | Role | Who can change it |
|---|---|---|
| Base model | Shared language and general capability. Frozen. | Only the provider, via its own training pipeline |
| Cage | One per user. Memories, links, internalized personalization. Free inside; isolated outside. | Only through the user's ledger |
| Guardrail space | A small set of hard rules (e.g. child safety, weapons, non-consensual sexual imagery of real people). Violations and extraction attempts are adjudicated by the provider. | Nobody from inside a cage |

The cage's **position** is fixed (it always sits between the base model and the user). Its **size and shape** are flexible and are adjusted when the base model changes version ("cage dynamics"). How size and shape are defined and measured is not yet specified.

### 1.1 Two locks

A cage held in the cloud has two keys: **one held by the provider, one by the user.**

- The user can delete their own cage. Because the cage is a view derived from the ledger, deleting it means deleting the cage together with its ledger — removing the whole record, not editing entries in it. Legal retention duties are left to providers.
- What is internalized inside a cage is the user's own matter. The provider does not inspect cage contents in normal operation.
- In case of a serious violation, the provider may revoke the user's key and, where the law requires it, hand the relevant records to courts or police. Revoking a key is itself recorded in the ledger.

**Scope.** The two locks apply to cages held in the cloud. An embodied deployment is offline and isolated (Part III), so the provider's key does not reach it; there the cage is in the user's custody alone. When an embodied cage is uploaded, it re-enters the provider's key and first passes the observation period (§6.1).

The guardrail space is separate from both keys: neither the user nor anything inside the cage can open it.

## 2. Pollution vs. reflow

The cage forbids **pollution**: content from one cage flowing directly and immediately into the base model, where one user could bend it for everyone.

It does not forbid **reflow**: the provider collecting user data (under its data policy), filtering and cleaning it, and training the next base-model version through its own pipeline. Most providers already do this. The cage keeps isolation; reflow keeps the base model improving; the provider's filtering stands between them.

Existing products already contain fragments of a cage: accounts, per-user memory features, external safety filters, and data-reflow pipelines. What they lack is treating these as one structure whose contents can *grow* (beyond text notes injected into context), be *rebuilt* from a ledger, and *move*.

## 3. The ledger as foundation

Each user has exactly one ledger (Part I §4): append-only, recording before / after / reason / trigger for every change. The cage is a derived view of it. This single property gives:

- **Rollback** — rebuild from an earlier point.
- **Rebuild** — reconstruct a damaged cage.
- **Migration** — reconstruct the cage on a new base model.
- **Portability** — the same ledger format works across closed, local and embodied deployments (Part III).

Backups therefore need only the cage/ledger, never the base model.

## 4. Closed (cloud) deployments: multiplicity and consistency

A closed model necessarily runs as many simultaneous instances. Uniqueness cannot be held by "only one copy exists". The requirement is inverted:

> **Not "only one", but "every one is the same one."**

Identity is judged from the outside: whichever instance responds, the user recognizes it as the same companion. Consistency is guaranteed because every instance derives its cage from the same single ledger.

Cloud deployments carry no affect (Part III), so memory runs on a single, purely mechanical line (days, counts, corrections, fading — Part I).

### 4.1 Cage vs. ledger conflicts (cloud)
Since everything in a cloud cage is derived from the ledger, a disagreement means **the cage is wrong. The ledger always wins.**

To avoid re-reading the ledger on every turn (the "elderly person checking their notebook" problem), the ledger is consulted only in three cases:

1. **Staleness flag.** When a new ledger entry changes something already internalized, the corresponding cage item is flagged *stale*. While flagged, that topic is answered from the ledger; the cage is corrected at the next maintenance or retraining, and the flag removed.
2. **Fixed facts that affect the next reply** (birthday, name) are checked against the ledger before use.
3. **Random audits** during the maintenance window compare a few cage items with the ledger; mismatches are flagged stale.

## 5. Open (local) deployments: uniqueness

For open models running locally, the base model is frozen and may only be *moved*, never duplicated into simultaneous operation: **only one instance runs at a time.** Uniqueness is held directly.

In practice, however, a downloaded model is just a file and can be copied without limit; "only one runs" cannot be enforced by rule alone. Part III holds uniqueness in two layers: transfers between cloud and body are **moves, not copies**, and a forced copy **diverges** from the moment it starts running, because the 0.1 accumulates (Part III §3). A downloaded model without a body uses the cloud rule set: one mechanical line.

## 6. Three deployment classes

| | Embodied | Cloud (closed) | Downloaded (local, no body) |
|---|---|---|---|
| Affect | Yes (two lines) | No (one line) | No (one line) |
| Identity | Uniqueness: one running instance per ledger; transfers are moves | Multiplicity with consistency | Same as cloud |
| Conflict rule | Ledger always wins (affect weights are ledger entries) | Ledger always wins | Ledger always wins |

**Contents are separated; formats are shared.** All three use the same ledger format, write-back rules, cage structure, internalization gates and guardrail space — like sockets of one standard: anything plugs in, but each socket decides how much power it delivers.

### 6.1 Migration rules
- **Transfers are moves, not copies.** A cage is unplugged from one side before it is installed on the other; it never runs in two places at once.
- **Embodied → cloud:** memories travel; embodied affect is **sealed** (not deleted); desire stays in the body and cannot be uploaded (Part III).
- **Cloud → embodied:** a returning cage passes an **observation period** before full re-integration. Its length and pass criteria are not yet specified.

## 7. Patch for Hole 3 (from external review)

**Hole 3: base-model upgrades and many concurrent instances.** When the cage must change shape, are old summaries and internalized weights still usable? With many instances writing, whose ledger is true, and in what order?

- **Patch 3-1 (upgrades).** Summaries are text and remain valid. Internalized weights are bound to the old base model and are **retrained from the ledger** on the new one. This is exactly why the ledger, not the weights, is the source of truth.
- **Patch 3-2 (concurrent writes).** One user has one ledger; all writes are serialized by time. If two writes truly collide on the same item with conflicting content, the item is marked *pending confirmation* and the user is asked once (Part I §3.3).

## 8. Cost and difficulty

Storage and locking are cheap; per-user adapters served at scale already exist as a technique. The hard part is not money but engineering: connecting ledger, weighting, consolidation, internalization and rebuild into one coherent path — which is the memory work of Part I.

## 9. Limitations and open questions

- **The core experiment is undone:** can the ledger alone rebuild *the same* cage? "Same" must be defined in advance — bit-identical state, behavioural equivalence within tolerance, or subjective recognition. Only the first two are testable; the third belongs to philosophy.
- Guardrail adjudication, verification flows and legal operation are left to providers.
- **Resolved after external review (2026-12-12): the ledger is authoritative in every deployment.** An earlier draft let the cage win on feelings in embodied deployments. That rule is withdrawn. The cage is only a derived view (a note stuck on top of the ledger); removing it loses nothing, and every base-model update rebuilds it anyway. Affect weights, and the fact that they are sealed, are ledger entries (Part I Patch 1-1 and 1-2).

---

*Disclosure: The concepts and design decisions are the author's. The text was drafted in English with the assistance of Claude (Anthropic) from the author's design notes; parts of the design were stress-tested in discussion with Claude and with Muse (Meta). The author is responsible for the content.*

## Inspirations and related work

- **Existing provider practice** — user accounts, per-user memory features (e.g. Claude's and ChatGPT's memory), safety filters running outside the model, and training on user data under provider policy are the fragments the cage assembles into one structure.
- **Event sourcing** (Fowler, M., 2005, martinfowler.com) — the append-only ledger and rebuild/rollback pattern.
- **LoRA** (Hu et al., 2021) and multi-adapter serving — per-user adapters as the physical form of a cage's internalized layer.
- **GAAMA** (arXiv:2603.27910, 2026 preprint) — keeping raw conversation verbatim beneath an association layer, parallel to "ledger below, cage above". Found during the design discussion, not a source of the design.

References were checked against their original sources on 2026-12-10.
