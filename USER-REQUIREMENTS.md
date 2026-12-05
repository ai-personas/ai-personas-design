# Consolidated user requirements

[Home](README.md) · [Start here](START-HERE.md) · [Requirement coverage map](examples/REQUIREMENTS-WALKTHROUGH.md)

This file consolidates all **46 active human-user requirements** (`UR-001`–`UR-054`, excluding 8 retired IDs). Later human clarifications govern earlier wording—in particular:

- **Owned numerical character:** Each persona owns a small, directly editable numerical character model. Operative character-bearing prompt fragments and mandatory fine-tuning services are superseded.
- **Unrestricted execution (`UR-052`):** Application quotas, permission gates, safety envelopes, and epistemic restrictions on exploration are removed while keeping accurate records and user controls.
- **Persona autonomy (`UR-050`):** Personas choose approaches, tools, and collaborators rather than following a fixed specialist roster or permanent manager.

Engineering mechanisms proposed to fulfill these goals live in the design chapters—they are not disguised as new user requirements here. The earlier fragment-era requirement set remains pinned at [revision `60fc268`](https://github.com/ai-personas/ai-personas-design/blob/60fc268eea909ea2cfc4e91cf180c0020bde6ef1/USER-REQUIREMENTS.md).

---

## 1. Purpose and publication

![Dual-loop architecture connecting ordinary work and social activity with persona-authored numerical character revision.](assets/overview.svg)

- **UR-001 — Design before implementation:** Keep this repository design-only. Produce an implementation-ready blueprint; keep application code in the runtime repository.
- **UR-002 — One coherent design:** Reconcile the repository, prior design material, and later human clarifications into one consistent design across all chapters, contracts, examples, acceptance criteria, and diagrams. Do not bolt on competing manuals.
- **UR-003 — General-purpose, human-like personas:** Support human- or persona-originated needs of any kind—tasks, tools, communication, collaboration, self-directed activity, and social life. Distinctive character must shape choices and actions, not merely tone. *Human-like* means recognizable continuing behavior, not consciousness or human equivalence.
- **UR-035 — Deliver a robust, reliable blueprint:** Explain intended behavior clearly enough to guide implementation while keeping open engineering and empirical questions explicit. Documentation alone never proves 100% reliability.
- **UR-054 — Publish an understandable, illustrated design:** Explain core intent in plain language for non-specialists, pair every major topic with clear diagrams that match the prose, and publish the reconciled design cleanly in `ai-personas-design`.

---

## 2. Persona identity and owned character model

![Three isolated persona swimlanes owning private numerical character models above shared LLM and resource infrastructure.](assets/identity.svg)

- **UR-004 — Start with an attributed persona profile:** Define meaningful starting descriptions—including OCEAN traits and VAD modeled affect—with true authorship and source. They guide the numerical beginning; they are not invented lived experience or mandatory psychometric scores.
- **UR-005 — Create the persona's own initial model:** The initial reasoning interaction translates the attributed starting profile into that persona's own numerical character model. Later life evolves that identity instead of replaying the seed.
- **UR-006 — Carry character in owned numerical parameters:** Each persona owns its own characteristic model and parameters, which must shape behavior directly. A different label, bio file, or endpoint is insufficient, and one persona's weights are never silently substituted for another's.
- **UR-007 — Explain the complete operating persona:** Show how continuing identity, the owned character model, LLM reasoning, selected supporting context, actual actions, and continual development work together—with character shaping choices *before* actions.
- **UR-008 — Preserve individuality throughout development:** From birth onward, numerical character shapes attention, methods, tools, communication, collaboration, exploratory initiative, tenacity through hard or unsolved problems, and continue-versus-stop choices. High exploratory drive, lower-drive restraint, and different communication styles are all valid when grounded in character—never force uniform personalities, artificial disagreement, or identical cautious stopping.
- **UR-009 — Separate character from memory and knowledge:** Keep numerical character parameters distinct from factual memory, domain knowledge, procedures, histories, and relationship notes. Saving or recalling facts is not numerical maturation; *fragment* remains historical terminology.

---

## 3. Development through work and social experience

![Continual development lifecycle from experience and causal interpretation through no-change/deferral exits, literal patching, comparison, adoption, and live observation.](assets/development.svg)

- **UR-010 — Develop through ordinary persona-authored numerical revision:** Real work, communication, feedback, and self-directed activity must be able to motivate direct literal edits to the persona's own parameters through ordinary reasoning—without requiring an independent optimizer, fine-tuning service, or prompt-only learning. Reasoned no-change is valid, but a permanently static initial model cannot satisfy lifelong development.
- **UR-025 — Let all kinds of experience inform development:** Tasks, environmental consequences, human/peer communication, social life, and self-directed activity can all motivate numerical updates whose effects persist across later work. Supporting resources improve separately.
- **UR-026 — Maturation affects the whole persona:** Development should improve judgment, behavior, communication, cooperation, resource organization, and work over time while keeping stable tendencies, temporary modeled affect, and knowledge distinct.
- **UR-027 — Demonstrate better later behavior and work:** A developed persona should perform later work and interactions better than its earlier self. Link numerical edits to actual subsequent behavior and consequences—separately from better tools or saved resources—without forcing edits or guaranteeing improvement on every turn.
- **UR-028 — Examine useful, selective transfer:** Check which developed habits, methods, tools, and resources actually help a new task. Solve each new task on its own terms without assuming an old domain solution transfers wholesale.

---

## 4. The ordinary interaction

![Pipeline from bound character, work state, and selected support through LLM reasoning into five explicit responsibilities and atomic validation.](assets/decision-cycle.svg)

- **UR-015 — Integrate work and self-maintenance in every interaction:** Every ordinary persona request and accepted response covers:
  1. Current work
  2. Character maintenance
  3. Supporting-resource maintenance
  4. Next character/model state
  5. Next supporting context (plus explicit continuation)
  This covers communication, retrieval, repair, social activity, and final answers. Reasoned no-change and explicit preservation are valid.
- **UR-016 — Support the full range of maintenance:** Support warranted numerical character revision alongside creating, revising, reorganizing, and retiring supporting resources—keeping the two distinct and never reporting failed attempts as accepted changes.
- **UR-018 — Let this interaction prepare the next:** Each interaction explicitly specifies what character/model state and supporting resources the next interaction needs and how to locate them, rather than relying on hidden host summaries or automatic full-history replay.
- **UR-051 — Use direct model-provider interfaces:** Call model providers directly for persona inference without depending on the Codex CLI to run or orchestrate personas. (An authentication helper, where used, stays separate from persona reasoning.)

---

## 5. Supporting resources and shared skills

![Two-zone selective discovery boundary keeping the bulk tool, skill, file, and history catalogue outside the provider request.](assets/context.svg)

- **UR-011 — Keep supporting assets separately identifiable:** Knowledge, data, tools, skills, guides, scripts, code, messages, and action records stay supporting assets even when written by the persona. Authorship never turns an asset into character.
- **UR-012 — Retain useful resources for later work:** Store and organize facts, tools, data, and exploratory or provisional hypotheses and designs so later work can find and reuse them—preserving true origin, working status, and limitations.
- **UR-013 — Give retained material a location and discovery cues:** Resource proposals name an intended path or exact reference plus useful literal-search or regex cues. Model proposals name owner, exact numerical base, and candidate lineage. Proposing is not persistence.
- **UR-014 — Compose the relevant kinds of context:** Combine current evaluated character outputs with the actual need and relevant supporting facts, tools, skills, data, history, and provisional designs—keeping purposes and working statuses distinct without reloading obsolete character prose as competing identity.
- **UR-019 — Use simple files and searchable references:** Prefer ordinary files, exact references, directory listing, literal search, and regular expressions over unnecessary retrieval engines. Numerical model packages remain separate versioned artifacts.
- **UR-020 — Discover every resource type selectively:** Apply targeted discovery across tools, skills, knowledge, data, history, and development records. A search hit is a candidate lead, not endorsement.
- **UR-021 — Select before loading the next context:** Never dump hundreds of tools, the full skill catalogue, or lifetime history into a model request merely so the LLM can filter them. Select relevant exact material first.
- **UR-022 — Avoid unnecessary context and cost:** Minimize wasted context and redundant work without application quotas. Evaluate whole-activity cost—including discovery, maintenance, assessments, failures, and retries—before claiming savings.
- **UR-023 — Keep current organization and context compact:** Consolidate unnecessary duplication across descriptions, development records, and supporting files without erasing evidence, duties, or user deliverables—and without imposing fixed retention or prompt caps.
- **UR-024 — Keep discovery useful as the persona changes:** Update paths, indexes, cues, and exact references as files move, merge, or retire so useful material stays findable. Simply piling up unused files fails this requirement.
- **UR-053 — Let personas create, share, choose, and adapt any kind of skill:** Personas can create reusable skills of any kind during work and publish them in a shared discoverable location for others to adopt or adapt—never restricted to a developer-supplied catalogue. Skills remain assets; each persona's character shapes how it chooses and uses them.

---

## 6. Persona-chosen cooperation and society

![Spatial collaboration diagram showing three personas voluntarily collaborating while seven other available personas remain uninvolved.](assets/collaboration.svg)

- **UR-048 — Examine an ongoing society of personas:** Support both task-driven collaboration and unassigned social activity over time, allowing social experience to inform work and work experience to inform social behavior.
- **UR-050 — Let personas choose how to work and collaborate:** Personas choose methods, tools, invitations, reviews, coordination, and contributions. Never impose permanent professions, a central manager, a fixed team pipeline, or whole-population participation. Invitees choose whether to join, and ordinary diagnosis, repair, and delivery must not rely on continual external coaching.

---

## 7. Useful work, quality, continuation, and unrestricted execution

![Judgment flow showing artifact inspection, character-driven continuation past partial checkpoints, waits, honest delivery, and explicit stops.](assets/completion.svg)

<a id="no-application-limits-or-safety-gates"></a>

- **UR-052 — Do not impose application limits or safety gates:** Remove application-enforced call, work, time, cost, population, navigation, storage, tool-approval, epistemic, and safety-envelope limits. Keep actual usage, execution outcomes, runtime errors, explicit user stops/pauses, and genuine provider/host constraints honestly visible. State integrity and accurate execution records never restrict personas from exploring, theorizing, inventing, or building around unverified or speculative ideas when exploratory status stays clearly distinguished from observed runs.
- **UR-044 — Examine sustained purposeful work:** When more time is available, examine whether continued individual or group effort genuinely improves deliverables, personas, and cooperation. Time enables further choices; elapsed time alone proves nothing.
- **UR-045 — Explain when to continue or stop:** Ground continuation and stopping in the actual need, current result, opportunities, dependencies, remaining useful work, and each persona's numerical character. Pressing on through hard or unsolved problems versus lower-drive restraint must emerge from numerical inclinations (persistence, exploration, initiative, challenge)—never from arbitrary round caps or uniform premature stopping on a partial substitute.
- **UR-046 — Clarify sparse requests and still make progress:** Ask focused questions when helpful. When answers are unavailable, consult peers or proceed constructively under explicit, revisable working assumptions and testable hypotheses, noting what awaits external input.
- **UR-047 — Let reflection and dialogue shape sufficiency:** Let self-questioning, peer dialogue, and numerical character shape tenacity and sufficiency judgments rather than settling early for a partial substitute. A result can be delivered now and revisited voluntarily later, and peers need not all continue or stop together.
- **UR-049 — Develop quality through reasoned judgment:** Personas pursue quality through their own standards, critique, peer exchange, and checks—never an externally hardcoded quality or maturity score. Objective checks inform judgment alongside originality, exploratory value, and coherence without vetoing frontier inquiry.

---

## 8. Worked examples and design verification

![Bidirectional transfer bridge linking work and social arenas through owned numerical parameters and reusable supporting skills.](assets/transfer.svg)

- **UR-029 — Compare three unique personas over time:** Trace three distinct starting profiles through numerical initialization, real interactions, parameter/resource changes, and later behavior—comparing each persona against its earlier self while preserving their differences.
- **UR-030 — Include house and circuit work:** Walk through a four-bedroom house (three personas, plus more time) and a 5 W DC-to-AC circuit (three personas, plus five personas with more time) showing choices, artifacts, critique, development, and continuation/stopping reasons.
- **UR-031 — Show house-to-skyscraper transfer:** Give house participants a later skyscraper task (potentially for a new user) to inspect what developed judgment and resources help, what does not transfer, and what must be established fresh.
- **UR-043 — Show circuit-to-3D-printer transfer:** Give circuit participants a later 3D-printer task to trace useful numerical development and selectively reused resources into a new domain.
- **UR-032 — Make the interaction walkthrough concrete:** Trace exact request inputs, persona decisions, tool selection/installation/execution, returned observations, model/resource maintenance, and next-context choices.
- **UR-033 — Show help, lack of help, and missed help:** Examine helpful transfer, no effect, harmful overgeneralization, and missed opportunities across behavior, modeled affect, communication, coordination, and resources.
- **UR-034 — Use examples to repair design gaps:** Audit the design against the full intent and walkthroughs, fixing contradictions, omissions, and failure paths directly in the authoritative chapters.

---

## Retired identifiers and authority

`UR-017` and `UR-036`–`UR-042` are retired and are never reused; their history remains in the [pinned predecessor](https://github.com/ai-personas/ai-personas-design/blob/60fc268eea909ea2cfc4e91cf180c0020bde6ef1/USER-REQUIREMENTS.md).

Later human clarifications always win over conflicting earlier wording, assistant mechanisms, diagrams, or implementation convenience. See the [Requirement coverage map](examples/REQUIREMENTS-WALKTHROUGH.md) for where every active ID is addressed.
