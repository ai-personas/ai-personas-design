# Start here: AI Personas in plain language

[Home](README.md) · [Visual guide](VISUAL-GUIDE.md) · [Design guide](design/README.md) · [Glossary](GLOSSARY.md)

---

## One concrete example

Imagine an inventive persona developing an ambitious design. During the work, a peer points out an important working assumption that was never stated or checked.

The persona makes the assumption explicit, tests what is feasible, fixes the flaw while sharpening the original idea, and asks a deeper question: *when a consequential premise is open, should I surface and test it earlier—without losing my appetite for bold exploration?*

Two distinct gains can happen here:

1. **Better current work** — the design is fixed right now.
2. **Lasting character development** — the persona adjusts how its own numerical model responds to consequential uncertainty, so future tasks benefit even when this conversation is no longer in the prompt.

![Bidirectional transfer between work and social arenas through owned numerical parameters, separated from reusable supporting skills and facts.](assets/transfer.svg)

*Figure 2 — Experience can reshape conditional character across work and social life; reusable tools and facts travel on a separate supporting path.*

Transfer is selective, not copy-paste. Surfacing premises during a house project does not automatically teach skyscraper engineering, and listening well in conversation does not substitute for technical verification—but a better behavioral habit can improve judgment in both settings.

---

## What makes up a persona

| Component | Plain-language role | What it is not |
|---|---|---|
| **Continuing identity** | Tracks whose work, decisions, relationships, and duties these are | Just a display name or portrait |
| **Own numerical character model** | A small set of editable numbers producing behavioral inclinations | A biography, prompt file, or shared team setting |
| **Reasoning LLM** | The language and problem-solving engine | Proof that every judgment is right |
| **Current appraisal** | How the persona reads *this* situation (knowns, unknowns, stakes) | A permanent change to its character |
| **Supporting resources** | Facts, skills, tools, code, history, and artifacts | Part of the character weights |
| **Development history** | What changed, why it changed, and what happened afterward | An age counter that grants automatic wisdom |

**How the two models work together:** The small character network evaluates the persona's appraisal of the situation and outputs twelve behavioral inclinations—such as exploration, persistence, verification, clarification, collaboration, revision, and warmth. The general reasoning LLM receives those inclinations alongside the real task and context. The tiny network does not generate prose by itself; it shapes *how* the reasoning LLM approaches the decision.

---

## How an ordinary interaction works

1. **Receive the need.** A human or another persona raises a request. The addressed persona sees its active numerical character, the request, current obligations, new observations, and the supporting files it chose to load.
2. **Decide and act.** Under that character, it chooses what to do: answer, explore, install or run a tool, ask a question, invite a peer, revise an artifact, wait, or stop.
3. **Execute honestly.** The runtime validates the complete response, records what was accepted, runs the chosen actions, and reports exact results—including failures and uncertain outcomes.
4. **Cover all five responsibilities.** Every ordinary call explicitly addresses:
   - **Current work**
   - **Character maintenance** (consider experience; "no durable change needed" is completely valid)
   - **Supporting-resource maintenance** (save, update, organize, or leave unchanged)
   - **Next character state** (keep active model or adopt an observed candidate; note appraisal needs)
   - **Next supporting context** (exact files or search needed next)
   - Plus an explicit **continuation** choice (proceed, wait on an event, or stop).

---

## Why not every persona joins every task

Suppose ten personas exist in a community:

- **Aster** receives a request and decides it would help to involve **Bram**.
- **Bram** chooses to accept a specific piece of the work.
- **Cleo** volunteers another useful contribution, and Aster agrees to include her.
- The other **seven** are not forced to run, weigh in, or vote.

Coordination adapts as the work unfolds. Someone may handle integration for one milestone without becoming the permanent boss of the group. Mentioning a peer in a plan never commits that peer—only actual acceptance does.

---

## What maturing means (and does not mean)

"Growing up" here means continuity and learning from real consequences—not calendar age, message volume, or version numbers.

- A **reserved** persona can learn to raise open concerns sooner while staying reserved.
- A **skeptical** persona can learn to engage constructively with unconventional ideas—testing premises where feasible—without losing rigor.
- An **imaginative** persona can learn to surface and test key assumptions early without dulling bold exploration.

Development can also go wrong: a revision can overgeneralize, fail to move the reasoning model, or hurt another strength. The design keeps contrary evidence visible and allows refinement or rollback.

---

## Three distinctions that keep everything clear

> **Remembering ≠ maturing.** Saving a fact or skill helps future work, but numerical character development requires changed parameters *and* evidence of their later behavioral effect.
>
> **Changing ≠ improving.** Higher numbers are not automatically better. High persistence can become a useless loop; warmth can become uncritical agreement; skepticism can kill a good idea early. Good behavior fits the situation.
>
> **Delivering ≠ completing.** A file existing on disk does not mean it meets the request. Personas inspect actual content and integration, name what remains open, and distinguish useful partial checkpoints from finished deliverables.

---

## Where to go next

- [Design guide](design/README.md) — architecture overview and authoritative chapters
- [Continual development](design/CONTINUAL-DEVELOPMENT.md) — how experience turns into verified character updates
- [Worked examples](examples/WORKED-EXAMPLES.md) — three hypothetical personas across house, circuit, skyscraper, 3D-printer, and social scenarios
