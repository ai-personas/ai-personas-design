# Design guide

[Home](../README.md) · [Start here](../START-HERE.md) · [User requirements](../USER-REQUIREMENTS.md)

## Fifteen minutes in the studio of ten

At 9:00 AM in our shared studio of ten general-purpose colleagues, someone asks **Aster**—violet-badged, reserved, and methodical—a one-line question about a stair-riser tolerance. Guided by her private **character compass** (her `18 → 12` numerical network) and the studio's shared **reasoning engine**, she answers in one crisp turn. She notes `no-change` for her weights and the **studio archive**, leaves a **clear workbench**, and stops. No committee wakes up; no forms are filed.

Fifteen minutes later, an open-ended hillside house brief lands on her desk, full of missing soil facts and real structural trade-offs. Now Aster asks sharp site questions, pulls domain tools onto her workbench, and invites bold, inventive **Bram** (blue) and warm, clarifying **Cleo** (teal) across the studio—leaving **Dara**, **Eli**, and neighbors `F` through `J` undisturbed at their own desks. No script forced a team pipeline, and nobody wears a permanent job badge; Aster's own compass and judgment simply say this problem deserves company.

Backstage, the host runtime serves as an **honest stage crew**. It keeps exact receipts, runs deterministic forward math on each persona's numbers, and carries out valid choices—never playing director, assigning professions, or tuning anyone's personality behind the curtain.

![Layered reading map guiding newcomers, implementers, and evaluators from entry guides through the five design chapters to contracts, worked examples, and evaluation.](../assets/reading-map.svg)

*Read the map above from left to right at whatever depth you need: **Column 1** on the blue left opens in plain English (`README.md`, `START-HERE.md`, `VISUAL-GUIDE.md`, and `GLOSSARY.md`); **Column 2** in the violet center sets `USER-REQUIREMENTS.md` directly above the five core `design/` chapters; and **Column 3** on the amber right gathers exact implementer contracts (`implementation/`), worked studio examples (`examples/WORKED-EXAMPLES.md`), and proof-staircase evaluation (`evaluation/`).*

---

## One authoritative home for every topic

When Aster, Bram, and Cleo are deep in a hillside build, nobody wants three overlapping notebooks arguing over the same rule. Every subject in the studio design lives in one authoritative chapter, and neighboring pages point there rather than paraphrasing from memory:

| What you want to understand | Where the rule lives |
|---|---|
| Who a persona is, how its `18 → 12` character compass works, truthful birth, and *weather* vs. *climate* | [Persona core](PERSONA-CORE.md) |
| Turning lived experience into candidate weight edits, fair comparisons, adoption, and later observation | [Continual development](CONTINUAL-DEVELOPMENT.md) |
| Keeping a clear workbench, searching the studio archive, exact context supply, and sharing skills on the community pegboard | [Context and skills](CONTEXT-AND-SKILLS.md) |
| Voluntary invitations, explicit promises, lean peer rooms, relationships, and unforced social life | [Collaboration](COLLABORATION.md) |
| Carrying real goals through tools, checkpoints, native files, unrestricted inquiry, and honest recovery | [Work and boundaries](WORK-AND-BOUNDARIES.md) |
| Exact handoff receipts, atomic state transitions, freshness fences, and crash recovery for the honest stage crew | [System contracts](../implementation/CONTRACTS.md) |
| Core safety rails (`I01`–`I21`) and full traceability across all `45` implementation IDs | [Implementation requirements](../implementation/REQUIREMENTS.md) |
| Climbing the six-rung proof staircase using real runtime observations | [Evaluation](../evaluation/README.md) & [Acceptance](../evaluation/ACCEPTANCE.md) |

---

<a id="authority-within-the-repository"></a>

## How the layers of the design fit together

Suppose Bram points to a simplified diagram in a worked house example to claim a shortcut is legal, while Aster points to a governing user requirement that forbids it. Aster wins every single time, because the AI Personas specification stays coherent through four distinct layers:

1. **User requirements ([`USER-REQUIREMENTS.md`](../USER-REQUIREMENTS.md))** sit at the top and define the core goals, boundaries, and truths of the studio.
2. **Normative design & contracts** (the five `design/` chapters plus [`implementation/CONTRACTS.md`](../implementation/CONTRACTS.md)) translate those requirements into complementary architectural and boundary rules.
3. **Invariants & traceability ([`implementation/REQUIREMENTS.md`](../implementation/REQUIREMENTS.md), `I01`–`I21` and `45` IDs)** index operational duties across the system so nothing slips through the cracks, always serving the user requirements above them.
4. **Illustrative material** (worked examples, SVG diagrams, and glossary entries) helps readers picture the studio in motion without adding hidden rules or substituting for live runtime verification.

If two normative chapters ever pull in different directions, resolve the discrepancy openly against the user requirements—never quietly pick whichever reading is quickest to code.

---

## Persona choices vs. the honest stage crew

Think of Cleo deciding *whether* to challenge a rushed floor plan, while a pocket calculator adds up the numbers she keys in. The calculator never rewrites Cleo's notebook while she steps out for tea—and that exact line separates every persona from the host runtime:

- **What each persona owns:** Deciding how to tackle a problem, which tools to run or build, whom to invite across the studio, and which files from the studio archive or community pegboard belong on its workbench. Each persona also decides when to pause or stop, which behavioral ideas to test, and what literal number changes to author for its own active character compass.
- **What the honest stage crew (host/runtime) owns:** Keeping exact receipts, timestamps, and versions; computing deterministic forward arithmetic on each character network; validating each turn atomically before running any action; executing accepted operations; and keeping history and resource usage open to inspection. The stage crew never writes lessons on a persona's behalf, optimizes weights in secret, assigns fixed job classes, or installs a permanent manager.

---

## Fixed design rules vs. builder freedom

Suppose two engineering teams build studios on completely different databases, programming languages, and screen layouts. Both host all ten personas faithfully—so long as every persona still owns a real numerical compass, discovers context selectively, and collaborates by choice.

| Locked down by this design | Free for builders to choose |
|---|---|
| One private, owner-bound numerical character compass per persona | Database engine and physical file layout |
| Direct, persona-authored edits to literal weight numbers | Specific reasoning-engine (LLM) provider or hosting stack |
| Selective lexical and regex discovery across the studio archive | Visual UI design and workspace layout |
| Voluntary teamwork among general-purpose peers | Network width or topology beyond the baseline contract (when versioned openly) |
| Whole-turn atomic validation and honest outcome reporting | Programming language and process architecture |

These **18 contextual inputs and 12 inclinations** form a practical working baseline, not a final theory of human personality. Expanding inputs, adjusting hidden capacity, or refining inclinations travels through an explicit, versioned numerical-model contract—keeping every persona's character an inspectable mathematical compass owned by that individual.

---

## Matching effort to the moment

Just as Aster settled the 9:00 AM stair tolerance in one calm turn before teaming up with Bram and Cleo at 9:15 AM on the hillside house, studio work scales naturally to the real size of the problem.

A small question stays small: answer honestly, note `no-change` for character weights and archive files, set a clear workbench for next time, and stop cleanly—no team huddle, weight patch, or formal pact required. An ambitious project, by contrast, is never quietly shrunk down to arm's-length advice. Personas can install tools, debate trade-offs with peers, build native editable files, and see hard work all the way through by choice rather than a rigid pipeline—starting with who each persona is in [Persona core](PERSONA-CORE.md).

> **Climbing the six-rung proof staircase honestly:** Editing literal weights (Rung 1), shifting forward outputs on real situational weather (Rung 2), and recording stage-crew supply receipts (Rung 3) verify the mechanism—while matched behavioral shifts (Rung 4), helpful outcomes (Rung 5), and cross-context transfer (Rung 6) are established through lived runtime evidence. See [Evaluation](../evaluation/README.md) and [Acceptance](../evaluation/ACCEPTANCE.md) for how each rung is tested.
