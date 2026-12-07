# Chapter 11 · Meet the honest stage crew: backstage roles and truthful upgrades

[← Chapter 10: The Studio Charter](../USER-REQUIREMENTS.md) · [Prologue](../README.md) · [Next: Chapter 12 →](CONTRACTS.md)

Out under the studio skylights, Chapter 10's charter gave Aster, Bram, and Cleo open skies (`UR-052`): private numerical compasses, voluntary alliances, and unthrottled tools with zero hidden managers or approval cages. Now push open the heavy iron-latched stage door at the back of the drafting hall and step into the amber-lit control booth—where **the honest stage crew** (the host runtime) keeps that freedom trustworthy without ever stealing a line.

A great stage crew practices a quiet, fiercely disciplined kind of heroism. While the spotlight stays out on the drafting tables, the crew holds the power steady, runs deterministic pocket-calculator math on Aster's **character compass** (her owned `18 → 12` numerical network) against today's situational **weather** (her active appraisal), lays *only* the pages she asked for from the **studio archive** or **community pegboard** onto her **clear workbench**, and logs whether the courier down on the street actually signed for Bram's parcel. Just as sacred is the oath posted above the booth console—what this crew *never* does: they never ghostwrite Cleo's lines backstage, never slip Dara's compass weights into Eli's slot when memory gets tight, and never print graduation certificates for lessons nobody lived through.

Without dictating a programming language, database engine, or folder layout, this backstage blueprint defines **what any conforming runtime must make possible and observable**. Watch a single live turn surge across the booth console from left to right in the diagram below. **Zone `1`** gathers the persona's bound character state, mandatory work state, and chosen workbench excerpts while keeping the cavernous warehouse of unrequested tools and transcripts locked outside. **Zone `2`** opens one direct wire to the shared **reasoning engine** (provider LLM) so character tilts judgment *before* any action is drafted, and **Zone `3`** brings back one complete `5 + 1` decision envelope. Finally, **Zone `4`** inspects that whole envelope atomically behind a **freshness fence**—either throwing the teal *Accepted → Execute* switch to commit internal state and durable **outbox** intent together, or dropping the rose *Invalid / Failed → Reject* shutter, where a broken reply executes zero partial prefixes and never gets papered over with a forged `no-change`.

![Pipeline showing bound numerical character, work state, and selected support flowing through reasoning into five explicit responsibilities and atomic validation.](../assets/decision-cycle.svg)

*Recording an intention is not executing it, and a valid state transition never guarantees wise judgment—the stage crew makes every handoff inspectable while leaving every choice with the persona.*

---

## Logical components and boundaries

Nine backstage stations ring the booth under nine amber desk lamps. All nine can live inside a single computer process and share a single database, so long as no two stations ever blur their clipboards. The vault keeper guarding Bram's climate weights never moonlights as a life coach writing morals in his diary, and the archivist pulling one CAD checklist off the community pegboard never dumps ten thousand tool manuals onto his workbench. Logical separation means **each station's duties and ledgers stay sharply distinct**:

| Component | Must do | Must NOT do |
|---|---|---|
| **Identity & model store** | Bind each persona to its exact active numerical compass package and version lineage. | Swap in a neighbor's weights under load or wipe identity clean between tasks. |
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

Picture bolting a gleaming brass dial onto the corner of Bram's desk labeled *"Adjust Climate Weights."* Whenever Bram turns it, the dial dutifully writes fresh decimals to disk—yet underneath the desk, a dangling wire never feeds those updated inclinations into his next reasoning call, and nobody ever checks whether he actually stopped glossing over structural load premises. A standalone weight-editing endpoint is a compass locked in a drawer: it steps onto the bottom tread of the **six-rung proof staircase** and stalls right there.

A conforming stage crew wires all seven links of the live circuit together—using crisp lexical and regex search, direct numerical patching, and zero compulsory fine-tuning pipelines:

1. **Real experience** — something concrete happens on the drafting floor or over studio coffee (for instance, Bram sees how an unstated floor-load premise tripped up Aster's structural check).
2. **Persona hypothesis** — Bram spots the pattern himself and records a testable development item with a concrete revisit trigger, rather than receiving a stage-crew lecture.
3. **Literal numerical patch** — Bram edits specific coordinates of his character compass against exact expected old values, producing an inactive candidate package.
4. **Observed comparison** — the stage crew runs matched side-by-side evaluations under controlled weather so Bram can read how the candidate actually shifts inclinations and choices.
5. **Atomic activation** — in a quiet, operation-free beat dedicated solely to changing his compass, Bram activates the candidate and flushes stale cached evaluations across every project he touches.
6. **Bound future supply** — every subsequent wire to the reasoning engine carries the newly evaluated inclinations, sealed with an inspectable character-use receipt.
7. **Observed behavioral consequences** — live future work and candid peer exchanges reveal whether the new climate genuinely helped, drifted sideways, or calls for rolling back to an earlier ancestor.

---

## Keep small work light

When someone leans over Aster's shoulder with a five-second question or asks her to verify one file she already knows how to check, the stage crew does not dim the house lights, summon Bram and Cleo into a committee hearing, or slide a three-page self-improvement dossier onto her desk. Aster answers in **one clean turn**—invoking a familiar tool directly, noting one brief, honest `no-change` across maintenance, and setting her pencil down.

Keeping five-second errands weightless is the exact discipline that lets the same booth stretch effortlessly when a sprawling design commission arrives: Aster can invite Bram across the room, welcome Cleo's offer to test hallway circulation, spin up isolated background builds, and run multi-week character experiments without ever drowning everyday questions in ceremony.

---

## Migrate honestly—never fabricate past learning

Moving the studio into a renovated building at midnight means carrying every sketchbook, open promise, half-soldered prototype, pegboard warning, and red *"Stopped"* tag across the street intact—while refusing to hang fake trophies in the new lobby for competitions nobody ever entered. Trace the migration map below from left to right: existing numerical personas and imported text profiles cross the dashed amber **Explicit Transition Boundary**—guarding everything inside the teal *Preserved Intact* manifest while blocking every shortcut on the rose *Never Fabricated or Altered* list—to enter the **Current Target State** with clean, fact-only books.

![Migration boundary preserving imported origins, history, open duties, and stops while blocking fabricated retroactive learning.](../assets/migration.svg)

*A schema upgrade or representation conversion creates a new starting baseline—never a retrospective pass for historical experiments.*

- **Existing numerical personas:** Carry their active character compasses, exact version lineage, lived history, and open commitments forward untouched. Fact-only derived indexes and separate numerical fingerprints are computed strictly from retained facts, while missing historical fields stay plainly marked unknown—never inflating maturity counters or backfilling side-by-side comparisons that never ran.
- **Text-profile or imported personas:** Cross the boundary when a host converts an existing prose persona profile into an explicit, truthfully attributed `18 → 12` numerical starting compass (`M0`) bound exclusively to that owner. The original prose goes into the studio archive strictly as origin history—never whispering backstage as a hidden second personality, and never relabeled as fake years of earned numerical growth.
- **In-flight work, controls, and unresolved outside effects:** Pending turns keep their original schema, snapshot, and authority. In-flight external actions, explicit user stops, pauses, active warnings on shared pegboard skills, and unowned handoff gaps survive the move unchanged—never silently resumed or wiped clean, and always requiring fresh observed evidence whenever a representation or reasoning engine changes.

---

*Knowing each crew member's job description on a calm afternoon is easy. The real test arrives in the split second when a laptop battery dies mid-click, two requests race for the same microphone, or a peer's reply slides under the door at the exact instant someone hangs a 'Waiting' sign.*

**[← Chapter 10: The Studio Charter](../USER-REQUIREMENTS.md) · [Continue to Chapter 12: Twelve Split-Second Promises →](CONTRACTS.md)**
