# Chapter 11 · Meet the honest stage crew: backstage roles and truthful upgrades

[← Chapter 10: The Studio Charter](../USER-REQUIREMENTS.md) · [Prologue](../README.md) · [Next: Chapter 12 →](CONTRACTS.md)

Out under the studio skylights, Chapter 10's charter gave Aster, Bram, and Cleo open skies (`UR-052`): private numerical compasses, voluntary alliances, and unthrottled tools with zero hidden managers or approval cages. Now push open the heavy iron-latched stage door at the back of the drafting hall and step into the amber-lit control booth—where **the honest stage crew** (the host runtime) keeps that freedom trustworthy without ever stealing a line.

A great stage crew practices a quiet, fiercely disciplined kind of heroism. While the spotlight stays out on the drafting tables, the crew holds the power steady, runs deterministic pocket-calculator math on Aster's **character compass** (her owned `18 → 12` numerical network) against today's situational **weather** (her active appraisal), lays *only* the pages she asked for from the **studio archive** or **community pegboard** onto her **clear workbench**, and logs whether the courier down on the street actually signed for Bram's parcel. Just as sacred is the oath posted above the booth console—what this crew *never* does: they never ghostwrite Cleo's lines backstage, never slip Dara's compass weights into Eli's slot when memory gets tight, and never print graduation certificates for lessons nobody lived through.

Without dictating a programming language, database engine, or folder layout, this backstage blueprint defines **what any conforming runtime must make possible and observable**. Watch one ordinary turn at the clear workbench travel from left to right across the console below:

- **Stage `1` (*On the Oak Bench*):** Lays out the colleague's **Active Character Compass** (current climate package such as `M1`, its `12` inclinations evaluated from today's weather, pinned by a character-use receipt), **Today's Open Commission** (verbatim brief and accepted changes, kept promises, user pause/stop controls, and fresh tool outputs or peer replies), and **Chosen Workbench Pages** (exact blueprint slices and pegboard jigs with attached active warnings intact—while the full warehouse stays on the shelves).
- **Stage `2` (*Thinking — Shared Reasoning Engine*):** Opens one direct wire to the **Shared Reasoning Engine** so the compass steers choices upstream *before* any plan is written.
- **Stage `3` (*Five Bench Checks + Step Forward*):** Returns one unified answer covering **`1` Today's craft** (action, reply, check, or open finding), **`2` Character care** (healthy `no-change`, patch, or revisit), **`3` Archive & pegboard** (save note, hang skill, or leave clean), **`4` Next compass state** (keep active compass or switch cleanly), **`5` Next clear workbench** (exact files or shelf search needed next), plus **`+` Step-forward choice** (*Keep digging · Wait on event · Stop*).
- **Stage `4` (*Honest Stage-Crew Gate*):** Checks all `5 + 1` answers, the current turn microphone, and exact file versions as an all-or-nothing whole—either taking the `valid` line to teal **Accepted → Ink & Run** (inking the durable **outbox** before dispatch, running chosen tools and delivering messages, and recording exact reality, glitches included, so real observed outcomes and receipts land cleanly on the next eligible workbench) or routing a `cut off` turn to rose **Cut Off / Malformed → Drop** (where zero half-sentences press a button, zero fake `'chose no-change'` cover-ups are invented, and user controls and cost logs stay live).

![One turn at the clear workbench: Active Character Compass, Today's Open Commission, and Chosen Workbench Pages flow through the Shared Reasoning Engine into Five Bench Checks plus Step-Forward Choice, checked whole at the Honest Stage-Crew Gate before Accepted → Ink & Run or Cut Off / Malformed → Drop.](../assets/decision-cycle.svg)

*Recording an intention is not executing it, and passing the stage-crew gate never guarantees wise judgment—the crew makes every handoff inspectable while leaving every choice at the workbench.*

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
| **Execution & recovery** | Validate all `5 + 1` bench checks at the stage-crew gate, ink intent to a durable outbox before dispatch, record exact reality, and reconcile post-crash uncertainty. | Let a half-sentence press a button, invent a fake `'chose no-change'` cover-up, or blindly replay an uncertain outside action. |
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

When someone leans over Aster's shoulder at 9:00 AM with a five-second question or asks her to verify one file she already knows how to check, the stage crew does not dim the house lights, summon Bram and Cleo into a committee hearing, or slide a three-page self-improvement dossier onto her oak bench. Aster answers in **one clean turn**—invoking a familiar tool directly, satisfying bench checks `2` (*Character care*) and `3` (*Archive & pegboard*) with one calm `'no-change'` line, and setting her pencil down—whereas silence, a timeout, or a crash never counts as a choice.

Keeping five-second errands weightless is the exact discipline that lets the same booth stretch effortlessly when a sprawling design commission arrives: Aster can invite Bram across the room, welcome Cleo's offer to test hallway circulation, spin up isolated background builds, and run multi-week character experiments without ever drowning everyday questions in ceremony.

---

## Migrate honestly—never fabricate past learning

Moving the studio into a renovated building at midnight means carrying every sketchbook, open promise, half-soldered prototype, pegboard warning, honest box label, and sleeping *"Stopped"* sign across the street intact—while refusing to hang fake trophies in the new lobby for competitions nobody ever entered. Trace the moving-day map below from left to right: inside **Arriving Colleagues & Existing State**, both an imported **Text-Profile Persona** and a **Continuing Numerical Colleague** cross the dashed amber **Truthful Stage-Crew Crossing**—guarding everything on the teal **Carried Across Intact** manifest while stopping every shortcut on the rose **Blocked at the Door** list—to arrive **Ready at the New Workbench** with an **Active Character Compass**, **Fact-Only Archive Indexes**, and **Fresh Six-Rung Proof Ahead**.

![Moving day without fake memories: Text-Profile Personas and Continuing Numerical Colleagues cross the Truthful Stage-Crew Crossing—carrying identity, bytes, promises, stops, and box labels intact while blocking fake maturity or hidden prompts—to stand Ready at the New Workbench.](../assets/migration.svg)

*Moving into a renovated studio establishes a clean starting baseline—real maturation still climbs the six-rung proof staircase in live work.*

- **Continuing numerical colleagues:** Carry their active character compass package, exact version lineage, lived archive, and open promises forward untouched. **Fact-Only Archive Indexes** and separate wrapper versus weight hashes are built strictly from real retained records, while unmeasured historical fields stay plainly marked `'unknown'`—never inflating maturity badges or backfilling side-by-side comparisons that never ran.
- **Text-profile or imported personas:** Cross the boundary when a host imports a prose bio or seed portrait into an explicit, truthfully attributed `18 → 12` starting compass (`M0`) bound exclusively to that owner. The original bio retires into the studio archive strictly as origin history—never whispering backstage as a second hidden prompt, and never rebranded as earned rungs on the six-rung proof staircase.
- **In-flight turns, sleeping stops, and fresh proof ahead:** In-flight turns keep their original schema, snapshot, and decision authority untouched. Pending outside actions, explicit stops (such as Cleo asleep under a red *Stopped* sign), user pauses, active warnings on shared pegboard skills, ten honest host and provider box labels, and unowned handoff gaps cross intact—never woken by a stray upgrade script, and always calling for fresh live checks whenever an import, upgrade, or reasoning-engine swap takes place.

---

*Knowing each crew member's job description on a calm afternoon is easy. The real test arrives in the split second when a power cord pulls out mid-click, two requests race for the same microphone, or a peer's reply slides under the door at the exact instant someone hooks up a 'Waiting' sign.*

**[← Chapter 10: The Studio Charter](../USER-REQUIREMENTS.md) · [Continue to Chapter 12: Twelve Split-Second Promises →](CONTRACTS.md)**
