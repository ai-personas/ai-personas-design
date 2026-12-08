# Chapter 13 · Ten honest labels on the box: deployment choices and trade-offs

[← Chapter 12: Twelve Split-Second Promises](CONTRACTS.md) · [Implementation guide](README.md) · [Next: Chapter 14 →](REQUIREMENTS.md)

Step back from the control booth and picture two real-world builders running those twelve split-second promises on completely different rigs. One hosts the studio on a single quiet workstation under a desk, wired to one cloud **reasoning engine** and a lightweight local database. Across town, a second team runs the exact same stage-crew contracts across a replicated server cluster wired to a different model provider and a heavy rack of CAD solvers and circuit simulators. Both rigs can conform completely—because the architecture locks down persona autonomy and **the honest stage crew's** state-integrity promises while leaving infrastructure choices open, provided every host prints **ten plain-English labels right on the outside of the box** instead of smuggling in hidden approval cages or promising unproven magic.

Trace the moving-day map below from left to right: whether an operator is guiding a **Text-Profile Persona** (retiring its prose bio to studio archive history after an attributed start in `M0`) and a **Continuing Numerical Colleague** across **Truthful Stage-Crew Crossing**, or unplugging one provider's reasoning engine to wire in another, logging the host's ten plain-English box labels inside the teal **Carried Across Intact** card—right alongside open promises and explicit stops like Cleo asleep—keeps every claim honest. Every shortcut on the rose **Blocked at the Door** list stays shut, so colleagues arrive **Ready at the New Workbench** with an **Active Character Compass** (separate wrapper and weight hashes), **Fact-Only Archive Indexes**, and **Fresh Six-Rung Proof Ahead**: nobody gets to mistake a database upgrade, a prose import into `M0`, or an engine swap for earned maturation.

![Moving-day diagram showing arriving text-profile personas and continuing numerical colleagues crossing the truthful stage-crew boundary with promises, stops, and box labels carried intact while fake maturity and hidden prompts are blocked at the door.](../assets/migration.svg)

*Moving day without fake memories: crossing **Truthful Stage-Crew Crossing** carries real identity, archived bytes, open promises, explicit stops, and ten honest box labels intact (**Carried Across Intact**) while shutting out backfilled growth, hidden 2nd bio prompts, and stray wakeups (**Blocked at the Door**)—establishing a clean workbench baseline where imports and engine swaps still owe **Fresh Six-Rung Proof Ahead**.*

---

## Ten choices every deployment must make explicit

Think of these ten records as the plain-English nutrition label stamped onto the side of a live studio host. Before Aster takes her first situational *weather* reading or Bram fires up his first build script, anyone inspecting the box can read clear, concrete answers to ten questions—from how the character compass masks unknown weather to how the operator governs shared pegboard libraries and secret redaction:

| Area | What the deployment records on the box |
|---|---|
| **1. Character model interface** | Exact situational *weather* feature meanings, unknown-input masking convention, parameter encoding, network topology, and how inclination outputs project into reasoning calls. |
| **2. Reasoning provider** | Direct provider endpoint, exact reasoning-engine model ID, exposed sampling and effort settings, account binding, and the honest limits of provider-reported model identity. |
| **3. Persistence & recovery** | Exact versioning, freshness-fence checks, all-or-nothing atomic commits, durable outbox before dispatch, and crash reconciliation in the chosen database engine. |
| **4. Execution environment** | Host and external service capabilities, tool installation paths, image and media handling, isolated background job tracking, and real stop, pause, and cancel controls. |
| **5. Context assembly** | Persona-driven lexical/regex discovery across the studio archive and community pegboard, exact clear-workbench supply, attached warnings/qualifications, and honest provider-capacity recovery. |
| **6. Development continuity** | Single-event lifetime experience indexing per persona, development agenda visibility, concrete revisit conditions, and non-revisionist late-outcome linkage. |
| **7. Assessment setup** | Matched side-by-side comparison conditions (appraisals, workbench files, provider settings), behavioral evidence capture, and explicit scope limits—with zero single "maturity score." |
| **8. UI & observability** | How users inspect active character compasses, literal climate weight diffs, character-use receipts, full costs, real work outcomes, and unfinished duties or handoff gaps. |
| **9. Migration** | How arriving **Text-Profile Personas** and **Continuing Numerical Colleagues** come forward across schema upgrades—retiring original prose bios to archive history after attributed conversion into starting compasses (`M0`), keeping missing historical fields plainly `'unknown'`, and carrying open promises, uncertain outside effects, and explicit stops (such as Cleo asleep) across intact without stray wakeups. |
| **10. Governance & sharing** | Operator policies for shared community-pegboard skill libraries, workspace and export boundaries, secret redaction, and transparent operational reporting. |

---

## Baseline numerical model vs. contract extensions

Ten colleagues can share one physical server blade and one reasoning-engine cable without ever blurring who is who—because a character compass is strictly personal property. Even if RAM runs tight at 2 a.m. while Bram pushes a heavy structural simulation, the stage crew surfaces an honest host-memory error rather than quietly slipping Aster's compass weights into Cleo's pocket. And if a builder later decides to widen the compass itself, they publish a new versioned contract in broad daylight rather than assuming extra neurons automatically buy wiser judgment.

- **The `18 → 12` reference compass baseline:** The reference architecture baseline defined in [Persona core](../design/PERSONA-CORE.md#3-inside-the-small-numerical-character-model) uses a compact, owner-bound network taking **18 `(value, known)` passing weather inputs** across **private climate weights** and producing **12 behavioral inclinations**, evaluated deterministically through direct and hidden connections.
- **Shared hardware, uncompromising ownership:** Multiple personas can share host compute, storage, and a provider API while keeping compass ownership, active bindings, evaluation caches, and invocations strictly isolated. Memory pressure or scheduling limits stay visible as honest host failures—**never** an excuse to swap in a neighbor's weights.
- **Explicit, versioned contract extensions:** Expanding input features, inclination outputs, or network topology requires a versioned feature-contract update with truthful migration and fresh evaluation. A larger parameter matrix never guarantees better character expression on its own.

---

## Direct editing, cost, and open empirical questions

Why put the pencil in Bram's own hand to write literal decimal patches to his character compass, rather than running a hidden gradient optimizer or an overnight LLM fine-tuning job behind the curtain? Because literal coordinate edits keep **Bram** in the author's chair—no backstage teacher ever rewrites his climate while he sleeps. At the exact same time, an honest box label warns every operator that pocket-calculator compass math does not make cloud LLM tokens free, and refuses to pretend that crisp architecture diagrams have already answered questions only live empirical studio runs can settle.

- **Direct literal edits (zero hidden optimizer or teacher):** Personas author literal coordinate patches against expected old values and inspect exact deterministic forward outputs themselves. There is no compulsory gradient optimizer, fine-tuning pipeline, or hidden semantic teacher writing lessons on the persona's behalf. Any future move toward fine-tuned LLMs would require an explicit architectural design revision rather than a silent deployment switch.
- **Full `UR-052` cost visibility without artificial quotas:** Deployments measure and surface every real cost—birth and initialization, ordinary turns, character and resource maintenance, side-by-side comparisons, failures, retries, archive discovery, host tools, and storage—with **zero** application quotas or turn ceilings under [UR-052](../USER-REQUIREMENTS.md#no-application-limits-or-safety-gates). Evaluating an `18 → 12` compass takes negligible arithmetic, whereas direct calls to the shared reasoning engine—especially paired comparison runs and deep multi-step builds—consume real provider tokens, so a tiny character network never guarantees cheap runs.
- **What stays open for live studio evidence:** Design assertions never settle empirical questions—only **live observation** up the six-rung proof staircase can. Live studio runs must still show how expressively the `18 → 12` compass steers real decisions, how reliably personas author helpful parameter patches over time, whether habits transfer cleanly from one domain to the next, how individuality holds up across long collaborations, how effectively regressions get caught and rolled back, and how whole-task economics compare against simpler baselines. Every deployment states its actual supported scope truthfully—never disabling required responsibilities or user controls while claiming full completion.

---

*No matter which ten infrastructure choices appear on a host's label, twenty-one deeper guardrails can never be traded away. Next, inspect the twenty-one unbreakable invariants and forty-five builder checkpoints that tie every promise back to real proof.*

**[← Chapter 12: Twelve Split-Second Promises](CONTRACTS.md) · [Continue to Chapter 14: Twenty-One Unbreakable Guardrails →](REQUIREMENTS.md)**
