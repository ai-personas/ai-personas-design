# Design guide

[Home](../README.md) · [Start here](../START-HERE.md) · [User requirements](../USER-REQUIREMENTS.md)

**One coherent system, divided into five focused chapters.** The persona owns its decisions, collaborators, and development; the runtime provides a faithful, inspectable environment for those choices.

![Layered reading map guiding newcomers, implementers, and evaluators from entry guides through the five design chapters to contracts and status.](../assets/reading-map.svg)

*Start at the left on a first visit, or jump directly to the chapter owning your question.*

---

## Authoritative home for every subject

| Subject | Authoritative chapter |
|---|---|
| Identity, owned numerical model, initialization, appraisal, and behavioral influence | [Persona core](PERSONA-CORE.md) |
| Experience interpretation, parameter patches, comparisons, adoption, and live observation | [Continual development](CONTINUAL-DEVELOPMENT.md) |
| Supporting files, selective discovery, exact context supply, and shared skills | [Context and skills](CONTEXT-AND-SKILLS.md) |
| Voluntary invitations, commitments, peer coordination, relationships, and social life | [Collaboration](COLLABORATION.md) |
| Preserving needs, tool execution, checkpoints, delivery, unrestricted execution, and recovery | [Work and boundaries](WORK-AND-BOUNDARIES.md) |
| Observable records, atomic transitions, freshness fences, and failure recovery | [System contracts](../implementation/CONTRACTS.md) |
| Invariants (`I01`–`I21`) and implementation traceability (45 IDs) | [Implementation requirements](../implementation/REQUIREMENTS.md) |
| How claims are evaluated from real observations | [Evaluation](../evaluation/README.md) & [Acceptance](../evaluation/ACCEPTANCE.md) |

---

## Authority within the repository

1. **Human requirements (`USER-REQUIREMENTS.md`)** govern everything, with later clarifications superseding earlier conflicts.
2. **Normative design & contracts** (the five `design/` chapters and `implementation/CONTRACTS.md`) express those requirements as complementary views.
3. **Invariants & traceability (`I01`–`I21` and 45 IDs)** index operational obligations without overriding human requirements.
4. **Explanatory material** (examples, diagrams, worksheets, glossary, and research notes) helps readers understand the design; it never adds mandatory workflows or proves runtime conformance.

If two normative chapters conflict, fix the defect explicitly—never pick whichever reading is easier.

---

## The core architectural split

- **What the persona owns:** Choosing work approaches, tools, collaborators, context, stopping points, behavioral hypotheses, and literal parameter revisions to its own active numerical model.
- **What the host/runtime owns:** Recording exact facts and versions, computing deterministic forward arithmetic on the character network, enforcing atomic decision validity, running accepted operations, and keeping history and usage inspectable. The host never authors lessons, optimizes weights behind the scenes, assigns professions, or appoints a permanent manager.

---

## Normative rules vs. implementation choices

| Fixed by the design | Left to the implementation |
|---|---|
| Owner-bound numerical character per persona | Database engine or physical storage layout |
| Direct persona-authored literal parameter edits | Specific LLM provider or hosting stack |
| Selective lexical/regex context discovery | UI layout and visual presentation |
| Voluntary cooperation among general-purpose personas | Network width/topology beyond the baseline contract (when versioned explicitly) |
| Complete-response validation and honest outcomes | Programming language and process architecture |

The reviewed runtime's **18 contextual inputs and 12 inclinations** serve as a concrete baseline, not an exhaustive theory of human personality. Changing that feature interface requires an explicit versioned contract update—and no implementation may silently swap numerical models back to prompt fragments or hardcode specialist roles while claiming conformance.

---

## Keep depth proportionate

A brief reply needs no team, weight edit, formal agreement, or worksheet—only honest work, maintenance, next-context, and continuation dispositions. A complex project may involve tool installation, multi-persona negotiation, native editable artifacts, and sustained follow-through—all chosen by the personas, not forced by a fixed pipeline.

> **Reading status honestly:** *Designed* means specified here. *Mechanism observed* means an operation ran as inspected. *Useful maturation* requires later behavioral and outcome evidence. See [Implementation status](../implementation/STATUS.md) before making any deployment claim.
