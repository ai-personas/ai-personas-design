# Visual guide: a picture-book tour of AI Personas in four acts

[Home](README.md) · [Start here](START-HERE.md) · [Design guide](design/README.md) · [Glossary](GLOSSARY.md)

Before you read a single contract table, you can watch the entire life of an AI persona unfold across fifteen connected illustrations. Meet our recurring studio of ten neighbors: reserved, methodical **Aster** (violet), bold, inventive **Bram** (blue), and warm, clarifying **Cleo** (teal), alongside **Dara**, **Eli**, and neighbors `F` through `J`. Together they show how a persona is born behind a closed curtain, consults its numerical *character compass*, lays exact pages onto a *clear workbench*, teams up voluntarily, recovers cleanly from crashes, and climbs the *six-rung proof staircase*.

Every drawing below is a standalone, editable SVG architectural blueprint paired with the chapter that governs its rules. Read these figures as honest X-rays of how choices, boundaries, and failure paths fit together—not as UI screenshots, rigid task scripts, or proof that a live runtime run has already certified every behavioral claim.

## Color & symbol legend

Every diagram pairs icons, borders, badges, and plain-English labels so meaning never rests on color alone, while six recurring tones help you spot each domain at a glance:

| Tone | Domain meaning in the studio |
|---|---|
| **Indigo / Violet** | Owned numerical *character compass*, literal weights (*climate*), and private identity |
| **Cobalt Blue** | Shared *reasoning engine* (LLM), ordinary decisions, active work, and execution |
| **Emerald / Teal** | Lived experience, situational appraisals (*weather*), social dialogue, and learning |
| **Warm Amber** | Validation shields, contracts, receipts, adoption gates, and evidence checks |
| **Cool Slate** | *Clear workbench* files, *studio archive* records, *community pegboard* skills, and host storage |
| **Rose / Crimson** | Failures, conflicts, explicit stops, rollbacks, and hard architectural firewalls |

---

## Act I: Who a Persona Is (Figures 1–4)

Our tour begins inside a persona's core identity: how private numerical character steers daily reasoning without ever melting into a shared hive mind, a fake backstory, or a passing mood.

### 1. The whole loop

[![Dual-loop architecture showing ordinary work and social activity connected to persona-authored numerical character revision, with supporting resources kept separate.](assets/overview.svg)](assets/overview.svg)

Picture one persona's life as two stacked horizontal tracks running at completely different speeds. Upstairs in the blue **Ordinary Activity** lane, violet **Own Numerical Character** (`18 → 12` *character compass*) sends inclinations into blue **Reason & Choose** (the *reasoning engine*) before teal **Act, Interact & Observe** records real-world consequences. Tucked neatly beneath the reasoning card sits the slate **Supporting Resources & Skills** folder, keeping saved facts and guides separate from character weights. Only when real consequences expose a behavioral pattern does the story drop into the teal **Continual Development** lane below. Moving right to left through teal **Interpret Experience**, violet **Author Literal Weight Patch**, and amber **Compare & Adopt**, an adopted revision climbs back upstairs. Along the floor, a dashed slate **Valid Exit: No Change or Concrete Deferral** box and a rose **If Later Live Behavior Regresses** card keep revision optional and reversible. → [README](README.md)

---

### 2. One character model per persona

[![Three isolated persona swimlanes owning private numerical models, histories, and decisions above a shared reasoning LLM and shared skill library.](assets/identity.svg)](assets/identity.svg)

Step into the studio and look at **Aster** (violet, `Reserved · methodical`, Epoch 2), **Bram** (blue, `Open · exploratory`, Epoch 1), and **Cleo** (teal, `Warm · clarifying`, Epoch 3) standing in three private vertical swimlanes. Dashed rose walls with crisp red `≠` badges separate their lanes. Inside each lane, the persona holds an owner-bound *character compass* (`M_A`, `M_B`, `M_C`), a locked slate **Own duties & history** box, and sole authority over **Own Decision Call**. Now follow the arrows crossing the dashed slate **Shared Infrastructure · No Shared Identity** horizon below. Three solid `M_A`, `M_B`, and `M_C bound` arrows call the blue **Shared Reasoning LLM**, while a dashed slate `selective read` arrow browses the **Shared Supporting Resources & Skills Library** (the *community pegboard*). Neighbors share infrastructure and practical know-how without ever blending weights or reporting to a hidden central manager. → [Persona core](design/PERSONA-CORE.md)

---

### 3. A truthful beginning

[![Two-phase initialization timeline from attributed OCEAN/VAD seed through candidate creation and coherent adoption into continuing life.](assets/birth.svg)](assets/birth.svg)

How is a persona born without smuggling in fake memories or secretly tailoring its personality to its first assignment? Look at the tall amber **Adoption Gate** standing like a shield between two very different rooms. Inside violet **Phase 1 · Initialization** on the left, all task requests and peer messages stay withheld behind the curtain. There, a slate **Attributed Starting Profile (Seed)** of OCEAN and VAD tendencies (Card 1) passes through violet **Initial Reasoning Call Authors Numbers** (Card 2) and deterministic `forward eval` math to form an amber **Inactive Starting Candidate (`M0`)** (Card 3). Crossing the amber gate binds Epoch 1 and retires the seed to origin history so it never lingers as a second hidden prompt. Only in blue **Phase 2 · Continuing Life** on the right does the persona meet its blue **First Ordinary Invitation** (Card 4) and freely choose whether to accept. From there, teal **Work, Social Life & Real Consequences** (Card 5) feeds violet **Continuing Identity (`M0 → M1 → M2`)** (Card 6) without ever resetting back to the seed. → [Persona core](design/PERSONA-CORE.md#2-a-truthful-beginning)

---

### 4. Inside the numerical model

[![Schematic of the 18-input, 12-output character network contrasting a temporary appraisal shift against a durable literal weight revision.](assets/numerical.svg)](assets/numerical.svg)

Open the violet casing across the top half of this schematic to watch situational *weather* meet durable *climate*. On the left, teal **18 Contextual Inputs (`v`)** enter as `(value, known)` pairs. Check the three sample pills closely: solid teal and blue dots mark known readings (`uncertainty = (0.60, known=1)` and `neutral = (0.00, known=1)`), whereas a hollow slate ring inside a dashed pill marks `unknown = (0.00, known=0)`. That `Unknown ≠ Known Neutral` rule keeps "I checked and things are calm" cleanly distinct from "I have not checked yet." In the center, the *honest stage crew* runs pure forward math (`h = ReLU(Uv + c)` and `y = tanh(b + Wv + Vh)`) through **Owner's Literal Parameters (`U, c, b, W, V`)**. On the right, blue **12 Inclination Outputs (`y`)** tip between `−1` and `+1`, shown across six sample bars from Exploration to Warmth plus six more listed below. Underneath, compare the twin panels: teal **Panel A (`Situational Appraisal Shift`)** recomputes temporary *weather* across fixed `M0` weights. Violet **Panel B (`Literal Parameter Revision`)** holds the appraisal fixed to edit `M0 → M1` *climate* and verify `Package Hash ≠ Numerical Digest ≠ Forward Output Diff`. → [Persona core](design/PERSONA-CORE.md#3-inside-the-small-numerical-character-model) · [Continual development](design/CONTINUAL-DEVELOPMENT.md)

---

## Act II: Daily Work, Memory & Teamwork (Figures 5–9)

Once a persona is alive in the studio, how does it think through a busy afternoon, refine a habit, keep its desk uncluttered, collaborate with neighbors, and tell a partial checkpoint apart from finished work?

### 5. Anatomy of an ordinary decision

[![Pipeline from bound character, work state, and selected support through LLM reasoning into five explicit responsibilities and atomic validation.](assets/decision-cycle.svg)](assets/decision-cycle.svg)

Trace one ordinary turn from left to right when Aster or Bram steps up to act. Inside `1 · Exact Inputs Supplied` on the left, violet **Bound Character State**, blue **Mandatory Work State**, and slate **Selected Support** converge into the blue **Direct Provider LLM Call** (`2 · Reasoning`), letting inclinations shape judgment *before* any action is written. That call authors the dark-header **Complete Decision Envelope (`5 + 1`)** in the center: (1) **Current work**, (2) **Character maintenance**, (3) **Resource maintenance**, (4) **Next character state**, and (5) **Next supporting context**, plus the teal `+` choice of **Explicit continuation**. Follow the arrow right into the amber **4 · Atomic Validation** card. When coverage, epoch, and base versions are `valid`, execution flows down into teal **Accepted → Execute** and loops back along the floor (`Observed consequences & receipts feed the next eligible decision`). When `invalid`, the dashed rose branch routes to **Invalid / Failed → Reject** so half-broken prefixes and fabricated "no-change" defaults never slip through. → [System contracts](implementation/CONTRACTS.md)

---

### 6. From experience to lasting development

[![Continual development lifecycle from real experience and causal interpretation through no-change/deferral exits, literal patching, matched comparison, activation, and live observation.](assets/development.svg)](assets/development.svg)

Lasting growth starts with honest diagnosis, not compulsive self-editing. Follow the top row from teal **Real Experience** (Card 1) into teal **Causal Interpretation** (Card 2), where two dashed slate exits branch straight down. **Close: No Change** handles faulty tools or missing facts, while **Defer on Agenda** parks an open question with a concrete revisit trigger. Only when a behavioral question is genuinely `warranted` does the persona author a violet **Literal Weight Patch** (Card 3) and test it inside amber **Matched Comparison** (Card 4), complete with a dashed rose `not better` off-ramp to **Reject Candidate**. An `inspected & chosen` patch drops down to the bottom row moving right to left. Violet **Operation-Free Adoption** (Card 5) switches the binding atomically and flushes cached evaluations across all tasks, backed on the bottom right by the rose **Explicit Ancestor Rollback** card. From Card 5, `next calls` enter blue **Live Follow-Up Observation** (Card 6), which loops `new live evidence` straight back up to Card 1 so real life—not adoption alone—judges the change. → [Continual development](design/CONTINUAL-DEVELOPMENT.md)

---

### 7. Selective context without catalogue dumping

[![Two-zone architectural boundary keeping the bulk file, tool, skill, and history catalogue outside the provider request while persona-chosen searches and exact references cross selectively.](assets/context.svg)](assets/context.svg)

Nobody does sharp work when an entire warehouse of binders is dumped onto their desk before every thought. Down the center runs the dashed blue **Selective Boundary**, keeping slate **Host Storage** on the left—**Supporting Files & Working Notes**, **Shared Skills Library (`UR-053`)**, **Tool Definitions & Schemas**, and **Lifetime Experience & Archive**—quietly outside the prompt. To bring material onto its *clear workbench*, a persona crosses that line in one of two ways. The upper blue **Fast Path: Known Reference** loads an already-known revision directly, whereas the lower teal **Targeted Discovery Path** runs literal or regex queries, scans metadata leads, and picks exact bodies or byte ranges with warnings. Underneath both bridges, an amber refusal note insists that provider context limits return labeled pointers rather than silent trimming. Inside blue **Next Provider Request** on the right, violet **Active Numerical Character**, blue **Mandatory Current State**, and slate **Selected Exact Support + Warnings** sit above an amber **Exact Supply Receipt** auditing every byte actually exposed. → [Context and skills](design/CONTEXT-AND-SKILLS.md)

---

### 8. Voluntary, flexible collaboration

[![Spatial collaboration diagram showing three personas voluntarily coordinating on a shared need while seven other available personas remain uninvolved.](assets/collaboration.svg)](assets/collaboration.svg)

Walk onto the studio floor when a blue **Originating Need** arrives at the upper left, preserved verbatim without hidden job-title routing. Upstairs inside the blue **Active Collaboration Subset**, violet **Aster (Addressed)** (`A`) clarifies scope and invites help, blue **Bram (Invited & Accepted)** (`B`) independently accepts a concrete slice to test bold alternatives, and teal **Cleo (Volunteered)** (`C`) offers a clarifying trade-off review. Each neighbor iterates leanly inside a `Personal workspace · lean iteration` pill before merging milestone progress into the warm amber **Shared Milestone Integration & Versioned Agreements** card below them. Now drop your eyes to the dashed slate **Other Available Personas in the Community** box across the bottom: **Dara** (`D`), **Eli** (`E`), and neighbors `F` through `J` stay peacefully uninvolved, with zero compulsory calls or all-persona votes. Beneath them, the amber floor banner states the studio rule in five crisp distinctions: `Creation ≠ Invitation ≠ Membership ≠ Accepted Commitment ≠ Useful Result`. → [Collaboration](design/COLLABORATION.md)

---

### 9. Work fulfillment, checkpoints, and stopping

[![Judgment flow from original need and artifact inspection into character-shaped choices: iterate past a partial checkpoint, wait on a dependency, deliver an exact assembly, or stop honestly.](assets/completion.svg)](assets/completion.svg)

Finishing a convenient sub-step or hitting a missing tool is a checkpoint, never a license to quietly shrink the user's goal and declare victory. Follow the horizontal spine on the left from blue **Original Need** (Card 1) through blue **Work & Inspect** (Card 2)—opening and testing real artifacts rather than trusting file existence—into the central amber **3 · Sufficiency Judgment** hub. Directly overhead, violet **Owned Character Model** pours Persistence, Exploration, and Initiative (`shapes judgment`) into that evaluation. From the amber hub, four distinct choices fan out on the right. Teal **Iterate Past Partial Checkpoint** loops back across the top (`continue purposeful work`) into Card 2 to pivot hypotheses or install a tool, while amber **Wait on Real Dependency** names an external wake condition and keeps unblocked work moving. Blue **Deliver Coherent Assembly** binds exact artifact versions and open gaps, keeping a dashed blue `Optional later voluntary revisit (or explicit resume)` loop back to Card 1. Finally, rose **Stop Honestly** records unfinished duties plainly so stray messages or restarts cannot silently resume work. → [Work and boundaries](design/WORK-AND-BOUNDARIES.md)

---

## Act III: Crash Safety, Proof & Transfer (Figures 10–12)

What happens when the power flickers mid-command, or when someone claims a persona "grew wiser" after a week of projects? Here the *honest stage crew* enforces crash-safe ledgers, strict evidentiary rungs, and clean bridges between work and social life.

### 10. Transactional execution and honest recovery

[![State transition diagram from freshness-checked decision through atomic commit and single dispatch to confirmed results, pre-dispatch failures, or post-dispatch reconciliation.](assets/recovery.svg)](assets/recovery.svg)

Watch how the *honest stage crew* keeps external actions safe when networks drop or servers restart mid-turn. Across the top row, a turn first passes violet **Current Decision & Freshness Fence** (Card 1) so stale holders cannot overwrite newer state. Once `valid`, its state and outside plans are written all-or-nothing into amber **Atomic Commit + Outbox Intent** (Card 2) and marked `saved` *before* blue **Dispatch Once (Observed Execution)** (Card 3) touches the outside world. Below, reality separates into three horizontal lanes. Teal **Lane A (`Confirmed Outcome`)** records exact observations to feed the **Next Eligible Persona Decision**, while amber **Lane B (`Pre-Dispatch or Transport Failure`)** logs timeouts or invalid outputs via slate **Record Failure (Zero Fake No-Change)** before any **Fresh Recovery Attempt**. Across the bottom, dashed rose **Lane C (`Crash or Missing Receipt After Dispatch`)** flags rose **Unknown Outside Effect**, requiring amber **Reconcile Against Real Destination** before the persona makes a violet **Fresh Decision With True State**. → [System contracts](implementation/CONTRACTS.md)

---

### 11. Six levels of maturation evidence

[![Ascending six-rung evidence staircase from changed parameter values through functional diff, actual supply, changed behavior, useful outcome, and cross-context transfer.](assets/evidence.svg)](assets/evidence.svg)

Climb the **six-rung proof staircase** from bottom-left to top-right to see how this architecture separates wishful storytelling from verified growth. At the base, violet Rung 1 (**Numbers Changed**, `M02`) and Rung 2 (**Function Changed**) confirm that canonical weights and forward inclination outputs actually moved. In the middle, amber Rung 3 (**Actually Supplied**, `M08/M17`) and blue Rung 4 (**Behavior Changed**, `B04`) prove through receipts and matched runs that the updated compass reached the LLM and shifted choices. At the summit, teal Rung 5 (**Outcome Helped**) and Rung 6 (**Benefit Transferred**, `B09`) establish real value in today's work and later arenas. Red `≠` circles guard every upward step so passing one rung never implies the next. At the right end of each rung, rose `× Not...` pills rule out common mirages—from a metadata hash, inactive weight, or UI chart to self-report, wordier prose, or one lucky task. As the slate **Why Six Rungs Matter** guide at the upper left notes, code review can audit Rungs 1–3, matched runs test Rung 4, and only live work earns Rungs 5–6. → [Evaluation](evaluation/README.md) · [Acceptance](evaluation/ACCEPTANCE.md)

---

### 12. Transfer between work and social life

[![Bridge diagram connecting Work and Social arenas via owned conditional parameters at top and reusable supporting skills at bottom.](assets/transfer.svg)](assets/transfer.svg)

Suppose Bram or Cleo learns during a candid peer critique to surface hidden premises early—how does that habit help months later on an unfamiliar build without pasting old chat logs into every prompt? This bridge diagram connects two worlds across two strictly separated spans. On the left, the blue **Work Arena** moves from **Earlier Project Experience** (a 4-bedroom house or 5 W circuit) to **Later Different Domain** (a skyscraper or 3D printer). On the right, the teal **Social & Collaboration Arena** moves from **Conversation & Critique** to **Later Peer & Human Work**. High overhead, the solid violet **Character Transfer Channel (`M0 → M1`)** carries **Owned Conditional Parameters** across contexts even when earlier conversations are nowhere in the prompt. Underneath, the dashed slate **Supporting Assets & Skills (Separate)** channel carries checking scripts, CAD guides, formulas, and relationship notes through selective discovery and the *community pegboard* (`UR-053`). Along the floor, four outcome cards—teal **Helpful Transfer**, slate **No Effect**, rose **Harmful Overgeneralization**, and amber **Missed Discovery Cue**—keep every transfer evaluation honest. → [Worked examples](examples/WORKED-EXAMPLES.md)

---

## Act IV: Honest History & Finding Your Way (Figures 13–15)

Our closing act steps back to look at long-term stewardship: how personas import profiles or cross architectural upgrades without rewriting their past, how product goals and architecture stay distinct from live behavioral proof, and where to turn next in the design.

### 13. Evolution and migration without invented history

[![Migration boundary moving text-profile personas and existing numerical personas to the current target while preserving history and blocking fabricated maturity.](assets/migration.svg)](assets/migration.svg)

Importing a persona or upgrading a studio's architecture should never give its residents amnesia—or award them a fake diploma for lessons they never lived through. Inside slate **Existing & Legacy States** on the left sit both a slate **Text-Profile Persona** (a text-only profile or bio imported into an explicit, attributed numerical start, with the original profile kept as origin history only) and a violet **Existing Numerical Persona** carrying active lineage and pending decisions. Crossing the dashed amber **Explicit Transition Boundary** in the center splits what must survive from what is forbidden. The upper teal **Preserved Intact** card carries forward stable identity, original bytes, active commitments, and user stops. Beneath it, the rose **Never Fabricated or Altered** card blocks backfilled learning, text profiles acting as a second character store, silent resumption of stopped work, or rebranding unverified history as proven growth. Inside blue **Current Target State** on the right, each persona runs from a violet **Active Numerical Package** (`18 → 12` baseline) and blue **Fact-Only Derived Indexes**, while an amber **Fresh Evidence Required** card marks the representation switch as a clean new baseline rather than proof of maturation. → [Implementation guide](implementation/README.md) · [Deployment decisions](implementation/DEPLOYMENT-DECISIONS.md)

---

### 14. Architecture and proof layers

[![Four-pillar architecture separating Product Goals, Architecture & Contracts, Mechanism & Theory, and Live Behavioral Proof, with an explicit barrier blocking shortcut maturation claims.](assets/sources.svg)](assets/sources.svg)

Four tall pillars stand side by side here so nobody mistakes a crisp architectural diagram or an intriguing research paper for proof that a persona has already grown wiser in real life. On the left, blue Pillar 1 (**1 · Product Goals**, `UR-001 – UR-054`, *Defines what personas do*) defines continuing general-purpose colleagues with owned numerical character, voluntary teamwork, and unrestricted craft (`UR-052`) (*Sets the target*). Next to it, violet Pillar 2 (**2 · Architecture & Contracts**, `I01–I21 · D01–D13`, *Specifies system design*) brings together the five core design chapters and stage-crew contracts showing how identity, growth, context, teamwork, and recovery fit together (*Specifies how*). To their right, amber Pillar 3 (**3 · Mechanism & Theory**, `Math · Research`, *Checks parts & hypotheses*) verifies that compass math, patches, receipts, and recovery paths run accurately while outside research motivates bounded hypotheses only (*Checks parts*). Teal Pillar 4 (**4 · Live Behavioral Proof**, `M01–26 · B01–12 · X01–06`, *Proves real maturation*) gathers actual live work and social runs, character-use receipts, blind twin tests, and inspected deliverables up the six-rung staircase (*Proves behavior*). Spanning the floor beneath all four columns sits the wide dashed rose firewall—**NO SHORTCUT FROM DESIGN SPECS, DIAGRAMS, OR PAPERS TO "THIS PERSONA MATURED"**—insisting that a requirement ID, architecture diagram, research citation, or mechanism check never substitutes for live observed behavior, while failures, versions, evaluation boundaries, and private user data and credentials stay protected across every run. → [User requirements](USER-REQUIREMENTS.md) · [Traceability](implementation/REQUIREMENTS.md) · [Evaluation](evaluation/README.md)

---

### 15. Repository reading map

[![Layered navigation map guiding newcomers, builders, and evaluators from entry guides through the five core design chapters to contracts, worked stories, and evaluation.](assets/reading-map.svg)](assets/reading-map.svg)

Think of this closing figure as the floor directory hanging in the studio entryway, arranged in three columns from quick orientation to deep verification detail. In blue **1 · Start Here (Plain English)** on the left, newcomers can get oriented in minutes through `README.md`, `START-HERE.md`, this `VISUAL-GUIDE.md` tour, and `GLOSSARY.md`. Arrows lead into violet **2 · Governing Intent & Five Design Chapters** in the center, where `USER-REQUIREMENTS.md` sits at the top as highest human authority above the five `design/` chapters (`PERSONA-CORE.md`, `CONTINUAL-DEVELOPMENT.md`, `CONTEXT-AND-SKILLS.md`, `COLLABORATION.md`, and `WORK-AND-BOUNDARIES.md`). From there, three arrows fan into amber **3 · Contracts, Examples & Evidence** on the right depending on your mission: amber **For Implementers** (`implementation/README.md & CONTRACTS.md`, `implementation/REQUIREMENTS.md`, and `implementation/DEPLOYMENT-DECISIONS.md`), teal **Concrete Walkthroughs** (`examples/WORKED-EXAMPLES.md`), or slate **Evaluation & Decisions** (`evaluation/README.md & ACCEPTANCE.md` and `DESIGN-DECISIONS.md`). → [Design guide](design/README.md)

---

## Reading the diagrams

All fifteen vector illustrations above are accessible, color-independent architectural maps—combining embedded titles and descriptions with icons, borders, and plain-English labels—paired directly with the chapters that govern each part of a persona's life. Because an illustration explains how mechanisms and boundaries fit together rather than certifying outcomes on its own, every live behavioral claim is always tested through [Evaluation](evaluation/README.md).
