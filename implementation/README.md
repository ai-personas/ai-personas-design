# Implementation guide: the honest stage crew behind the actors

[Home](../README.md) · [Design guide](../design/README.md) · [System contracts](CONTRACTS.md) · [Traceability](REQUIREMENTS.md)

Step inside our studio of ten—methodical **Aster**, bold **Bram**, clarifying **Cleo**, **Dara**, **Eli**, and their neighbors `F` through `J`—and look past the actors to the people running the booth: **the honest stage crew** (the host runtime). A trustworthy crew keeps the power steady, evaluates Aster's **character compass** (her owned `18 → 12` numerical network) against today's **weather** (her situational appraisal), places only the pages she asked for from the **studio archive** or **community pegboard** onto her **clear workbench**, and writes down whether an outside courier actually picked up Bram's parcel. What the stage crew *never* does is rewrite Cleo's lines backstage, lend Dara's compass to Eli when memory gets tight, or print graduation certificates for lessons nobody lived through.

This implementation guide defines **what a conforming runtime must make possible and observable**—without prescribing a programming language, database engine, or codebase layout. Trace one ordinary turn across the diagram below from left to right. Zone `1` gathers the persona's bound character state, mandatory work state, and selected workbench excerpts while leaving the bulk warehouse outside. Zone `2` makes one direct call to the shared **reasoning engine** (provider LLM) so character shapes judgment *before* any action is drafted, and Zone `3` returns a complete `5 + 1` decision envelope. Finally, Zone `4` checks the whole envelope atomically behind a **freshness fence**—either committing state and durable **outbox** intent along the teal *Accepted → Execute* path, or taking the rose *Invalid / Failed → Reject* path where a broken reply executes zero partial prefixes and never gets papered over with a fake `no-change`.

![Pipeline showing bound numerical character, work state, and selected support flowing through reasoning into five explicit responsibilities and atomic validation.](../assets/decision-cycle.svg)

*Recording an intention is not executing it, and a valid state transition never guarantees wise judgment—the stage crew makes every handoff inspectable while leaving every choice with the persona.*

---

## Logical components and boundaries

All nine backstage stations below can live inside a single computer process and share a single database, as long as they never blur their clipboards. The vault keeper guarding Bram's climate weights never moonlights as a life coach writing morals in his diary, and the archivist fetching one CAD checklist from the community pegboard never dumps ten thousand tool manuals onto his workbench. Logical separation means **each station's duties and records stay distinct**:

| Component | Must do | Must NOT do |
|---|---|---|
| **Identity & model store** | Bind each persona (`Aster` through `J`) to its exact active numerical compass package and version lineage. | Swap in a neighbor's weights under load or wipe identity clean between tasks. |
| **Character evaluator** | Run deterministic forward math from situational weather to inclinations, preserve unknown-input masks, and report exact numbers. | Fit gradients, run an optimizer, or silently nudge parameters behind the persona's back. |
| **Reasoning interface** | Call the shared reasoning engine directly with evaluated character, mandatory work state, and selected workbench context. | Pick a generic answer first and spray-paint a "persona tone" onto the prose afterward. |
| **Work & interaction store** | Record user needs, peer messages, invitations, explicit acceptances, commitments, and real outcomes. | Assume silence means consent or slot personas into fixed job titles and rosters. |
| **Experience & development store** | Index lifetime experiences, persona-authored hypotheses, candidate patches, matched comparisons, and later outcomes. | Write lessons for the persona or treat a higher edit count as proof of climbed rungs on the proof staircase. |
| **Resource & skill store** | Provide exact byte versioning, lexical/regex search across the studio archive and community pegboard, and qualified supply (including active warnings). | Dump the entire tool, skill, and history warehouse into the reasoning engine's prompt. |
| **Execution & recovery** | Validate whole `5 + 1` responses, ink intent to a durable outbox before dispatch, record real observations, and reconcile post-crash uncertainty. | Execute the first half of a truncated reply or blindly replay an uncertain outside action. |
| **Continuation scheduler** | Give fair turns across eligible active work, registered waits, and user stop/pause controls. | Force a rigid team pipeline, mandate a weekly weight-edit quota, or grade work with a hidden score. |
| **User interface** | Show active compass models, literal weight diffs, character-use receipts, real outcomes, full costs, and user controls honestly. | Mistake busy chatter, epoch numbers, or polished wording for genuine behavioral maturation. |

---

## Connect the whole chain

Imagine mounting a brass dial on Bram's desk labeled "Adjust Climate Weights" that dutifully saves new decimals to disk, yet never feeds those updated inclinations into his next reasoning call or checks whether he stopped glossing over structural assumptions. A standalone weight-editing endpoint is a compass locked in a drawer—it climbs only the first step of the **six-rung proof staircase** and cannot deliver continual development on its own.

A conforming runtime wires all seven links of the loop together—using simple lexical/regex search, direct numerical patching, and zero compulsory fine-tuning pipelines:

1. **Real experience** — something concrete happens in studio work or social life (for instance, Bram sees that an unstated floor-load premise tripped up Aster's review).
2. **Persona hypothesis** — Bram notices the pattern himself and jots down a testable development item with a clear revisit trigger, rather than receiving a stage-crew lecture.
3. **Literal numerical patch** — Bram edits specific coordinates of his character compass against exact expected old values, creating an inactive candidate package.
4. **Observed comparison** — the stage crew runs matched side-by-side evaluations so Bram can read how the candidate actually shifts inclinations and responses under controlled weather.
5. **Atomic activation** — in a quiet, operation-free beat dedicated solely to changing his compass, Bram activates the candidate and clears stale cached evaluations across every project he touches.
6. **Bound future supply** — every later call to the reasoning engine receives the newly evaluated inclinations, stamped with an inspectable character-use receipt.
7. **Observed behavioral consequences** — real future work and conversations reveal whether the new climate actually helped, drifted sideways, or calls for rolling back to an earlier ancestor.

---

## Keep small work light

When someone leans over Aster's workbench to ask a quick question or verify one file she already knows how to check, the stage crew does not dim the house lights, summon Bram and Cleo into a committee, or make Aster fill out a three-page self-improvement dossier. She answers in **one clean turn**—using a familiar tool directly, recording one brief, honest `no-change` across maintenance, and stopping right there.

Keeping everyday errands weightless is what lets the exact same runtime stretch naturally when a complex design commission arrives: Aster can voluntarily invite Bram, welcome Cleo's offer to check circulation, launch isolated background builds, and pursue long-arc character experiments without ever drowning simple requests in ceremony.

---

## Migrate honestly—never fabricate past learning

Renovating the studio building means carrying every actor's sketchbook, open promise, half-built model, and red "Stopped" tag across the street intact—while refusing to hang fake trophies on the wall for competitions that never happened. Read the migration map below from left to right: existing numerical personas and imported text profiles cross the dashed amber **Explicit Transition Boundary**—carrying forward everything in the teal *Preserved Intact* card while blocking every shortcut in the rose *Never Fabricated or Altered* card—to enter the **Current Target State** with clean, fact-only books.

![Migration boundary preserving imported origins, history, open duties, and stops while blocking fabricated retroactive learning.](../assets/migration.svg)

*A schema upgrade or representation conversion creates a new starting baseline—never a retrospective pass for historical experiments.*

- **Existing numerical personas:** Keep their active character compasses, exact version lineage, recorded history, and open commitments untouched. Fact-only derived indexes and separate numerical fingerprints are computed strictly from retained facts, while missing historical fields stay honestly marked unknown—never bumping maturity counters or backfilling comparisons that never ran.
- **Text-profile or imported personas:** Cross the boundary when a runtime imports an existing prose persona profile into an explicit, truthfully attributed `18 → 12` numerical starting compass (`M0`) bound exclusively to that owner. The original prose stays in the studio archive strictly as origin history—never whispering backstage as a hidden second personality, and never relabeled as fake years of earned numerical growth.
- **In-flight work, controls, and unresolved outside effects:** Pending decisions keep their original schema, snapshot, and authority. In-flight external actions, explicit user stops, pauses, active warnings on shared skills, and unowned handoff gaps survive the move unchanged—never silently resumed or wiped clean, and always requiring fresh observed evidence whenever a representation or reasoning engine changes.

Next, read [System contracts](CONTRACTS.md) for the twelve handoff and crash-recovery guarantees, [Deployment decisions](DEPLOYMENT-DECISIONS.md) for the ten honest labels every host puts on the box, [Traceability](REQUIREMENTS.md) for the twenty-one guardrails and forty-five implementation rules, and [Evaluation](../evaluation/README.md) for how live runtime evidence is tested.
