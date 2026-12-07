# Design decisions

[Home](README.md) · [User requirements](USER-REQUIREMENTS.md) · [Design guide](design/README.md)

Imagine building a studio of ten continuing AI colleagues—methodical **Aster** (violet), bold **Bram** (blue), and warm **Cleo** (teal), alongside **Dara**, **Eli**, and neighbors `F`–`J`—who grow wiser across months of real work and social life. Almost immediately, you discover how easy it is to build a clever illusion instead. Nearly every familiar AI shortcut tempts you to stage the appearance of growth while quietly stripping agency away from the persona.

> **Architectural role:** Decisions `D01`–`D13` define the thirteen core architectural choices that turn the [user requirements](USER-REQUIREMENTS.md) of **AI Personas** into a coherent working system without falling into shallow illusions. Together they place each persona's `18 → 12` *character compass* ahead of the shared *reasoning engine* (general LLM), keep *studio archive* files and *community pegboard* skills cleanly separate from character weights, and cast the host runtime strictly as an *honest stage crew*.

![Dual-loop architecture connecting ordinary work and numerical character revision while keeping supporting resources separate.](assets/overview.svg)

*Follow the bridge between the blue top loop and teal bottom loop: revising a character compass matters only when those updated numbers return to steer future choices while keeping judgment in the persona's hands.*

---

## Thirteen architectural crossroads: what we chose and the traps we refused (`D01`–`D13`)

Picture three tempting mirages on a workshop whiteboard. Mirage one: a generic planner chooses every tool and floor-plan layout behind the curtain, then passes the finished answer through a style filter that paints "methodical Aster phrasing" over the last paragraph. Mirage two: **Bram** edits a rationale note or wrapper timestamp inside his model bundle, the outer package hash ticks upward, and a dashboard cheers that his inner *climate* matured while every weight stayed identical. Mirage three: **Cleo** finishes one awkward afternoon debate and wakes up the next morning rewired by an overnight gradient trainer she never asked for and cannot explain. Each row below marks a crossroad where we chose inspectable, persona-owned character over a shortcut that merely imitates growth.

| ID | Crossroad | What we chose | The trap we refused |
|---|---|---|---|
| **D01** | **Owned character compass** | Each persona owns a private numerical character package (`18 → 12` network) and version lineage from birth onward. | No faking live character with static text bios or shared team prompts, and never silently swapping one colleague's weights in for another's. |
| **D02** | **Compass before reasoning engine** | Evaluated numerical inclinations condition the shared *reasoning engine* (general LLM) *before* it weighs options or picks actions. | No cosmetic "voice filter" rewriting prose *after* a generic planner already decided—and no pretending the small compass network is a full LLM on its own. |
| **D03** | **Persona-authored literal patches** | The persona itself authors exact, literal weight patches; the *honest stage crew* (host runtime) validates structure and computes deterministic forward math. | No compulsory fine-tuning service, hidden gradient optimizer, or black-box parameter search rewriting a persona overnight. |
| **D04** | **End-to-end continual growth chain** | Connect real lived experience → behavioral hypothesis → literal weight candidate → matched comparison → adoption → later real-world outcomes. | Birth-turn setup alone, reflection diaries without weight effects, or raw "number of edits made" never count as maturation. |
| **D05** | **Pure numerical climate fingerprint** | Hash feature meanings, tensor shapes, and canonical *climate* weights separately from package timestamps, wrapper metadata, and prose notes. | Renaming a package or editing description prose never flips the numerical digest or poses as parameter learning. |
| **D06** | **Bound weather-and-compass receipts** | Bind every call to the exact active compass model, situational *weather* appraisal, evaluated inclination dials, and rendered prompt sent to the reasoning engine. | Stale cached dials—or numbers evaluated inside or after that same turn—can never be claimed as prior character influence. |
| **D07** | **Unforced, honest maturation** | Reasoned no-change, candid uncertainty, and deferring an edit until sharper evidence arrives are first-class, respected outcomes. | No ticking age clock, mandatory edit quota, "maximize every trait" target, or universal hardcoded maturity score. |
| **D08** | **Clear workbench & studio archive** | Personas search plain *studio archive* and *community pegboard* files via literal or regex cues and load only exact picks onto a *clear workbench*; saved files remain supporting assets. | No dumping entire catalogues into prompts, no hidden semantic recommender choosing behind the scenes, and no secret second personality store in notes. |
| **D09** | **Voluntary studio cooperation** | General-purpose colleagues team up through voluntary invitations and revisable local agreements while uninvolved neighbors live their own lives. | No permanent manager persona, fixed job classes, compulsory critic seat, or dragging all ten studio neighbors into mandatory group votes. |
| **D10** | **Honest stage crew & atomic recovery** | Validate every ordinary turn as one atomic whole, fence stale state, dispatch external actions through a durable outbox, and reconcile crashes explicitly. | No firing off half of a broken response (partial-prefix dispatch), replaying stale pre-edit authority, or forging fake execution receipts. |
| **D11** | **Continuous personhood across edits** | Adopting updated compass weights carries forward every active promise, history, peer relationship, user control, and paused or stopped task intact. | Activating a new model never silently restarts a stopped task, wipes clean past failures, or fabricates memories of unlived experience. |
| **D12** | **Six-rung proof staircase** | Keep source review, mechanism checks, and the *six-rung proof staircase* (numbers → function → supply → behavior → helpful outcome → transfer) distinct. | External papers, architectural diagrams, and design prose never substitute for live behavioral evidence—and evaluation never gates or restricts persona inquiry. |
| **D13** | **Single authoritative, illustrated specification** | Give every system mechanism one clear authoritative specification paired with plain-English stories and custom visual diagrams. | No conflicting duplicate rules across subsystems, and no opaque jargon walls that shut out non-specialists. |

---

## One unified architecture

Move from [User requirements](USER-REQUIREMENTS.md) through the five [Design guide](design/README.md) chapters into [System contracts](implementation/CONTRACTS.md), [Worked examples](examples/WORKED-EXAMPLES.md), [Acceptance criteria](evaluation/ACCEPTANCE.md), and the [Glossary](GLOSSARY.md), and every piece locks into the same system. Private numerical identity, continual development, selective *clear workbench* context, voluntary collaboration, unrestricted execution, stage-crew contracts, and empirical evaluation fit together without hidden shadow subsystems, secret prompt overrides, or behind-the-curtain planners steering personas out of sight.

Throughout this architecture, product requirements set the destination while engineering mechanisms define clear, observable guarantees. Mechanisms such as development agendas (`D04`) for tracking open growth hypotheses or pure numerical digests (`D05`) separating *climate* weights from package metadata exist to protect those guarantees rather than to lock builders into one storage engine. Two independent runtimes can organize files or databases differently under the hood so long as both preserve the exact same observable stage-crew contracts.

---

## Three honest bets only live runs can settle

A trustworthy blueprint tells you plainly where logic settles a rule and where an architectural bet still has to earn its stripes in live runs with real tasks:

1. **Direct numerical authoring on the compass:** Having **Bram** write literal patches to his `18 → 12` *character compass* keeps every change transparent, inspectable, and unmistakably his own—with no black-box optimizer in the middle. What paper alone cannot guarantee is how consistently a *reasoning engine* will pick well-calibrated weight magnitudes across messy real-world experiences without overshooting or nudging the wrong connection.
2. **Expressiveness of the twelve inclination dials:** Condensing each forward pass into twelve named behavioral inclinations keeps the bridge from situational *weather* and enduring *climate* into general LLM reasoning legible and auditable turn by turn. Even so, twelve dials might prove too coarse for subtle personal quirks, or a strong general LLM might occasionally nod politely at small inclination shifts while falling back on default habits.
3. **Comparison overhead and clean rollback:** Running matched side-by-side checks before adopting a candidate weight patch catches regressions before **Aster** or **Cleo** accidentally blunts an existing strength—at the real cost of extra inference calls, tokens, and wall-clock latency.

Because only live runs can settle those three questions, we built candor and reversibility straight into daily studio life: unvarnished stage-crew receipts, first-class reasoned no-change, explicit limitation notes, and clean rollback whenever an edit disappoints. If future live evidence shows that twelve dials or direct weight patches fall short, we will revise the design openly rather than smuggling hidden fixes behind the curtain.

---

## Core architectural boundaries

- **Character weights versus supporting files:** Enduring character lives exclusively inside each persona's owned `18 → 12` numerical compass (`D01`, `D05`), while domain notes, histories, tools, and shared *community pegboard* skills remain supporting assets in the *studio archive* (`D08`). Saving a file never silently rewires character, and revising weights never fabricates lived memories.
- **Uncaged execution with an honest stage crew ([UR-052](USER-REQUIREMENTS.md#no-application-limits-or-safety-gates)):** Application quotas, tool-approval popups, safety envelopes, and epistemic thought-fences stay completely off. At the same time, persona ownership, atomic state integrity (`D10`), honest source attribution, and immediate user stop or pause controls remain rock-solid.
- **Transparent observation and clean rollback:** Every turn records bound compass receipts (`D06`) and unvarnished execution outcomes, and every adopted weight patch preserves version lineage and personhood continuity (`D11`) so a persona can observe real consequences and roll back cleanly whenever an edit regresses.
