# Invariants and implementation traceability

[Implementation guide](README.md) · [User requirements](../USER-REQUIREMENTS.md) · [System contracts](CONTRACTS.md) · [Acceptance](../evaluation/ACCEPTANCE.md)

This catalogue retains all **21 invariants (`I01`–`I21`)** and **45 implementation identifiers**, reconciled with owned numerical character models and `UR-052` (no application quotas or approval gates). Human requirements always govern; historical fragment-era passes never transfer automatically.

![Four-pillar diagram separating Human Requirements, Design & Contracts, Code & Research, and Live Observations with a barrier blocking shortcut proof claims.](../assets/sources.svg)

*Requirements state what should hold; observations establish what actually happened. Neither code inspection nor documentation proves live maturation.*

---

## Invariants (`I01`–`I21`)

| ID | Rule that must remain true |
|---|---|
| **I01** | Preserve the original need, accepted changes, constraints, and actual authority. |
| **I02** | Identity continues across tasks and model revisions; every active numerical package stays strictly owner-bound. |
| **I03** | No hidden profession registry, semantic task router, fixed team workflow, universal priority formula, or population optimizer supplies the solution. |
| **I04** | Preference, relationship interpretation, agreement, observed fact, and actual authority stay distinct. |
| **I05** | Responsibility exists only after actual acceptance or an already accepted delegation—never merely from mention in a plan. |
| **I06** | Creation preserves truthful origin; seeded, imported, or synthesized material is attributed honestly rather than recorded as firsthand lived experience. |
| **I07** | Every adopted action binds actor, causal work, current decision, exact inputs, and relevant model/evidence versions. |
| **I08** | One persona holds one current decision authority at a time; independent personas and admitted isolated jobs run concurrently. |
| **I09** | Current controls, obligations, blockers, and required qualifications survive context selection and summarization. |
| **I10** | Tool availability, actual execution, artifact integrity, and verified correctness are distinct provenance states; running a tool does not prove correctness, and unverified exploratory outputs stay valid when clearly labeled unverified. |
| **I11** | Review applies to exact inputs and criteria under adopted policy; changed inputs never silently inherit a pass. |
| **I12** | Local retries never duplicate accepted transitions; uncertain outside effects are reconciled before repetition. |
| **I13** | Retrieval, import, creation, and export preserve source attribution; provenance metadata is never an application sharing gate. |
| **I14** | Uninspected media, unrun tools, unperformed edits, and unobserved measurements are never reported as executed or observed; analytical reasoning, estimates, and speculative inquiry stay permitted when attributed as reasoning. |
| **I15** | Individuality, maturation, cooperation, and useful expansion require behavioral evidence—not names, descriptions, or counts. |
| **I16** | Continuation follows chosen work or social activity and honors stops/pauses without artificial quotas, grounded in each persona's numerical character and remaining need rather than premature default stops. |
| **I17** | Pending effects never satisfy completed dependencies; deferred old actions require fresh observation-bound decisions. |
| **I18** | Unfinished accepted outcomes keep accepted follow-through or expose an explicit ownership/handoff gap. |
| **I19** | Reasoning, derivations, and exploratory results built on explicit assumptions or hypotheses stay valid and welcome, with premises kept visible rather than promoted into verified unconditional facts. |
| **I20** | Review, repair, delivery, and honest closeout stay usable without application quotas; real failures remain visible. |
| **I21** | Final release coherently binds exact reviewed state and current authority; historical acceptance never migrates silently to newer versions. |

---

## Implementation catalogue (45 identifiers)

Responsibilities and evidence pointers below guide real implementation—never a fixed pipeline, admission gate, or synthetic test-generation mandate. Applicability follows actual features and needs.

### Persona & context (`PER-01`–`PER-05`, `MEM-01`–`MEM-05`)

| ID | Required behavior | Authoritative home | Evidence |
|---|---|---|---|
| **PER-01** | Continuing identity and owned numerical model; separate provider switches from character maturation. | [Persona core](../design/PERSONA-CORE.md) | B10 |
| **PER-02** | Meaningful OCEAN/VAD starting descriptions; keep stable tendencies, temporary appraisal, skill, and duties distinct. | [Persona core](../design/PERSONA-CORE.md) | B01–B03 |
| **PER-03** | Active numerical character shapes substantive choices—including continuation, exploratory depth, tenacity, tools, and communication—with exact supply receipts and behavioral observation. | [Persona core](../design/PERSONA-CORE.md) | B01–B04 |
| **PER-04** | Explicit lifecycle transitions preserve obligations and actual stopping state. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | M19; M25; X02 |
| **PER-05** | Attributed seed → literal numerical candidate → observed adoption → first ordinary participation; retry-safe origins. | [Persona core](../design/PERSONA-CORE.md) | M05; M18 |
| **MEM-01** | Separate numerical character from supporting resources; every ordinary call covers work, both maintenance scopes, and next state/context. | [Contracts](CONTRACTS.md) | M08; M15 |
| **MEM-02** | Coherent model proposals and resource maintenance with exact bases, target paths, discovery cues, and real persistence outcomes. | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | M02; M11; M16 |
| **MEM-03** | Persona-owned lexical/regex discovery and exact selection; never preload the bulk catalogue for model filtering. | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | M08; M11 |
| **MEM-04** | Faithful assembly of required state, active character, and chosen support; explicit provider recovery instead of silent truncation. | [Contracts](CONTRACTS.md) | M08; M15 |
| **MEM-05** | Link lifetime experience, justified numerical edits, later behavior, and real benefit; separate asset reuse, drift, and missed transfer. | [Development](../design/CONTINUAL-DEVELOPMENT.md) | B03; B04; B07; B09 |

### Needs & collaboration (`NED-01`–`NED-04`, `COL-01`–`COL-06`)

| ID | Required behavior | Authoritative home | Evidence |
|---|---|---|---|
| **NED-01** | Preserve original need and authorized changes without silent narrowing, while supporting clearly framed hypotheses, exploratory concepts, and intermediate steps. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | M20; B11; B12 |
| **NED-02** | Accepted continuation ownership—or a visible ownership gap—for every unfinished required outcome. | [Collaboration](../design/COLLABORATION.md) | M19 |
| **NED-03** | Permit working assumptions, hypotheses, and exploratory premises freely while keeping them distinct from verified observations and consent. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | M20 |
| **NED-04** | Judge coverage and value against the actual need (delivery, analysis, or open inquiry), catching omissions even from the persona's own plan. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | B05; B11; B12 |
| **COL-01** | Individual agendas, unranked shared board of needs/offers, and persona-chosen coordination. | [Collaboration](../design/COLLABORATION.md) | B02; B08 |
| **COL-02** | Separate invitations, membership, accepted commitment, and actual contribution. | [Collaboration](../design/COLLABORATION.md) | M06; M18 |
| **COL-03** | Versioned adopted agreements with exact endorsers and retained dissent. | [Collaboration](../design/COLLABORATION.md) | B02; B05; X01 |
| **COL-04** | Attributable handling of feedback and unresolved findings; copied criticism is never an automatic veto. | [Contracts](CONTRACTS.md) | M21; B05 |
| **COL-05** | Provisional interfaces and persona-directed iteration with dependencies and uncertainty visible. | [Collaboration](../design/COLLABORATION.md) | M22 |
| **COL-06** | Useful creation of new personas—or choosing not to—with truthful origins and no population/birth quotas. | [Collaboration](../design/COLLABORATION.md) | M05–M07; B08 |

### Execution, governance, evidence & system (`ACT-01`–`ACT-04`, `GOV-01`–`GOV-04`, `EVD-01`–`EVD-05`, `SYS-01`–`SYS-04`)

| ID | Required behavior | Authoritative home | Evidence |
|---|---|---|---|
| **ACT-01** | Distinguish discovery, reading, selection, exposure, invocation, and observations without forcing ceremonial extra calls. | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | M08; M10; M12 |
| **ACT-02** | Bind host execution and installation to exact actor, inputs, environment, and observed results; failures stay visible. | [Contracts](CONTRACTS.md) | M12 |
| **ACT-03** | Complete valid decisions precede dispatch; real prerequisites precede dependent decisions. | [Contracts](CONTRACTS.md) | M15; M17 |
| **ACT-04** | Keep unknown outside effects explicit and reconcile them before repeating. | [Contracts](CONTRACTS.md) | M13 |
| **GOV-01** | Preserve authorship, destination/account, decision ID, and acceptance; historical policies never recreate application gates. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | M03; M12 |
| **GOV-02** | Measure full usage—discovery, maintenance, comparisons, failures, caches, archives, and temp copies—without quotas. | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | M07; M23 |
| **GOV-03** | Keep repair, delivery, and closeout usable without reserved-capacity gates; failures never erase remaining duties. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | M19; M23 |
| **GOV-04** | Support persona-chosen task, social, and developmental continuation with explicit waits/stops and no forced edit cadence. | [Development](../design/CONTINUAL-DEVELOPMENT.md) | M25; M26 |
| **EVD-01** | Preserve exact artifacts, dependencies, supply receipts, and execution results; selected ≠ actually supplied. | [Contracts](CONTRACTS.md) | M08–M10 |
| **EVD-02** | Bind reviews to exact scope, criteria, actual reviewer, and adopted independence. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | B05; B11 |
| **EVD-03** | Separate historical verdicts from current applicability. | [Contracts](CONTRACTS.md) | M09 |
| **EVD-04** | Deliver one coherent exact state with remaining applicable findings and conditions visible. | [Contracts](CONTRACTS.md) | M21; M24 |
| **EVD-05** | Report activity, exploratory/provisional work, coverage, observed evidence, user acceptance, and external validation separately. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | M14; B11; B12 |
| **SYS-01** | Retry-safe invocation, maintenance, context, and operation outcomes; never synthesize a substitute persona decision on failure. | [Contracts](CONTRACTS.md) | M01–M04; M15 |
| **SYS-02** | Recovery restores events, duties, warnings, and effects without creating fresh authority from expired IDs. | [Contracts](CONTRACTS.md) | M04; M13; M16 |
| **SYS-03** | Reject stale/invalid adoption; resolve numerical activation before new-model actions and invalidate cached outputs across all tasks. | [Contracts](CONTRACTS.md) | M02; M03; M17 |
| **SYS-04** | Direct provider calls with explicit settings and actual transport/usage; no silent fallback or uncertain tool replay. | [Contracts](CONTRACTS.md) | M07; M15; B10 |

### Society, interfaces & conditional extensions (`SOC-01`–`SOC-03`, `UX-01`–`UX-02`, `SRV-01`, `PHY-01`, `OSS-01`)

| ID | Required behavior | Authoritative home | Evidence |
|---|---|---|---|
| **SOC-01** | Actually adopted institutions keep real accountability without imposing charters on ordinary cooperation. | [Collaboration](../design/COLLABORATION.md) | X01–X03 |
| **SOC-02** | Distinguish real stakeholder input from simulated perspectives. | [Collaboration](../design/COLLABORATION.md) | X01 |
| **SOC-03** | Keep relationship interpretations local and revisable—distinct from truth, consent, and competence. | [Collaboration](../design/COLLABORATION.md) | B02; B09 |
| **UX-01** | Provide readable, evidence-linked status and real user controls—no misleading maturity badges. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | M14 |
| **UX-02** | Preserve provenance across records and derivatives; separate deletion, retirement, and loss without retention caps. | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | M11; M16; M23 |
| **SRV-01** | Make ongoing triggers, observations, continuation, and stopping explicit—never claim unobserved continuous monitoring. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | M25; M26; X04 |
| **PHY-01** | Record external-device interfaces, commands, observations, and uncertain outcomes accurately; keep theoretical models/simulations distinct from physical validation. | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | X05 |
| **OSS-01** | Version design, evaluation criteria, and public claims honestly; keep failures visible and private live records out of public repos. | [Source manifest](../sources/SOURCE-MANIFEST.md) | X06 |

---

## Reporting conformance

Report **documented design coverage**, **inspected/observed mechanisms**, **behavioral evidence**, and **remaining deployment gaps** separately. Missing evidence is *unassessed*, never *passed*, and `MEM-05`/`PER-03` require the full behavioral development chain—not just edit counters or reflection logs. See [Requirement coverage](../examples/REQUIREMENTS-WALKTHROUGH.md) and [Historical results](../evaluation/HISTORICAL-RESULTS.md).
