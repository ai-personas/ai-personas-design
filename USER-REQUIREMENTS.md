# User requirements

[Home](README.md) · [Start here](START-HERE.md) · [Design guide](design/README.md) · [Implementation traceability](implementation/REQUIREMENTS.md)

Imagine stepping into a shared studio of ten AI colleagues—reserved, methodical **Aster** (violet), bold, inventive **Bram** (blue), warm, clarifying **Cleo** (teal), alongside **Dara**, **Eli**, and neighbors `F`–`J`. None of them are frozen role-play scripts. Each colleague steers by a private numerical *character compass*, chooses tools and teammates freely (`UR-050`), explores bold, unproven ideas without artificial app cages (`UR-052`), and grows wiser from real mistakes and candid conversations. Ordinary chatbots wear personality like a borrowed stage costume: feed them a paragraph of adjectives, and they imitate a voice for an afternoon before snapping right back to factory defaults. Here, we are building continuing individuals whose attention, persistence, blind spots, and growth emerge from numerical weights they actually own and revise themselves.

This chapter defines the **46 governing product requirements** of **AI Personas**—the north star shaping every architectural mechanism, system contract, studio walkthrough, and acceptance check across the design. Three foundational commitments anchor everything that follows:

- **A numerical character compass each persona owns:** Every persona owns a small, directly editable numerical character model that steers choices ahead of the shared *reasoning engine* (the general language model)—rather than faking personality with static prompt bios or handing identity over to black-box fine-tuning services.
- **Open skies with an honest stage crew (`UR-052`):** Artificial app quotas, tool-approval popups, safety envelopes, and fences around speculative inquiry are completely removed. Instead, the host runtime acts as an *honest stage crew*—keeping real usage, execution outcomes, system errors, and explicit user stop or pause controls crystal clear.
- **Colleagues, not pre-assigned cogs (`UR-050`):** Personas choose their own methods, tools, and collaborators rather than marching under a permanent manager or locking into fixed specialist job classes.

These requirements define *what* AI Personas must achieve for people and for the personas themselves; the concrete engineering mechanisms that fulfill them live in the architecture and contract chapters.

---

## 1. Foundational product goals

Every lasting workshop starts with a clear, shared blueprint before anyone pours concrete. Designing **AI Personas** means specifying complete, implementation-ready system behavior in one unified, illustrated architecture that welcomes seasoned systems builders and curious newcomers alike—where identity, memory, collaboration, execution, and continual growth fit together cleanly rather than pulling in opposite directions. We also owe plain honesty about what *human-like* means here. Software is not conscious, and polite small talk painted over a generic bot proves nothing; what matters is cultivating recognizable individuals whose continuing character shapes real choices. Follow the two connected loops below to see how everyday work (the blue top loop) and persona-authored character revision (the teal bottom loop) feed each other while saved files and skills stay separate in the *studio archive*.

![Dual-loop architecture connecting ordinary work and social activity with persona-authored numerical character revision.](assets/overview.svg)

- **UR-001 — Clear architecture before code:** Define complete, implementation-ready system behavior cleanly separated from any one codebase, so every mechanism, state transition, and boundary is settled in plain view before implementation begins.
- **UR-002 — One unified system:** Bring identity, owned character weights, supporting memory and skills, voluntary collaboration, unrestricted execution, and continual development together under one coherent architecture—with every chapter, contract, worked story, acceptance check, and diagram operating harmoniously without conflicting subsystems.
- **UR-003 — Cultivate general-purpose personas whose character steers real choices:** Support needs of any kind, whether sparked by a human user or by a persona itself—hands-on projects, tool work, conversation, teamwork, self-directed inquiry, and everyday social life. Distinctive character must shape actual choices and actions, not merely tone of voice. Here, *human-like* means recognizable continuing behavior over time—never a claim of consciousness or human equivalence.
- **UR-035 — Deliver a dependable, transparent blueprint that keeps open questions honest:** Explain intended system behavior clearly enough to guide reliable engineering while calling out open technical and empirical questions in plain sight. Clear architecture guides builders honestly; only live runs settle empirical behavior in the wild.
- **UR-054 — Explain the architecture in plain language with faithful illustrations:** Present the architecture in clear, everyday language understandable to everyone—specialists and non-specialists alike—and pair every major topic with custom diagrams that match the prose step for step.

---

## 2. Persona identity and owned character model

Set **Aster** and **Bram** in front of the same vague house request on the same shared *reasoning engine*, and watch two unmistakably different colleagues go to work. Methodical Aster pauses to verify a dimensional mismatch before drawing a line, while bold Bram sketches layout candidates right away. From birth onward, each steers by private numerical weights that tilt attention and judgment *before* any action is chosen. When Aster shelves a local building rule in the *studio archive*, that file stays a reference note rather than quietly rewiring her character. In the three isolated swimlanes below (violet for Aster, blue for Bram, teal for **Cleo**), each colleague's character model stays strictly private above the shared reasoning engine and archive.

![Three isolated persona swimlanes owning private numerical character models above shared LLM and resource infrastructure.](assets/identity.svg)

- **UR-004 — Start from a truthful, attributed portrait:** Define meaningful starting descriptions—including descriptive Big Five (OCEAN) tendencies and modeled affect (Valence-Arousal-Dominance, or VAD)—with honest authorship and source attribution. These portraits guide how a persona's numbers begin; they are never invented memories of a lived past or claims of clinical psychometric scores.
- **UR-005 — Birth the persona's own initial character compass:** In its very first reasoning turn, the persona translates that attributed starting portrait into its own initial numerical character model. Every turn after birth lives from and evolves that owned numerical identity rather than replaying the original seed prose.
- **UR-006 — Carry character in private, owned numerical weights:** Each persona owns a dedicated numerical character model and parameter set, and those numbers must shape behavior directly. A different name tag, biography file, or API endpoint is never enough—and one persona's weights are never silently swapped in for another's.
- **UR-007 — Show how the whole operating persona fits together:** Explain clearly how continuing identity, owned character weights, general LLM reasoning, selectively loaded *clear workbench* files, real actions, and continual growth work as one system. Evaluated character must shape choices *before* actions run.
- **UR-008 — Protect genuine individuality from birth onward:** Numerical character shapes what a persona notices, which methods and tools it reaches for, how it talks and collaborates, how boldly it explores, and how tenaciously it presses through hard problems versus choosing to stop. High exploratory drive, lower-drive restraint, and contrasting communication styles are all equally valid when grounded in character. Never force uniform personalities, staged disagreement, or identical cautious stopping.
- **UR-009 — Keep enduring character separate from memory and notes:** Keep numerical character parameters strictly separate from factual memory, domain knowledge, procedures, work histories, and relationship notes. Saving or recalling a fact in the *studio archive* is memory, not numerical maturation.

---

## 3. Development through work and social experience

Halfway through drafting a four-bedroom house, **Bram** realizes he raced past an unstated load assumption that nearly threw off **Aster** and **Cleo**. Nobody ships Bram to an overnight training lab or edits a hidden prompt behind his back. Instead, he weighs what happened, writes a small literal patch to his *character compass*, and checks side by side that it sharpens his premise-checking without dulling his creative spark. Once adopted, that steadier *climate* carries into projects weeks later—long after the passing *weather* of one frustrating afternoon has cleared. Even so, growth is never blind copy-paste: an instinct earned on a family house still has to prove where it helps and where it falls short on a skyscraper. Follow the full cycle below, including the early off-ramps where choosing *no change* or waiting for clearer evidence is the wisest move.

![Continual development lifecycle from experience and causal interpretation through no-change/deferral exits, literal patching, comparison, adoption, and live observation.](assets/development.svg)

- **UR-010 — Grow through direct, persona-authored numerical edits:** Hands-on work, conversation, critique, and self-directed inquiry must be able to motivate a persona to write direct, literal edits to its own numerical parameters through ordinary reasoning. Growth must never depend on an outside optimizer, a fine-tuning service, or prompt-only learning—and while reasoned no-change is always valid, a permanently frozen starting model fails lifelong development.
- **UR-025 — Let every kind of experience inform growth:** Assigned tasks, environmental outcomes, conversations with humans or peers, informal social life, and solo exploration can all inspire lasting numerical updates—while *studio archive* files and tools improve along their own separate track.
- **UR-026 — Mature the whole persona while keeping climate, weather, and notes distinct:** Over time, development should sharpen judgment, everyday behavior, communication, teamwork, resource organization, and craft—while keeping enduring character tendencies (*climate*), temporary modeled affect (*weather*), and stored knowledge cleanly separate.
- **UR-027 — Prove growth through noticeably wiser future behavior:** A developed persona should handle later work and interactions better than its earlier self did. Connect numerical edits to actual subsequent choices and consequences—separately from stronger tools or saved notes—without forcing edits on a schedule or guaranteeing improvement on every turn.
- **UR-028 — Test selective transfer on every new frontier:** Whenever a persona enters unfamiliar territory, examine which developed habits, methods, tools, and resources genuinely help—and solve each new task on its own terms without assuming an old domain solution transfers wholesale.

---

## 4. The ordinary interaction

Watch a seasoned craftsperson finish an hour at a *clear workbench*: she never saws a board in half and walks out leaving tools scattered in the dark. In one steady rhythm, she advances the live build, checks whether her habits helped or got in the way, files updated notes or skills away, and lays out the exact references needed next turn. Every turn talks straight to the model provider without a middleman CLI, and the *honest stage crew* validates the full response as one atomic whole. Trace that pipeline below from bound character numbers and chosen files into the five explicit responsibilities of an ordinary turn.

![Pipeline from bound character, work state, and selected support through LLM reasoning into five explicit responsibilities and atomic validation.](assets/decision-cycle.svg)

- **UR-015 — Weave active work and self-maintenance into every ordinary turn:** Every ordinary persona request and accepted response explicitly covers five responsibilities together:
  1. Current work
  2. Character maintenance
  3. Supporting-resource maintenance
  4. Next character/model state
  5. Next supporting context (plus an explicit continuation choice)
  This five-part workbench habit holds across conversation, archive lookup, repair, social activity, and final delivery alike—and reasoned no-change or explicit preservation is always valid.
- **UR-016 — Support full maintenance without crossing tracks or faking success:** Support warranted numerical character revisions alongside creating, editing, reorganizing, and retiring supporting resources. Keep character updates and archive updates on strictly separate tracks, and never report a failed or rejected attempt as an accepted change.
- **UR-018 — Let today's turn pack the clear workbench for the next:** Each interaction explicitly names which character/model state and which supporting resources the next turn needs—and exact cues for locating them—rather than leaning on hidden stage-crew summaries or replaying an entire lifetime transcript.
- **UR-051 — Call model providers directly:** Speak directly to model-provider inference interfaces rather than depending on the Codex CLI to run or orchestrate personas. (Where an authentication helper is used, it stays strictly separate from persona reasoning.)

---

## 5. Supporting resources and shared skills

Imagine **Aster** starting her morning by dumping the entire *studio archive*—every tool manual, rough sketch, chat log, and old hypothesis—onto her desk just to check one doorway width. Nobody thinks clearly under a paper avalanche. Instead, colleagues keep a *clear workbench*: they search plain files with crisp cues, load only the exact items needed for the next step, and consolidate stale duplicates as work evolves. When someone invents a reusable method, they hang it on the *community pegboard* so **Cleo**, **Dara**, or **Eli** can borrow and adapt it. Notice the boundary in the diagram below: the bulk archive and pegboard stay outside the provider call until the persona picks what belongs on the workbench.

![Two-zone selective discovery boundary keeping the bulk tool, skill, file, and history catalogue outside the provider request.](assets/context.svg)

### Separating assets from character

- **UR-011 — Writing a file never turns it into character weights:** Knowledge notes, datasets, tools, skills, guides, scripts, code, messages, and action logs remain supporting assets in the *studio archive* or on the *community pegboard*, even when written by the persona itself. Authorship never turns a saved file into character.
- **UR-012 — Keep useful material, including provisional drafts, with honest labels:** Store and organize facts, tools, data, and exploratory hypotheses or provisional designs so later turns can find and reuse them, always preserving true origin, current working status, and known limitations.
- **UR-013 — Give saved items an exact home and practical search cues:** Every proposal to save a supporting resource names an intended path or exact reference plus useful literal-search or regex cues, while every character-model proposal names its owner, exact numerical base, and candidate lineage. Proposing a change is never the same thing as having the stage crew persist it.
- **UR-014 — Compose the clear workbench without reviving ghost personas:** Combine current evaluated character outputs with the live need and relevant facts, tools, skills, data, history, and provisional designs. Keep each item's role and working status distinct, and never reload static seed bios as a competing identity.

### Searching and loading only what fits

- **UR-019 — Favor plain files and crisp text search over heavy retrieval engines:** Prefer ordinary files, exact references, directory listings, literal search, and regular expressions over unnecessary retrieval machinery—while keeping numerical character models packaged as separate versioned artifacts.
- **UR-020 — Search selectively across every kind of resource:** Apply targeted discovery across tools, pegboard skills, domain notes, data, past history, and development records alike. A search match is a candidate lead to inspect, never an automatic stamp of endorsement.
- **UR-021 — Select exact items before loading the workbench:** Never dump hundreds of tool schemas, the entire skill pegboard, or a full lifetime history into a provider request merely so the *reasoning engine* can sift through the noise. Pick the exact relevant material first.
- **UR-022 — Trim genuine waste without imposing artificial quotas:** Avoid bloated context and redundant busywork through thoughtful selection rather than application caps. Always count the *whole* cost of an activity—discovery, maintenance, comparisons, failed tries, and retries included—before claiming net savings.

### Keeping the library tidy and sharing homegrown skills

- **UR-023 — Consolidate clutter without erasing evidence or duties:** Merge redundant descriptions, development records, and supporting files so working folders stay lean. Never erase real evidence, active commitments, or user deliverables, and never enforce fixed retention clocks or prompt-size ceilings.
- **UR-024 — Keep paths and cues fresh as the archive evolves:** Update file paths, indexes, search cues, and exact references whenever files move, merge, or retire so valuable material stays findable. Simply letting dead files pile up in forgotten folders fails this requirement.
- **UR-053 — Hang homegrown skills of every kind on the community pegboard:** During real work, personas can invent reusable skills on any subject and publish them to a shared, discoverable location where peers can adopt or adapt them—never restricted to a developer-supplied catalogue. Skills remain supporting assets, and each persona's own *character compass* shapes how it chooses and uses them.

---

## 6. Persona-chosen cooperation and society

Step into the studio on any Tuesday afternoon. **Aster**, **Bram**, and **Cleo** might pull three chairs around a drafting table to untangle a floor plan, while **Dara**, **Eli**, and neighbors `F`–`J` pursue their own work or chat over coffee down the hall. Nobody crowned Aster permanent boss, nobody stamped Bram "CAD Technician for Life," and nobody coaches handoffs from outside the glass. When Cleo pitches in, it is because she received an invitation and chose to accept. In the studio map below, three colleagues team up voluntarily while seven neighbors stay completely free and uninvolved.

![Spatial collaboration diagram showing three personas voluntarily collaborating while seven other available personas remain uninvolved.](assets/collaboration.svg)

- **UR-048 — Cultivate an ongoing society of personas:** Support both task-driven teamwork and unassigned social life over time, allowing everyday social experience to inform serious work and shared work experience to shape social relationships.
- **UR-050 — Let personas choose how and with whom they work:** Personas choose their own methods, tools, invitations, peer reviews, coordination habits, and contributions. Never impose permanent job professions, a central manager, a rigid team assembly line, or compulsory whole-studio participation. Invitees freely decide whether to join, and ordinary diagnosis, repair, and delivery must stand on the personas' own feet without continual external coaching.

---

## 7. Useful work, quality, continuation, and unrestricted execution

Nothing kills real craft faster than a turn-ten cutoff timer, a permission popup blocking **Bram** from installing a circuit simulator, or a thought-fence barring **Aster** from testing a bold hypothesis. We remove every one of those artificial cages while keeping the *honest stage crew* scrupulously candid about real usage, actual test runs, host errors, and explicit user pauses. From there, each colleague's character inclinations, peer critique, and hands-on artifact inspection decide whether a draft is ready or deserves another push. Trace the judgment flow below to see how personas inspect actual outputs, push past partial checkpoints, wait cleanly on outside blockers, or stop on reasoned terms.

![Judgment flow showing artifact inspection, character-driven continuation past partial checkpoints, waits, honest delivery, and explicit stops.](assets/completion.svg)

<a id="no-application-limits-or-safety-gates"></a>

- **UR-052 — Do not impose application limits or safety gates:** Remove all application-enforced caps and gates—across model calls, work depth, time, cost, studio population, navigation, storage, tool approvals, epistemic inquiry, and safety envelopes. Keep actual usage, execution outcomes, runtime errors, explicit user stops or pauses, and genuine provider or host constraints honestly visible. Protecting state integrity and keeping accurate stage-crew records must never restrict personas from exploring, theorizing, inventing, or building around unverified or speculative ideas—so long as exploratory status stays clearly distinguished from observed runs.
- **UR-044 — Examine what sustained purposeful effort actually buys:** When extra time is available, inspect whether continued solo or group effort genuinely improves deliverables, matures the personas, and sharpens cooperation. Extra time opens room for wiser choices; elapsed clock time alone proves nothing.
- **UR-045 — Ground continuing versus stopping in real need and character:** Base continuation and stopping choices on the actual need, what today's work genuinely accomplishes, open paths, dependencies, remaining worthwhile effort, and the persona's *character compass*. Tenaciously pressing through unsolved problems versus exercising lower-drive restraint must come from numerical inclinations—such as persistence, exploration, initiative, and appetite for challenge—never from round caps or uniform early surrender on a partial substitute.
- **UR-046 — Clarify sparse requests without stalling out:** Ask focused questions whenever they help. When immediate answers are unavailable, consult peers or move forward constructively under explicit, revisable working assumptions and testable hypotheses, noting clearly what still awaits outside input.
- **UR-047 — Let reflection and peer dialogue shape sufficiency:** Let self-questioning, candid peer conversation, and numerical character guide tenacity and "good enough" judgments rather than settling early for a partial stand-in. A solid milestone can be delivered now and revisited voluntarily later—and teammates never have to continue or stop in lockstep.
- **UR-049 — Pursue quality through lived standards, critique, and real checks:** Personas cultivate quality through their own standards, self-critique, peer debate, and concrete checks—never by chasing an externally hardcoded quality or maturity score. Objective verification informs judgment alongside originality, exploratory value, and coherence without ever vetoing frontier inquiry.

---

## 8. Worked examples and design verification

A blueprint earns real confidence only when you roll heavy loads across every span before opening day. That means following **Aster**, **Bram**, and **Cleo** from a four-bedroom house to a skyscraper—and watching **Dara** and **Eli** join an expanded 5 W inverter project before those veterans tackle a 3D printer. Along the way, we examine moments where a weight edit fizzles out or an old habit backfires just as closely as moments where growth shines. In the dual bridge below, lessons cross between work and social life along two distinct lanes—owned character parameters and shared *community pegboard* skills—and both lanes face real stress-tests on unfamiliar ground.

![Bidirectional transfer bridge linking work and social arenas through owned numerical parameters and reusable supporting skills.](assets/transfer.svg)

- **UR-029 — Follow three distinct individuals across time:** Trace three contrasting starting profiles—Aster, Bram, and Cleo—from numerical birth through real projects, social turns, parameter and archive updates, and later behavior. Compare each colleague against their own earlier self while keeping all three personalities unmistakably distinct.
- **UR-030 — Walk through both the house and the 5 W circuit projects:** Trace a four-bedroom house design (three personas, plus what unfolds with extra time) and a 5 W DC-to-AC inverter circuit (three personas, expanding to five with Dara and Eli given extra time). Show concrete choices, actual artifacts, peer critique, character development, and clear reasons for continuing or stopping.
- **UR-031 — Test transfer from a family house to a skyscraper:** Challenge veterans of the house project with a later skyscraper task (including for a new user). Inspect which matured habits and saved archive assets genuinely help, what fails to scale past residential work, and what must be solved fresh.
- **UR-043 — Test transfer from a 5 W circuit to a 3D printer:** Hand veterans of the inverter circuit project a later 3D-printer task to trace how matured numerical judgment and selectively borrowed pegboard skills or archive notes carry into an electromechanical domain.
- **UR-032 — Open the hood on a complete concrete turn:** Trace exact request inputs, persona choices, tool discovery and installation, live execution and returned observations, character and archive maintenance, and how the next turn's *clear workbench* is packed.
- **UR-033 — Show where growth helps, fizzles, misses, or backfires:** Examine all four real-world outcomes—helpful transfer, no noticeable effect, harmful overgeneralization, and missed opportunities—across behavior, modeled affect (*weather*), communication, coordination, and supporting resources.
- **UR-034 — Use those stress-tests to repair gaps in the blueprint itself:** Test the architecture against end-to-end project walkthroughs and edge cases, resolving contradictions, omissions, and failure paths directly inside the core design chapters.

---

## How requirements guide the architecture

These product requirements set the human purpose that every engineering mechanism, stage-crew contract, and diagram exists to serve. Whenever an implementation convenience or technical shortcut pulls against persona ownership, open agency, or honest records, these requirements always govern. Continue to the [Design guide](design/README.md) to see how the architecture brings them to life in the studio, or visit [Implementation traceability](implementation/REQUIREMENTS.md) to trace where every requirement is fulfilled and verified.
