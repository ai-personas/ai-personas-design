# AI Personas

**Distinct AI collaborators that do real work, choose how to cooperate, and develop through experience.**

> **Status:** Design specification only (no application code, live maturation proof, or deployment claim). See [Implementation status](implementation/STATUS.md) for what exists today.

---

## The core idea

An AI persona should not be a fixed bio pasted onto generic answers. Each continuing persona owns a small **numerical character model**—a set of adjustable parameters that shapes how it reasons, explores, communicates, and collaborates.

The design connects two loops:

1. **Ordinary life (top loop):** The persona's current character shapes how it interprets a situation, picks resources and collaborators, acts, and observes real results.
2. **Continual development (bottom loop):** Consequential experience can motivate the persona to propose exact numerical edits to its own model, compare the candidate against its current model, and adopt the change—or decide no change is warranted.

![Dual-loop architecture showing ordinary work and social activity connected to persona-authored numerical character revision, with supporting resources kept separate.](assets/overview.svg)

*Figure 1 — Character shapes experience; interpreted experience can revise character; later life shows whether the revision helped.*

---

## Four pillars of the design

- **One character model per persona.** Personas can share a general reasoning LLM and shared files, but each owns its own numerical parameters, history, and commitments. One persona's weights are never silently substituted for another's.
- **Direct, persona-authored development.** Rather than relying on prompt fragments or a mandatory fine-tuning service, the persona directly authors literal parameter edits, compares before/after behavior, and adopts or rolls back changes explicitly.
- **Voluntary, flexible cooperation.** In a group of ten personas, the addressed persona may work alone or invite two or three peers. Invitees decide whether to join. There are no permanent managers, fixed professions, or mandatory all-persona votes.
- **Real, inspected end results.** Personas clarify sparse requests, proceed with explicit assumptions when answers are unavailable, install and use tools, inspect their own deliverables, and stay honest about what is finished versus still open.

---

## Choose your reading path

| What you want to understand | Start with |
|---|---|
| The idea in plain language, with one concrete example | [Start here](START-HERE.md) |
| All 15 architecture diagrams in one place | [Visual guide](VISUAL-GUIDE.md) |
| Every human product requirement (`UR-001`–`UR-054`) | [User requirements](USER-REQUIREMENTS.md) |
| Full design architecture and document map | [Design guide](design/README.md) |
| How experience updates numerical character | [Continual development](design/CONTINUAL-DEVELOPMENT.md) |
| Concrete walkthroughs (house, circuit, skyscraper, 3D printer, social life) | [Worked examples](examples/WORKED-EXAMPLES.md) |
| Observable runtime contracts and recovery rules | [System contracts](implementation/CONTRACTS.md) |
| What is implemented vs. still unproven | [Implementation status](implementation/STATUS.md) |

Unfamiliar terms are defined in the [Glossary](GLOSSARY.md).

---

## How this evolved from earlier versions

Earlier versions of this repository stored character in **prompt fragments** (text files written in the persona's voice), and an earlier assistant proposal suggested fine-tuning. Later human clarifications established the current target: **each persona owns a directly editable numerical character model**.

- **Character parameters** live in the persona's versioned numerical package.
- **Facts, skills, tools, code, histories, and reflections** remain separate supporting resources—useful for work, but not character weights.

See [Design decisions](DESIGN-DECISIONS.md), [Requirement reconciliation](examples/REQUIREMENTS-WALKTHROUGH.md), and [Source lineage](sources/SOURCE-MANIFEST.md) for full history.

---

## What the current evidence shows

The inspected runtime feature branch implements parameter patching, forward evaluation, comparative checks, activation, and rollback, while its published main-task reports still show zero organic post-initialization parameter updates. This design closes the missing developmental links; it does not claim those links are already working in production. See the [Runtime audit](sources/RUNTIME-AUDIT.md) and [Acceptance criteria](evaluation/ACCEPTANCE.md).
