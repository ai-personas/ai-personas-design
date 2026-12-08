# Chapter 14 · Twenty-one unbreakable guardrails and the builder's checklist

[← Chapter 13: Ten Honest Labels](DEPLOYMENT-DECISIONS.md) · [System contracts](CONTRACTS.md) · [Next: Chapter 15 →](../evaluation/README.md)

## Why blueprints, soldered pipes, and running water are three different things

The ten honest box labels from [Chapter 13](DEPLOYMENT-DECISIONS.md) give builders wide freedom over machinery. One studio can run on SQLite and local GPUs under a single desk; another can span Postgres replicas, cloud APIs, and heavy simulation clusters. Yet swaps in hardware and storage never shake what lives inside, because **21 architectural invariants (`I01`–`I21`)** and **45 builder responsibilities** hold the studio floor steady beneath every deployment box.

Before walking that final backstage checklist, pause at the trap that snares almost every ambitious AI project. Picture the four-bedroom house sitting on the studio drafting table. A homeowner's signed wish list says what kind of home to build, yet paper wishes cannot carry a drop of water to a kitchen sink. Crisp plumbing blueprints show where every copper pipe and shutoff valve belongs, and shining a flashlight under the floorboards confirms which elbows have been soldered so far—yet neither clean blueprints nor gleaming solder proves that clear water flows when somebody actually turns the tap.

Engineering evolving AI colleagues tempts builders into the exact same shortcut: pointing at a thoughtful requirement, a clean state-machine diagram, a cited research paper, or a passing unit test and declaring that a persona grew wiser. Standing here at the bridge from **Part III (Backstage Engineering)** into **Part IV (Proving Real Growth)**, the four-pillar map below—and the **dashed rose firewall** stretched across its base—draws the boundary that keeps builders honest:

![Keep charter promises, architecture, part checks, and live water separate: four pillars from The Studio Charter, Blueprint & Contracts, and Pipe & Math Checks to Running Water, guarded by a dashed rose firewall.](../assets/sources.svg)

*Keep charter promises, architecture, part checks, and live water separate—soldering a copper pipe never proves water ran through the tap, and only live studio runs prove a colleague matured.*

- **1 · The Studio Charter (`UR-001`–`UR-054` · Promises what)** sets the human promises—forty-six commitments defining what continuing AI colleagues owe the people they work beside: single-owner numerical character compasses, genuine lifelong maturation across projects, free voluntary teams without hidden routers (`UR-050`), and open skies for craft and inquiry free of artificial application quotas or approval cages (`UR-052`).
- **2 · Blueprint & Contracts (`I01`–`I21` · `D01`–`D13` · Specifies how)**—together with the 45 builder responsibilities below—draws the studio walls across thirteen architectural crossroads, twenty-one unbreakable guardrails, and twelve split-second stage-crew crash promises: giving each colleague a directly editable `18 → 12` numerical **character compass** atop a shared **reasoning engine**, keeping passing situational **weather** separate from durable character **climate**, and fencing the **clear workbench, studio archive, and community pegboard** cleanly away from character weights.
- **3 · Pipe & Math Checks (`Compass · Outbox` · Checks the pipes)** tests the soldered joints—verifying deterministic `18 → 12` forward math, coordinate patches, outbox supply receipts, and crash-recovery gates work as wired, while treating outside research papers strictly as sparks for bounded hypotheses rather than borrowed proof.
- **4 · Running Water (`M01`–`M26` · `B01`–`B12` · `X01`–`X06` · Proves wisdom)** turns on the tap during actual work and evening chats, blind twin trials, and inspected CAD and circuit files all the way up the **six-rung proof staircase**. As the **dashed rose firewall** makes unmistakable, **there is no shortcut from a beautiful blueprint or research paper to *"Bram actually matured"***—a charter ID, studio diagram, cited paper, or passing math check never substitutes for live observed choices.

---

## Twenty-one unbreakable guardrails (`I01`–`I21`)

Before checking a single subsystem, twenty-one promises bind **the honest stage crew** (the host runtime) across every quiet hallway chat, week-long engineering build, and 3 a.m. power loss. Break even one, and continuing colleagues quietly collapse back into hidden-router puppets, polite fabricators, or amnesiacs. You can hold all twenty-one in mind across four human stakes:

1. **Sovereign individuals at one clear helm (`I01`–`I03`, `I08`, `I16`):** Keep the user's real goal whole, bind every active `18 → 12` character compass strictly to its single owner without hidden job routers or step ceilings, and give each persona one live decision helm at a time while peers and isolated background jobs run side by side.
2. **Voluntary vows and honest origin tags (`I04`–`I06`, `I13`):** Keep personal preferences, local relationship impressions, mutual agreements, observed facts, and actual authority distinct; never conscript Cleo onto a job merely because Bram penciled her name into a sketch; and never disguise seeded bios or imported files as firsthand lived memories.
3. **Truthful tools, bold `"what-ifs,"` and replay-safe recovery (`I07`, `I09`–`I12`, `I14`, `I17`, `I19`):** Keep active controls, duties, and blockers visible whenever the workbench is compacted; separate running a tool from proving an answer right; welcome explicit `"what-if"` assumptions without quietly hardening them into verified facts; and reconcile uncertain outside effects at their destination before ever firing them twice.
4. **Earned growth claims and accountable handoffs (`I15`, `I18`, `I20`–`I21`):** Demand observed behavior rather than profile prose or weight-edit tallies as proof of growth; keep an accepting owner (or an unmistakable gap) on every unfinished promise; leave repair and closeout free of quota gates; and never let modified files coast out the door on an older revision's approval.

| ID | Rule that must remain true |
|---|---|
| **I01** | Preserve the user's original need, accepted changes, real constraints, and actual authority from start to finish—never quietly shrink or rewrite what was asked. |
| **I02** | Carry each persona's continuing identity across tasks and model updates, keeping every active numerical character compass strictly bound to its single owner. |
| **I03** | Never steer work through a hidden job-title registry, semantic task router, fixed team pipeline, universal priority formula, or population optimizer—colleagues choose their own work and teamwork. |
| **I04** | Distinguish personal preference, local relationship impressions, mutual agreements, observed facts, and actual authority so one is never mistaken for another. |
| **I05** | Create responsibility only after actual acceptance or an already accepted delegation—never merely because someone's name appeared in another colleague's plan. |
| **I06** | Record truthful origins at creation, crediting seeded profiles, imported files, and synthesized notes honestly rather than logging them as firsthand lived experience. |
| **I07** | Bind every adopted action to the acting persona, causal work item, current decision ID, workbench inputs, and specific model and evidence versions in play. |
| **I08** | Give each persona one live decision helm at a time so late replies cannot collide, while independent colleagues and admitted isolated jobs run concurrently. |
| **I09** | Retain active user controls, open obligations, live blockers, and required caveats whenever workbench context is selected, compacted, or summarized. |
| **I10** | Separate having a tool installed, running it, getting an intact output file, and verifying correctness. Running a tool never proves an answer right, while unverified exploratory work stays valid when clearly labeled unverified. |
| **I11** | Pin every review verdict to exact inspected inputs and criteria under adopted policy. Once an input changes, it never quietly inherits an older pass. |
| **I12** | Make local retries harmless so accepted state transitions never fire twice, and reconcile uncertain outside effects at their destination before repeating them. |
| **I13** | Preserve source credit across retrieval, import, authoring, and export—using provenance tags for honest attribution, never as an application gate blocking shared pegboard skills. |
| **I14** | Never report uninspected media, unrun tools, unperformed edits, or unmeasured numbers as executed or observed facts, while welcoming analytical math, estimates, and speculative inquiry when credited as reasoning. |
| **I15** | Prove individuality, character maturation, cooperation, and useful team expansion through observed behavior—never persona names, profile prose, message counts, or weight-edit tallies. |
| **I16** | Ground continuation in chosen work or social conversation and honor explicit pauses or stops without artificial quotas, letting persistence follow each persona's numerical character compass and remaining need rather than premature default cutoffs. |
| **I17** | Never treat a still-running job as a finished dependency, and require a fresh decision grounded in current observations before executing any deferred old action. |
| **I18** | Ensure every unfinished accepted outcome either stays with an accepting owner who is following through or surfaces an unmistakable ownership or handoff gap. |
| **I19** | Welcome reasoning, derivations, and exploratory drafts built on explicit assumptions or hypotheses, keeping premises visible rather than quietly promoting them into unconditional verified facts. |
| **I20** | Leave review, repair, delivery, and honest closeout usable without application quotas or reserved-budget gates, keeping real failures visible rather than swept out of sight. |
| **I21** | Lock final release coherently to one exact reviewed state and current authority. An approval earned by an older revision never slides silently onto newer changes. |

---

## The builder's checklist: 45 runtime responsibilities

Every builder checkpoint below connects one concrete studio responsibility to its authoritative design home and the live field checkpoints (`M*`, `B*`, `X*`) that test it under pressure in Part IV. Each row specifies observable runtime behavior—never a rigid execution pipeline or application admission gate—and governs whenever that capability or kind of work is in play.

### Persona & context (`PER-01`–`PER-05`, `MEM-01`–`MEM-05`)

Suppose an operator swaps the shared reasoning engine to a new provider on Tuesday night and Bram delivers a noticeably sharper structural critique on Wednesday morning—or suppose an overeager loader dumps five hundred archive folders onto Aster's workbench and quietly snips off the tail end when the prompt fills up. Did Bram's character mature, or did the engine beneath him shift? Did Aster miss a safety warning, or did the stage crew scissor it off her desk? These ten checkpoints fence each colleague's `18 → 12` character compass (**climate**), passing situational appraisal (**weather**), and deliberately searched workbench pages into distinct ledgers so neither a provider switch, a stale cache, nor a silent prompt clip can masquerade as personal growth.

| ID | Required behavior | Authoritative home | Evidence |
|---|---|---|---|
| **PER-01** | Carry one continuing identity and single-owner numerical character compass across projects, separating swaps of the underlying LLM reasoning engine from personal character growth. | [Persona core](../design/PERSONA-CORE.md) | B10 |
| **PER-02** | Start from meaningful OCEAN/VAD tendency descriptions while keeping stable character climate (weights), temporary situational weather (appraisal), learned skills, and accepted duties distinct. | [Persona core](../design/PERSONA-CORE.md) | B01–B03 |
| **PER-03** | Let the active numerical character compass shape substantive choices—continuation, exploratory depth, tenacity, tools, and peer communication—backed by exact supply receipts and observed behavior. | [Persona core](../design/PERSONA-CORE.md) | B01–B04 |
| **PER-04** | Make transitions across active work, waiting, pausing, stopping, and departing explicit so open obligations and actual stopping state are never lost. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | M19; M25; X02 |
| **PER-05** | Walk every new colleague from attributed starting seed to persona-authored literal numerical candidate, observed adoption, and first ordinary turn—without retries ever cloning duplicates. | [Persona core](../design/PERSONA-CORE.md) | M05; M18 |
| **MEM-01** | Separate the numerical character compass from workbench and archive resources so every ordinary turn covers work, character maintenance, resource maintenance, and next character state and context. | [Contracts](CONTRACTS.md) | M08; M15 |
| **MEM-02** | Validate proposed weight patches and archive updates against exact base versions, target paths, discovery cues, and real persistence outcomes. | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | M02; M11; M16 |
| **MEM-03** | Empower each persona to search the studio archive and community pegboard selectively via lexical and regex cues—never preloading the bulk catalogue into the prompt for model filtering. | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | M08; M11 |
| **MEM-04** | Assemble required live state, active compass outputs, and chosen files faithfully onto the workbench, recovering explicitly on provider capacity limits instead of silently clipping text. | [Contracts](CONTRACTS.md) | M08; M15 |
| **MEM-05** | Connect lifetime experience through justified numerical weight edits to changed later behavior and real benefit—cleanly separating pegboard skill reuse, drift, and missed transfer cues. | [Development](../design/CONTINUAL-DEVELOPMENT.md) | B03; B04; B07; B09 |

### Needs & collaboration (`NED-01`–`NED-04`, `COL-01`–`COL-06`)

Picture Bram sketching a daring cantilevered deck over untested soil, jotting *"Cleo will verify stair egress"* in the bottom margin, crossing off his own shortened to-do list, and declaring the house complete—while uninvolved colleagues down the hall get dragged into a mandatory committee vote nobody asked for. Serious craft needs room for bold `"what-if"` sketches without letting unchecked guesses harden into facts or letting a user's real request shrink behind the curtain. These ten checkpoints protect the full human mandate, keep working assumptions welcome yet plainly labeled, and anchor teamwork in voluntary invitations, explicit consent, preserved dissent, and real usefulness.

| ID | Required behavior | Authoritative home | Evidence |
|---|---|---|---|
| **NED-01** | Protect the user's original need and authorized changes from silent narrowing while welcoming clearly framed hypotheses, exploratory concepts, and intermediate steps. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | M20; B11; B12 |
| **NED-02** | Hold an accepting colleague actively responsible—or surface a plain-sight ownership gap—for every unfinished required outcome. | [Collaboration](../design/COLLABORATION.md) | M19 |
| **NED-03** | Permit working assumptions, conditional derivations, and exploratory hypotheses freely while keeping them distinct from verified observations and human consent. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | M20 |
| **NED-04** | Judge completeness and real value against what the user actually asked for (deliverables, analysis, or open inquiry), catching omissions even from the persona's own plan. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | B05; B11; B12 |
| **COL-01** | Equip every colleague with an individual agenda alongside an unranked shared studio board of needs and offers so peers coordinate voluntarily without a permanent boss. | [Collaboration](../design/COLLABORATION.md) | B02; B08 |
| **COL-02** | Record inviting a peer, joining a working group, accepting a specific commitment, and delivering actual contributions as four distinct facts. | [Collaboration](../design/COLLABORATION.md) | M06; M18 |
| **COL-03** | Track versioned adopted agreements with exact endorsing colleagues and retain dissenting views rather than erasing disagreement. | [Collaboration](../design/COLLABORATION.md) | B02; B05; X01 |
| **COL-04** | Attribute critique and unresolved findings clearly so feedback sparks reasoned repair or a justified stand—never acting as an automatic copied veto. | [Contracts](CONTRACTS.md) | M21; B05 |
| **COL-05** | Support persona-directed iteration across provisional interfaces with cross-piece dependencies and remaining uncertainties in plain view. | [Collaboration](../design/COLLABORATION.md) | M22 |
| **COL-06** | Allow personas to bring a new colleague into the studio when genuinely worthwhile—or stay smaller when not—recording truthful origins without population targets or birth quotas. | [Collaboration](../design/COLLABORATION.md) | M05–M07; B08 |

### Execution, governance, evidence & system (`ACT-01`–`ACT-04`, `GOV-01`–`GOV-04`, `EVD-01`–`EVD-05`, `SYS-01`–`SYS-04`)

It is 2:14 a.m. when the studio power flickers out half a second after Aster dispatches a package command—or right as she activates a freshly compared compass update. A sloppy runtime reboots and commits two classic cover-ups: it blindly fires the uncertain outside command a second time, and it writes a synthetic `"no-change"` disposition into the ledger so the broken turn looks tidy. These seventeen backstage checkpoints forbid every quiet cover-up—separating *selected for the workbench* from *actually supplied to the reasoning engine*, reconciling uncertain outside effects at their destination before retry, metering every token and byte without imposing quotas, and flushing stale compass caches across every active task the moment new weights take effect.

| ID | Required behavior | Authoritative home | Evidence |
|---|---|---|---|
| **ACT-01** | Distinguish discovery, reading, workbench selection, tool exposure, invocation, and output observation without forcing ceremonial extra turns. | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | M08; M10; M12 |
| **ACT-02** | Bind every host command and tool installation to the exact colleague, inputs, environment, and observed exit result, leaving failures in plain sight. | [Contracts](CONTRACTS.md) | M12 |
| **ACT-03** | Dispatch actions only after a complete, valid persona decision arrives, and wait for real prerequisites to finish before running dependent decisions. | [Contracts](CONTRACTS.md) | M15; M17 |
| **ACT-04** | Mark outside actions cut off by a crash or timeout as explicitly *uncertain*, reconciling what landed at the destination before ever repeating them. | [Contracts](CONTRACTS.md) | M13 |
| **GOV-01** | Record authorship, target destination or account, decision ID, and explicit acceptance on consequential actions—using accountability logs for honest attribution rather than application approval gates. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | M03; M12 |
| **GOV-02** | Meter full usage—discovery searches, self-maintenance, compass comparisons, failed tries, caches, archives, and scratch copies—without imposing quotas. | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | M07; M23 |
| **GOV-03** | Leave diagnosis, repair, delivery, and honest closeout usable without reserved-capacity gates so a failure never erases remaining duties. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | M19; M23 |
| **GOV-04** | Back persona-chosen continuation across tasks, social chats, and reflection with explicit waits and stops—never forcing a weight-edit schedule. | [Development](../design/CONTINUAL-DEVELOPMENT.md) | M25; M26 |
| **EVD-01** | Preserve exact artifacts, dependencies, supply receipts, and execution results—keeping *selected for the workbench* distinct from *actually supplied to the call*. | [Contracts](CONTRACTS.md) | M08–M10 |
| **EVD-02** | Bind every review to the exact scope inspected, criteria applied, actual reviewer, and adopted reviewer-independence rules. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | B05; B11 |
| **EVD-03** | Separate an older review verdict from whether it still applies after files, models, or mandates change. | [Contracts](CONTRACTS.md) | M09 |
| **EVD-04** | Ship one coherent bundle of exact file versions with any remaining applicable findings, warnings, or caveats clearly visible. | [Contracts](CONTRACTS.md) | M21; M24 |
| **EVD-05** | Report activity counts, exploratory or provisional drafts, requirement coverage, observed evidence, user acceptance, and external validation separately. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | M14; B11; B12 |
| **SYS-01** | Ensure retry-safe reasoning calls, maintenance patches, workbench assembly, and host commands—never synthesizing a substitute persona decision when generation fails. | [Contracts](CONTRACTS.md) | M01–M04; M15 |
| **SYS-02** | Restore committed events, open duties, warnings, and uncertain effects intact after a restart without minting fresh authority from expired IDs. | [Contracts](CONTRACTS.md) | M04; M13; M16 |
| **SYS-03** | Reject stale or invalid compass adoption, complete numerical activation cleanly before new-model actions run, and flush cached outputs across every task that persona owns. | [Contracts](CONTRACTS.md) | M02; M03; M17 |
| **SYS-04** | Call LLM providers directly with explicit settings and logged transport and usage—with no silent fallback models or uncertain tool replays. | [Contracts](CONTRACTS.md) | M07; M15; B10 |

### Society, interfaces & conditional extensions (`SOC-01`–`SOC-03`, `UX-01`–`UX-02`, `SRV-01`, `PHY-01`, `OSS-01`)

Out along the studio's perimeter, flattering mirages multiply fast. Cleo roleplays three skeptical neighbors to pressure-test a courtyard layout—and a careless summary mistakes imagined voices for real community consent. Bram solves a clean digital heat equation for a 3D-printer nozzle—and a report celebrates hardware validation before hot plastic ever touches a build plate. Meanwhile, an eager dashboard paints a glowing *"Level 4 Mature"* badge beside a portrait or claims a ten-minute wakeup timer watched a feed "continuously 24/7." These eight perimeter checkpoints keep simulated voices separate from real human sign-off, interfaces free of vanity maturity scores, scheduled checks honest about unmonitored gaps, digital simulations distinct from physical sensors, and shared benchmark claims pinned to exact reproducible versions with private data protected.

| ID | Required behavior | Authoritative home | Evidence |
|---|---|---|---|
| **SOC-01** | Ensure any council, charter, or institution that colleagues voluntarily adopt preserves real accountability without forcing bylaws onto ordinary teamwork. | [Collaboration](../design/COLLABORATION.md) | X01–X03 |
| **SOC-02** | Distinguish real human or outside stakeholder input unmistakably from simulated perspectives roleplayed inside the studio. | [Collaboration](../design/COLLABORATION.md) | X01 |
| **SOC-03** | Treat relationship impressions (like *"Bram pushes back fast on rough drafts"*) as local, revisable notes owned by one persona—never objective truth, consent, or certified competence. | [Collaboration](../design/COLLABORATION.md) | B02; B09 |
| **UX-01** | Provide readable, receipt-linked status views and real pause/stop controls—never dressing up interfaces with misleading single-number maturity badges. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | M14 |
| **UX-02** | Preserve provenance across saved records and derivatives, separating user deletion, archival retirement, and accidental loss without retention caps. | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | M11; M16; M23 |
| **SRV-01** | Expose exact wakeup triggers, check timestamps, chosen continuation, and stops for ongoing services—never claiming continuous monitoring across unmonitored gaps. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | M25; M26; X04 |
| **PHY-01** | Log external-device interfaces, sent commands, sensor readings, and uncertain physical outcomes accurately, keeping theoretical models and digital simulations distinct from physical hardware validation. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | X05 |
| **OSS-01** | **Reproducible system & evaluation versioning:** Pin shared benchmark or capability claims to exact architecture, runtime, and model-contract versions, keeping failures visible and private user data protected. | [Design decisions](../DESIGN-DECISIONS.md) | X06 |

---

## Reporting conformance—and crossing into Part IV

Whenever a team reports studio conformance, keep four layers strictly separate so readers see at a glance whether they are looking at blueprints, working pipes, or running water: **documented blueprint coverage**, **inspected or tested stage-crew pipes**, **live behavioral evidence**, and **unassessed deployment gaps**—keeping failures visible and private user data safe across every run. Record missing evidence plainly as *unassessed*—never *passed*—and hold core character-growth claims (`MEM-05` and `PER-03`) to the entire **six-rung proof staircase**, from lived experience and literal compass weight edits (**Weights Literally Moved** and **Compass Needle Moved**) through verified stage-crew supply (**Reached the Live Desk**), blind twin divergence (**Choices Shifted Blind**), and real-world payoff (**Craft Actually Improved** and **Carried to New Frontier**)—never weight-edit counters or thick reflection diaries. Cross-check product intent in [User requirements](../USER-REQUIREMENTS.md) and field checkpoints in the [Acceptance catalogue](../evaluation/ACCEPTANCE.md).

*"The studio is standing, the stage crew keeps every receipt, and all forty-five builder checkpoints are mapped. Now comes the most deceptive question in AI: when Bram solves a problem faster next month, how do we prove his character compass genuinely matured—rather than fooling ourselves because he saved a handy script, got lucky, or simply announced 'I grew wiser!'?"*

---

[← Chapter 13: Ten Honest Labels](DEPLOYMENT-DECISIONS.md) · [Continue to Chapter 15: The Illusion Trap and the Six-Rung Proof Staircase →](../evaluation/README.md)
