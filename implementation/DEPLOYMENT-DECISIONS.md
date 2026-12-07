# Deployment decisions: ten honest labels every host puts on the box

[Implementation guide](README.md) · [System contracts](CONTRACTS.md) · [Traceability](REQUIREMENTS.md)

Two engineering teams can host the exact same studio of ten—**Aster**, **Bram**, **Cleo**, **Dara**, **Eli**, and neighbors `F` through `J`—on completely different machinery. One team might run a single workstation database connected to one cloud **reasoning engine**, while another runs a replicated server cluster with a different provider and a heavy suite of CAD and simulation tools. The design fixes each persona's autonomy and **the honest stage crew's** state-integrity contracts while leaving infrastructure choices open—provided every deployment prints **ten honest labels on the outside of the box** instead of adding hidden approval cages or promising unproven magic.

Look across the migration boundary below: whether an operator is bringing forward imported text-profile personas and existing numerical personas across schema upgrades, preserving active `18 → 12` **character compasses**, or switching from one provider's reasoning engine to another, recording the deployment's exact configuration inside the teal *Preserved Intact* ledger keeps everyone honest. Nobody gets to mistake a schema upgrade, a text-profile import, or an LLM provider switch for earned behavioral growth up the **six-rung proof staircase**.

![Migration boundary illustrating explicit configuration, preserved imported and numerical persona state, and honest evidence scope.](../assets/migration.svg)

*Bringing forward imported text-profile personas and existing numerical personas across schema upgrades preserves real history—changing a representation is never proof of learning, and switching a reasoning provider is never a numerical character update.*

---

## Ten choices every deployment must make explicit

Think of these ten records as the nutrition label on a live studio host. Before Aster evaluates her first situational *weather* reading or Bram launches his first build tool, anyone inspecting the deployment should be able to read plain, concrete answers to ten questions—from how the character compass masks unknown weather to how the operator governs shared skill libraries and workspace boundaries:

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
| **9. Migration** | How imported text-profile personas and existing numerical personas come forward across schema upgrades—recording explicit attributed conversions into starting compasses (`M0`), historical fields kept honestly unknown, and surviving stops, duties, or uncertain outside effects. |
| **10. Governance & sharing** | Operator policies for shared community-pegboard skill libraries, workspace and export boundaries, secret redaction, and transparent operational reporting. |

---

## Baseline numerical model vs. contract extensions

All ten colleagues in the studio can share a single server and one reasoning-engine connection, yet each persona's character compass remains strictly personal property. Even if memory gets tight while Bram runs a heavy simulation, the stage crew reports an explicit resource error rather than quietly lending Aster's compass weights to Cleo. And if a team later wants to widen the compass itself, they publish a new versioned contract rather than assuming more neurons automatically produce wiser judgment.

- **The `18 → 12` reference compass baseline:** The reference architecture baseline defined in [Persona core](../design/PERSONA-CORE.md#3-inside-the-small-numerical-character-model) uses a compact, owner-bound network taking **18 `(value, known)` contextual weather inputs** and producing **12 inclination outputs**, evaluated deterministically through direct and hidden connections.
- **Shared hardware, uncompromising ownership:** Multiple personas can share host compute, storage, and a provider API while keeping compass ownership, active bindings, evaluation caches, and invocations strictly isolated. Memory pressure or scheduling limits stay visible as honest host failures—**never** an excuse to swap in a neighbor's weights.
- **Explicit, versioned contract extensions:** Expanding input features, inclination outputs, or network topology requires a versioned feature-contract update with truthful migration and fresh evaluation. A larger parameter matrix never guarantees better character expression on its own.

---

## Direct editing, cost, and open empirical questions

Why have Bram propose literal decimal edits to his own small character compass instead of running a hidden gradient optimizer or an overnight LLM fine-tuning job behind the scenes? Because literal coordinate patches keep **Bram** in the author's chair—no backstage teacher silently rewrites his climate for him. At the same time, an honest box label warns operators that tiny compass arithmetic does not make cloud LLM tokens free, and never pretends clean architecture diagrams have already settled questions that only live empirical runs can answer.

- **Direct literal edits (zero hidden optimizer or teacher):** Personas author literal coordinate patches against expected old values and inspect exact deterministic forward outputs themselves. There is no compulsory gradient optimizer, fine-tuning pipeline, or hidden semantic teacher writing lessons on the persona's behalf. Any future move toward fine-tuned LLMs would require an explicit architectural design revision rather than a silent deployment switch.
- **Full `UR-052` cost visibility without artificial quotas:** Deployments measure and surface every real cost—initialization, ordinary turns, character and resource maintenance, side-by-side comparisons, failures, retries, archive discovery, host tools, and storage—with **zero** application quotas or turn ceilings under [UR-052](../USER-REQUIREMENTS.md#no-application-limits-or-safety-gates). Evaluating an `18 → 12` compass takes negligible arithmetic, whereas direct calls to the shared reasoning engine—especially paired comparison runs and deep multi-step builds—consume real provider tokens, so a tiny character network never guarantees cheap runs.
- **What stays open for live studio evidence:** Design assertions never settle empirical questions—only **live observation** up the six-rung proof staircase can. Live runs must still show how expressively the `18 → 12` compass steers real decisions, how reliably personas author helpful parameter patches over time, whether habits transfer cleanly across work contexts, how individuality holds up across long collaborations, how effectively regressions get caught and rolled back, and how whole-task economics compare against simpler baselines. Every deployment states its actual supported scope truthfully—never disabling required responsibilities or user controls while claiming full completion.
