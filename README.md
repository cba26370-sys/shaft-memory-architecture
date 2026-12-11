# Shaft Memory Architecture

A conceptual design for memory, per-user personalization and embodied identity in AI companions.
Author: cba26370-sys · First published: 2026-12-10

**Status:** Conceptual design only. Not implemented. Part V reports rule-level sandbox results only; no claims are made about real systems.

## Papers

1. [Part I — Shaft Memory](01_Shaft_Memory.md): a ledger-backed, frequency-tiered memory architecture for small local LLM companions.
2. [Part II — The Cage](02_The_Cage.md): per-user sandboxed personalization over a frozen base model; closed vs. open deployments.
3. [Part III — Embodiment, Affective Rarity and Identity](03_Embodiment_Affect_Identity.md): where feelings live, and what survives an upload.
4. [Part IV — The Affective Engine](04_Affective_Engine_Spec.md): behavioural specification, safety requirements, strengths and weaknesses. The mechanism itself is withheld by the author.
5. [Part V — The Ring Architecture](05_Ring_Architecture_Concept_Report.md): how memory, affect, body and trust close into one loop; where 0.1 sits; sandbox validation and reproduction by two AI testers from the author's full specification. Mechanisms withheld by the author.

Rule-level sandbox runs for Parts I–III are in [simulations/](simulations/).

**Revision 2026-12-12:** wording fixes across all parts, and known issues raised in an external review added to the limitations section of each part. None of the withheld mechanisms were added.

## Core ideas in one paragraph

A frozen base model is shared by everyone. Each user gets a cage, where their memories grow without polluting the base model; hard safety rules live in a separate space that cannot be opened from inside. An append-only ledger is the single source of truth, so a cage can be rebuilt, rolled back and moved. Cloud deployments have no affect and run on one mechanical memory line; identity there means many instances that are all consistently the same. Embodied deployments add affect, desire and uniqueness, anchored by the body — confined there by deliberate safety choice; memory weight there is set by the rarity of feeling. On upload, memories travel but feelings are sealed.

## License

No license is granted. All rights reserved by the author.
