# Visual guide: the architecture in 15 diagrams

[Home](README.md) · [Start here](START-HERE.md) · [Design guide](design/README.md)

Every core idea in AI Personas has a dedicated, editable SVG diagram below and an authoritative prose chapter linked beside it. Each figure is a conceptual architecture diagram—not a fixed task workflow, UI screenshot, or proof of live runtime behavior.

## Color & symbol legend

Meaning is always carried by labels and structure—never by color alone:

| Tone | Domain meaning |
|---|---|
| **Indigo / Violet** | Owned numerical character, parameters, and identity |
| **Cobalt Blue** | Reasoning LLM, decisions, work, and execution |
| **Emerald / Teal** | Experience, appraisals, social interaction, and learning |
| **Warm Amber** | Evidence, validation gates, contracts, and adoption checks |
| **Cool Slate** | Supporting files, skills, shared infrastructure, and history |
| **Rose / Crimson** | Failures, conflicts, stops, rollbacks, and explicit barriers |

---

## 1. The whole loop

[![Dual-loop architecture showing ordinary work and social activity connected to persona-authored numerical character revision, with supporting resources kept separate.](assets/overview.svg)](assets/overview.svg)

Character shapes ordinary work and interaction; interpreted experience can justify revising the persona's own numerical parameters; later life tests whether the revision helped. → [README](README.md)

---

## 2. One character model per persona

[![Three isolated persona swimlanes owning private numerical models, histories, and decisions above a shared reasoning LLM and shared skill library.](assets/identity.svg)](assets/identity.svg)

Personas can share an LLM provider and shared skills without sharing character weights, identity, or commitments. → [Persona core](design/PERSONA-CORE.md)

---

## 3. A truthful beginning

[![Two-phase initialization timeline from attributed OCEAN/VAD seed through candidate creation and coherent adoption into continuing life.](assets/birth.svg)](assets/birth.svg)

Task and peer content stay out of initialization. Once the starting numerical model is observed and adopted, future development evolves that model rather than replaying the seed. → [Persona core](design/PERSONA-CORE.md#2-a-truthful-beginning)

---

## 4. Inside the numerical model

[![Schematic of the 18-input, 12-output character network contrasting a temporary appraisal shift against a durable literal weight revision.](assets/numerical.svg)](assets/numerical.svg)

Changing the situational appraisal recomputes the *same* weights. Durable development changes the literal weights and requires separate numerical, functional, and behavioral evidence. → [Persona core](design/PERSONA-CORE.md#3-inside-the-small-numerical-character-model) · [Continual development](design/CONTINUAL-DEVELOPMENT.md)

---

## 5. Anatomy of an ordinary decision

[![Pipeline from bound character, work state, and selected support through LLM reasoning into five explicit responsibilities and atomic validation.](assets/decision-cycle.svg)](assets/decision-cycle.svg)

Every accepted persona call covers work, character maintenance, resource maintenance, next character state, next context, and continuation—validated as a complete unit before dispatch. → [System contracts](implementation/CONTRACTS.md)

---

## 6. From experience to lasting development

[![Continual development lifecycle from real experience and causal interpretation through no-change/deferral exits, literal patching, matched comparison, activation, and live observation.](assets/development.svg)](assets/development.svg)

No-change and concrete deferral are first-class outcomes. Adoption starts live observation—it never certifies improvement on its own. → [Continual development](design/CONTINUAL-DEVELOPMENT.md)

---

## 7. Selective context without catalogue dumping

[![Two-zone architectural boundary keeping the bulk file, tool, skill, and history catalogue outside the provider request while persona-chosen searches and exact references cross selectively.](assets/context.svg)](assets/context.svg)

The bulk tool, skill, and archive catalogue stays in host storage. The persona searches selectively or reads known exact references, and a supply receipt records what actually reached the model. → [Context and skills](design/CONTEXT-AND-SKILLS.md)

---

## 8. Voluntary, flexible collaboration

[![Spatial collaboration diagram showing three personas voluntarily coordinating on a shared need while seven other available personas remain uninvolved.](assets/collaboration.svg)](assets/collaboration.svg)

Available personas are not automatically participants. Invitations, acceptance, personal exploration, and milestone integration stay distinct—with no permanent manager or forced team size. → [Collaboration](design/COLLABORATION.md)

---

## 9. Work fulfillment, checkpoints, and stopping

[![Judgment flow from original need and artifact inspection into character-shaped choices: iterate past a partial checkpoint, wait on a dependency, deliver an exact assembly, or stop honestly.](assets/completion.svg)](assets/completion.svg)

Finishing a subtask or hitting an early obstacle is a checkpoint, not a default stopping boundary. Delivery freezes exact versions and states remaining gaps honestly. → [Work and boundaries](design/WORK-AND-BOUNDARIES.md)

---

## 10. Transactional execution and honest recovery

[![State transition diagram from freshness-checked decision through atomic commit and single dispatch to confirmed results, pre-dispatch failures, or post-dispatch reconciliation.](assets/recovery.svg)](assets/recovery.svg)

Commit intent before dispatch. Confirmed outcomes become observations; uncertain post-dispatch effects require destination reconciliation rather than blind replay. → [System contracts](implementation/CONTRACTS.md)

---

## 11. Six levels of maturation evidence

[![Ascending six-rung evidence staircase from changed parameter values through functional diff, actual supply, changed behavior, useful outcome, and cross-context transfer.](assets/evidence.svg)](assets/evidence.svg)

Each rung requires its own evidence. Editing a number does not prove functional change; supply does not prove influence; changed behavior does not prove benefit. → [Evaluation](evaluation/README.md) · [Status](implementation/STATUS.md)

---

## 12. Transfer between work and social life

[![Bridge diagram connecting Work and Social arenas via owned conditional parameters at top and reusable supporting skills at bottom.](assets/transfer.svg)](assets/transfer.svg)

A conditional behavioral refinement can transfer across work and social settings while reusable tools and skills travel on a separate supporting lane. → [Worked examples](examples/WORKED-EXAMPLES.md)

---

## 13. Evolution and migration without invented history

[![Migration boundary moving legacy fragment personas and existing numerical personas to the current target while preserving history and blocking fabricated maturity.](assets/migration.svg)](assets/migration.svg)

Upgrading representations preserves identity, original history, open duties, and stops—without retroactively inventing past learning or silently reviving stopped work. → [Implementation guide](implementation/README.md) · [Deployment decisions](implementation/DEPLOYMENT-DECISIONS.md)

---

## 14. Authority versus evidence

[![Four-pillar architecture separating Human Requirements, Design & Contracts, Code & Research, and Live Observations, with an explicit barrier blocking shortcut claims.](assets/sources.svg)](assets/sources.svg)

Human intent governs the design; contracts specify mechanisms; code and papers explain scope—only live observations establish behavioral results. → [Sources](sources/README.md) · [Traceability](implementation/REQUIREMENTS.md)

---

## 15. Repository reading map

[![Layered navigation map guiding newcomers, builders, and evaluators from entry guides through the five core design chapters to contracts, examples, and status.](assets/reading-map.svg)](assets/reading-map.svg)

Start with the plain-language overview, dive into the specific chapter you need, and follow links down to exact contracts and evidence criteria. → [Design guide](design/README.md)

---

## Artwork history

These 15 vector diagrams are editable, repository-native SVGs with embedded titles and descriptions. Older fragment-era artwork and earlier requirement images remain preserved at the [pinned predecessor asset tree](https://github.com/ai-personas/ai-personas-design/tree/60fc268eea909ea2cfc4e91cf180c0020bde6ef1/assets). Visual review confirms diagram clarity only; see [Implementation status](implementation/STATUS.md) for runtime evidence.
