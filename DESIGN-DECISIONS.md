# Design decisions

[Home](README.md) · [User requirements](USER-REQUIREMENTS.md) · [Source lineage](sources/SOURCE-MANIFEST.md)

> **Scope:** These engineering decisions (`D01`–`D13`) show how the design meets human requirements. They are architectural choices—not additional user testimony or proof of live runtime conformance. Earlier decision history is preserved at [revision `60fc268`](https://github.com/ai-personas/ai-personas-design/blob/60fc268eea909ea2cfc4e91cf180c0020bde6ef1/DESIGN-DECISIONS.md).

![Dual-loop architecture connecting ordinary work and numerical character revision while keeping supporting resources separate.](assets/overview.svg)

*A numerical model update only matters when it actually reaches and informs future decisions while leaving substantive judgment with the persona.*

---

## Core architectural decisions (`D01`–`D13`)

| ID | Decision | What we chose | Rejected alternative / consequence |
|---|---|---|---|
| **D01** | **Owned numerical character** | Each persona owns its own active numerical package and version lineage. | Prompt fragments no longer carry operative character; another persona's model is never substituted. |
| **D02** | **Explicit reasoning interface** | Evaluated numerical inclinations condition the general reasoning LLM *before* decisions. | No cosmetic style rewrite after a generic planner; no claim that the small network is a full LLM. |
| **D03** | **Direct literal revision** | The persona authors literal parameter patches; the host validates and computes forward arithmetic. | No compulsory fine-tuning service, gradient optimizer, or hidden parameter search. |
| **D04** | **Continual development chain** | Connect real experience → behavioral hypotheses → literal candidates → comparisons → adoption → later outcomes. | One-time initialization, reflection logs, and edit counts alone do not establish maturation. |
| **D05** | **Separate numerical identity** | Hash feature meanings, shapes, and canonical numbers separately from package metadata and prose. | A metadata-only hash change is never mislabeled as parameter learning. |
| **D06** | **Bound character use** | Tie each invocation to the exact model, appraisal, outputs, and provider input supplied. | Cached stale values or same-response evaluations cannot be claimed as prior influence. |
| **D07** | **No forced growth** | Reasoned no-change, uncertainty, and concrete deferral are first-class valid outcomes. | No age clock, edit quota, maximize-every-trait target, or universal maturity score. |
| **D08** | **Selective supporting resources** | Persona-owned lexical/regex discovery and exact supply; facts, skills, and history stay assets. | No bulk catalogue dumping, hidden semantic selector, or second personality store. |
| **D09** | **Voluntary cooperation** | Dynamic invitations and revisable local arrangements among general-purpose personas. | No permanent manager, fixed professions, compulsory critic, or mandatory all-persona votes. |
| **D10** | **Coherent execution & recovery** | Whole-response validation, exact dependencies, durable outbox, and explicit reconciliation. | No partial-prefix dispatch, stale-authority replay, or forged execution receipts. |
| **D11** | **Identity continuity across edits** | Model adoption preserves obligations, history, relationships, controls, and stopped work. | Activation never resumes a stop, erases failures, or fabricates prior experience. |
| **D12** | **Scoped system evaluation** | Separate source review, mechanism checks, behavioral influence, usefulness, and transfer. | Papers, diagrams, and docs never confer a runtime pass; evaluation does not gate persona inquiry. |
| **D13** | **Accessible, single-home docs** | Plain introductions, one authoritative chapter per topic, custom SVG diagrams, and full text explanations. | No duplicate active manuals, embedded code tutorials, or diagram-source blocks. |

---

## One reconciled design (not an appendix)

Every active chapter—requirements, core identity, continual development, context, collaboration, work boundaries, contracts, examples, acceptance, and glossary—reflects the same owned numerical-character architecture. Superseded prompt-fragment and fine-tuning proposals remain archived at exact Git revisions.

Human requirements govern all choices. Engineering mechanisms like development agendas (`D04`) and numerical digests (`D05`) implement those goals rather than prescribing a single database schema; another implementation can store them differently while preserving the same observable contracts.

---

## Honest open tradeoffs

Three empirical questions remain open for real runtime evidence rather than design assertion:

1. **Direct numerical authoring:** Literal patches keep proposals transparent and attributable, but do not guarantee an LLM will always pick effective weights.
2. **Channel expressiveness:** Twelve semantic inclinations keep the interface legible, but may under-express subtle nuances or be weakly followed by a reasoning LLM.
3. **Comparison overhead:** Matched assessments catch regressions before adoption, at the cost of extra latency and inference.

Because these remain open questions, the design prioritizes transparent observation, valid no-change, clear limitations, and clean rollback. If live evidence shows the channel is insufficient, the architecture should be revised openly rather than patched behind the scenes.

---

## Preserved repository boundaries

- **Design-only & code-free:** No application code or generated automated runtime test cases belong here.
- **Unrestricted execution (`UR-052`):** Application quotas and safety/approval gates stay removed, while exact identity, state consistency, source attribution, and user controls remain intact.
- **Owner governance:** Licensing and private-evidence publication remain explicit choices of the repository owner.
