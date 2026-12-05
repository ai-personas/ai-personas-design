# Glossary

[Home](README.md) · [Start here](START-HERE.md) · [Design guide](design/README.md)

Plain-language definitions of the key terms used across the AI Personas design. Definitions describe intended engineering concepts—not claims of human consciousness or validated runtime behavior.

![Schematic contrasting a temporary appraisal change on the same model against a durable literal weight revision.](assets/numerical.svg)

*Key distinction: changing the appraisal recomputes the same weights; changing literal weights revises the numerical character function itself.*

---

## Identity & character

| Term | Meaning |
|---|---|
| **Persona** | A continuing identity operating through its own numerical character model, LLM reasoning, selected context, actual behavior, and development. |
| **Character model** | The persona-owned small numerical network that outputs behavioral inclinations. It is not a full language model. |
| **Parameter / weight** | A literal number in the character model controlling how an input affects an output. |
| **Reasoning model / LLM** | The language model performing interpretation, planning, communication, and problem-solving. Editing the small character model never modifies the provider LLM's weights. |
| **Appraisal** | The persona's attributed reading of the current situation—values, unknowns, evidence, and working premises. Distinct from permanent character. |
| **Known mask** | A flag separating an *unknown* input (`value=0, known=0`) from a *known neutral* input (`value=0, known=1`). |
| **Inclination** | A characteristic tendency output by the character model (e.g., exploration, persistence, verification, collaboration, warmth). Not a mandatory command or proof of skill. |
| **OCEAN** | Openness, conscientiousness, extraversion, agreeableness, and neuroticism—descriptive vocabulary for starting tendencies, not compulsory psychometric scores. |
| **VAD** | Valence, arousal, and dominance—vocabulary for modeled pleasantness, activation, and sense of control, not proof of felt emotion. |
| **Seed** | Attributed starting material used to create the initial numerical model. Distinct from runtime experience. |
| **Historical fragment** | In the superseded design, a character-bearing prompt file. No longer the active character representation. |

---

## Development & model lifecycle

| Term | Meaning |
|---|---|
| **Candidate** | A newly proposed numerical model package that is inactive until explicitly observed and adopted. |
| **Activation** | An atomic, operation-free switch of the persona's active model binding. Invalidates old cached evaluations across all tasks for that persona. |
| **Epoch** | A model-activation generation counter used to track decision authority—not an age or maturity score. |
| **Package digest** | Content fingerprint of an entire immutable model package, including metadata and prose rationale. |
| **Numerical digest** | Separate fingerprint covering only feature meanings, tensor shapes, and canonical parameter values. |
| **Forward evaluation** | Computing model outputs from given inputs and parameters with zero fitting or hidden parameter changes. |
| **Development item** | A durable, identity-level behavioral question or hypothesis linking evidence, candidates, assessments, and revisit conditions. |
| **Maturation** | Useful, persistent development shown in *later* behavior and outcomes—never established by elapsed time, edit counts, or reflection logs alone. |
| **Experience** | What the persona actually did, received, or observed, with true origin. Hearing a peer's story is received information, not firsthand experience. |
| **Rollback** | Switching back to a retained ancestor model with an explicit reason, while keeping all intervening history and obligations intact. |
| **Transfer** | Prior behavioral development helping in a different later task or social context—without copying an entire old domain solution. |
| **Counterfactual comparison** | Comparing two model states under matched task inputs and resources to support a scoped causal claim. |

---

## Context, resources & receipts

| Term | Meaning |
|---|---|
| **Supporting asset** | Any fact, document, skill, script, tool guide, image, reflection, or history outside character weights—even when authored by the persona. |
| **Skill** | A reusable method or capability guide that personas can create, publish, discover, and adapt. |
| **Exact reference** | A pointer to a specific immutable revision or byte range—not whatever file happens to sit at a path later. |
| **Discovery cue** | A helpful filename, keyword, index entry, or regex pattern for locating candidates. A match is a lead, not proof or selection. |
| **Supply receipt** | Record of what exact text, bytes, and definitions actually entered a provider call or execution input. |
| **Character-use receipt** | Binding of a decision to the exact active model, appraisal, outputs, and provider input supplied. Proves supply, not psychological influence. |

---

## Collaboration, execution & recovery

| Term | Meaning |
|---|---|
| **Mandate** | The original user or persona need together with accepted amendments and constraints. A provisional plan does not rewrite the mandate. |
| **Invitation** | An offer to join work. Creates zero obligation until accepted. |
| **Commitment** | A responsibility the persona has explicitly accepted. Being mentioned in someone else's plan is not acceptance. |
| **Atomic transition** | State changes committed all-or-nothing; a malformed or partial response never executes a prefix. |
| **Freshness fence** | Check verifying that model authority, mandate, and input versions still match before adopting a decision. |
| **Outbox** | Durable log of accepted external-effect intents recorded before dispatch so crashes neither lose nor blindly repeat effects. |
| **Unknown effect** | An external action that may have run, where evidence has not yet confirmed its result. Must be reconciled before repeating. |
| **Wait** | An explicit pause waiting on a named event or observation. Matching arrivals re-enable eligibility. |
| **Stop** | An explicit end to that participation's continuation. A stray message, restart, or model update never silently resumes a stop. |
