# Contributing to the AI Personas design

[Home](README.md) · [Authority order](design/README.md#authority-within-the-repository) · [Design decisions](DESIGN-DECISIONS.md)

This repository is a standalone, code-free design reference. Every change should remain understandable on its own—without private conversations, local setup, or external attachments.

![Navigation map showing how entry guides, core design chapters, contracts, examples, and status connect under one authority order.](assets/reading-map.svg)

*Clear prose and matching diagrams explain the same rules; neither should smuggle in a hidden requirement.*

---

## 1. Protect the core product intent

- **Owned numerical character:** Each general-purpose persona owns a directly editable numerical character model that shapes decisions before actions—not role prompts, a fixed specialist roster, a permanent manager, or a mandatory fine-tuning service.
- **Keep concepts separate:** Distinguish numerical weights, situational appraisals, temporary affect, relationship notes, facts, skills, and commitments. Persona authorship does not turn a resource into character, and editing a weight does not prove improvement.
- **OCEAN & VAD are descriptive guides:** Use them to articulate starting tendencies and modeled affect—not as validated psychometric scores or claims of felt emotion.

## 2. Keep one authoritative home per topic

Follow the [Design guide](design/README.md) rather than duplicating rules across files:

- **Identity & model interface** → [Persona core](design/PERSONA-CORE.md)
- **Experience & numerical updates** → [Continual development](design/CONTINUAL-DEVELOPMENT.md)
- **Files, discovery & shared skills** → [Context and skills](design/CONTEXT-AND-SKILLS.md)
- **Invitations, groups & social life** → [Collaboration](design/COLLABORATION.md)
- **Fulfillment, tools & stopping** → [Work and boundaries](design/WORK-AND-BOUNDARIES.md)
- **Exact handoffs & recovery** → [System contracts](implementation/CONTRACTS.md)

When a rule changes, update all dependent tables, examples, acceptance notes, glossary entries, and diagrams together. Keep existing identifiers continuous when their subject continues; record changed meanings explicitly and never recycle retired IDs.

## 3. Keep the repository code-free

- **Include:** Plain-language rules, rationale, semantic record tables, failure/recovery paths, hypothetical examples, bounded research notes, and editable SVG diagrams.
- **Keep in the runtime repo:** Application code, CLI tutorials, pseudocode, config samples, JSON payloads, executable validation scripts, and branch patch plans.
- **No generated test suites:** Do not invent automated runtime tests just to check an evidence box. Documentation and visual checks verify publication quality only.
- **Artwork & math:** Keep SVGs as editable standalone files (no diagram-source code blocks in markdown). Include equations only when necessary, clearly defined in plain English.

## 4. Write clearly and design legible diagrams

- **Serve two readers:** Open every section with plain-language intent and concrete contrasts, then give the exact contract, edge cases, and evidence requirements for implementers. Avoid copy-pasting long boilerplate disclaimers on every page—link the authoritative home instead.
- **Diagrams must earn their space:** Every SVG should visually clarify *who chooses, what changes, what stays separate, or what happens on failure*. Use clean hierarchy, generous spacing, large legible text, labeled arrows, and color-independent cues—and always inspect the rendered output.

## 5. Review every consequential lifecycle path

Check initialization, appraisal, ordinary work, discovery, tool follow-up, communication, social activity, development, activation, rollback, repair, waiting, stopping, and restoration:

- Every ordinary response covers all five responsibilities (work, character maintenance, resource maintenance, next character state, next supporting context) plus continuation. Valid no-change and preservation remain allowed; omission, failure, and recovery never substitute for an authored decision.
- Model changes preserve ownership, numerical lineage, identity-wide cache invalidation, and fresh decision authority—without inventing past experience or replaying uncertain effects.
- Keep work proportionate: small tasks stay small, large tasks are not silently narrowed to advice, and personas drive ordinary diagnosis and repair themselves.
- Honor `UR-052`: no application quotas, safety/approval gates, hidden semantic selectors, forced edit cadences, or epistemic restrictions on exploratory inquiry—while preserving user controls, state integrity, and honest constraint reporting.

## 6. Cite honestly and verify before publishing

- Tie every factual claim to primary sources or exact Git revisions with explicit scope and limits. Papers on other systems motivate hypotheses; they never certify this architecture.
- Before claiming publication is clean, check all relative links, heading anchors, image paths, identifier coverage, and rendered SVGs.
- Never publish credentials, private live traces, session-only URLs, local database paths, or owner-only legal/licensing choices.
