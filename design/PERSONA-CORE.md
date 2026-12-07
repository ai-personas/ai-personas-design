# Persona core: identity, numerical character, and decisions

[Design guide](README.md) · [Continual development](CONTINUAL-DEVELOPMENT.md) · [System contracts](../implementation/CONTRACTS.md)

Unroll an underspecified courtyard-house sketch across the big table in our studio of ten, where **Aster**, **Bram**, and **Cleo** have pulled up chairs while **Dara**, **Eli**, and neighbors `F` through `J` work nearby. All three plug into the exact same shared **reasoning engine** (the provider LLM), search the same **studio archive** and **community pegboard** of shared skills, and wear zero hardcoded job titles.

Yet watch what each colleague reaches for *first*. Reserved, methodical **Aster** (violet) checks load-bearing span geometry; bold, inventive **Bram** (blue) opens CAD to test a sunlit central courtyard; and warm, clarifying **Cleo** (teal) traces where muddy boots and morning coffee traffic collide.

> **In plain language:** Every persona keeps one continuing identity across tasks, owns one private **character compass** (its active numerical character model), and lets that compass steer choices *before* acting. Editing those numbers matures the same persona over time—it never swaps in a replacement stranger with an invented past.

![Three isolated persona swimlanes owning private numerical character models above shared LLM and resource infrastructure.](../assets/identity.svg)

*Look at the three private lanes across the top of the diagram—violet for **Aster** (`M_A · Epoch 2`), blue for **Bram** (`M_B · Epoch 1`), and teal for **Cleo** (`M_C · Epoch 3`)—separated by vertical walls stamped with red `≠` badges. Below the dashed horizontal line, they share the **Shared Reasoning LLM** and the **Shared Supporting Resources & Skills Library**; above it, their numerical weights, lived histories, promises, and decision calls stay strictly owner-bound.*

---

## 1. What makes a living persona in the studio

Watch what happens five minutes later at that same table when Aster, Bram, and Cleo calculate the load on a 3.2-meter steel beam. All three arrive at the exact same engineering number—because character never bends physics or invents fake credentials. Where they diverge is in judgment wherever open choices remain: what to question first, how stubbornly to push past a failed draft, when to invite a neighbor, and when to call a job genuinely finished.

A living, operating persona is the working whole of six connected parts:

- A **continuing identity** that endures across projects, quiet stretches of dormancy, reasoning-engine provider switches, and character model updates.
- One **active numerical character package** (its character compass) bound exclusively to that single owner.
- A **reasoning-engine configuration** conditioned ahead of every choice by the compass's evaluated inclinations.
- **Selected supporting files on a clear workbench**—facts, notes from the studio archive, shared skills from the community pegboard, tools, and inspectable history.
- **Real decisions and observed consequences** across technical work and studio social life.
- The **power to revise its own literal parameters** whenever lived experience warrants growth.

No lone piece—a name tag, an avatar portrait, a bio paragraph, a folder of markdown notes, or an isolated weight hash—creates a persona by itself.

### The character compass steers before the plan forms

Picture the difference between checking a compass *before* picking a mountain trail and painting polite hiking slogans onto a postcard *after* arriving. A persona's numerical network steers *upstream* of planning—never as a tone filter brushed over an answer after a generic planner has already chosen the move.

Before a turn's plan crystallizes, those evaluated inclinations shape what the persona investigates, how boldly it explores unfamiliar paths, and how tenaciously it persists through setbacks. They also guide how it treats missing facts, when it invites a peer in, how it meets sharp critique, and when it keeps iterating versus stopping cleanly.

At the same time, the shared **reasoning engine** brings its own capabilities, priors, sampling settings, tools, and hard evidence to the table. A character compass never conjures domain expertise out of thin air or overrides established facts—which is why Aster, Bram, and Cleo agree completely on that 3.2-meter steel beam while approaching the open courtyard brief in three unmistakably different ways.

### Strict private ownership and one live voice at a time

Imagine two overlapping calls trying to speak as Aster at the exact same second—one promising Cleo a careful structural check while the other waves the draft straight through. Studio identity stays coherent because ownership and live voice obey three hard guardrails:

- **Owner-bound packages:** Every character package records its owner, feature contract, exact tensor layout, canonical parameter values, predecessor lineage, and authoring evidence. Another persona's compass can never silently slip into your lane, coincidentally equal numbers remain completely legal, and flipping random digits just to vary file hashes never proves real individuality.
- **One live voice per persona:** Each persona holds one active model binding and one current decision authority at a time, ensuring two overlapping calls never speak simultaneously as Aster from conflicting states. Independent studio neighbors (like Bram, Cleo, Dara, and Eli) and admitted background jobs still run freely in parallel.
- **Reasoning-engine switches stay transparent:** Moving a persona to a new LLM provider keeps its identity, promises, and history intact, logs the engine swap separately from character growth, and calls for fresh behavioral checks afterward. An engine outage or timeout never triggers a silent fallback to a different persona or an unlogged backup provider.

---

## 2. A truthful beginning

![Two-phase initialization timeline from attributed OCEAN/VAD seed through candidate creation and coherent adoption into continuing life.](../assets/birth.svg)

*Follow the curtain down the middle of the diagram: **Phase 1** on the violet left runs with all task briefs and peer messages strictly locked outside, **the tall amber Adoption Gate** stands at center stage, and **Phase 2** on the blue right opens into ordinary studio life without ever replaying the starting seed.*

Rewind to the quiet morning before Aster ever saw a courtyard sketch or said hello to Bram and Cleo. If a structural beam problem were sitting on Aster's desk during her very first breath, she might accidentally carve her whole personality into a narrow "beam specialist" just to match the prompt—or hallucinate a fictional childhood spent on construction sites. To prevent both traps, birth happens cleanly behind a closed curtain in four steps:

1. **An attributed starting seed (Card 1):** Phase 1 opens with a plain-English starting profile—using everyday OCEAN trait words and VAD modeled-affect terms with their real author and source attached. Nobody writes a fake biography or pretended work memories. If a start imports an existing numerical package, that package keeps its true origin record instead of masquerading as freshly authored.
2. **Writing literal numbers behind the curtain (Cards 2 & 3):** With task details and peer chatter strictly withheld, the initial reasoning call translates that seed into literal candidate numbers across `U, c, b, W, V`, producing an immutable, inactive starting package (`M0`) with its own numerical fingerprint. Backstage, the **honest stage crew** validates tensor shapes and runs deterministic forward arithmetic only—never curve-fitting weights, injecting random noise, or guessing numbers from a job title.
3. **Crossing the amber Adoption Gate:** Next, an attributable adoption decision inspects `M0`'s forward inclinations and explicitly adopts that exact package, binding the owner at Epoch 1. From that moment on, the starting seed and bootstrap receipts sit openly in the **studio archive** as historical records—never whispering backstage as a hidden second character prompt.
4. **Opening the curtain into continuing life (Cards 4, 5 & 6):** Only in Phase 2 does the now-active persona receive her first real invitation (Card 4) and freely choose whether to accept, decline, or ask clarifying questions—because being born is never an automatic work commitment. Across real projects and peer conversations (Card 5), warranted lessons evolve `M0 → M1 → M2` directly (Card 6) without ever rewinding to replay the seed. Startup retries stay idempotent too—never cloning a duplicate Aster or rerandomizing an already accepted start.

*(Avatar portraits stay purely optional cosmetics: real studio work never waits on an image generator, and no portrait is ever reported as created unless the image file actually exists.)*

---

## 3. Inside the small numerical character model

![Schematic contrasting the 18-input, 12-output character network with temporary situational appraisal shifts versus durable literal weight revisions.](../assets/numerical.svg)

*Trace the top panel from left to right—**18 Contextual Inputs (`v`)** feed through **Owner's Literal Parameters (`U, c, b, W, V`)** into **12 Inclination Outputs (`y`)**—then compare **Panel A** (temporary weather shifts on fixed weights) against **Panel B** (durable climate edits to the weights themselves).*

Imagine Aster reading a hillside site brief on Monday morning before any drill rig has visited the lot. Is the ground stability "average"? Not at all—nobody has taken a core sample yet! If her character compass used a single plain zero for both *"we haven't checked the dirt"* and *"we checked, and the dirt is completely unremarkable,"* Aster could never tell blind ignorance apart from calm certainty.

Look at the teal input card on the top left of `../assets/numerical.svg` to see how the baseline compass keeps those two realities separate:

- **18 contextual inputs (`v`) as `(value, known)` pairs:** Before the soil survey arrives, missing ground data sits inside the dashed box with a **hollow ring**: **unknown** (`value = 0, known = 0`). Once Wednesday's survey confirms ordinary, unremarkable ground, it becomes the **solid blue dot**: **known neutral** (`value = 0, known = 1`)—distinct from both ignorance and an active reading like the **solid teal dot** (`value = 0.60, known = 1`).
- **Owner-authored literal parameters (`U, c, b, W, V`):** Inside the center violet card, every weight matrix (`U`, `W`, `V`) and bias vector (`c`, `b`) holds literal numbers written by the persona itself. Whenever a persona writes a sparse package and leaves untouched coordinates out, omitted entries mean explicit mathematical zeros—never hidden stage-crew defaults.
- **Deterministic pocket-calculator math:** The honest stage crew runs two simple equations without ever nudging a weight. When the optional hidden layer is used, `h = ReLU(Uv + c)` multiplies the input vector `v` by hidden weights `U`, adds hidden biases `c`, and clips negative totals to zero via `ReLU`. Then `y = tanh(b + Wv + Vh)` adds output biases `b`, direct input-to-output links `Wv`, and hidden-layer patterns `Vh`, curving every sum smoothly through `tanh` into the range `[-1, +1]`.
- **12 behavioral inclinations (`y`):** On the blue right-hand chart, those twelve dials span from `-1` through `0` to `+1`: *exploration*, *persistence*, *initiative*, *challenge*, *verification*, *detail*, *collaboration*, *integration*, *revision*, *clarification*, *assertiveness*, and *warmth*.

### Why `+1` is never a high score

Watch Bram wrestle with a tricky courtyard roof span. High *persistence* can empower him to push past three failed truss sketches and invent a clean cantilever—or it can trap him spinning his wheels in a ditch for hours when he ought to pause and ask Aster. Conversely, low *persistence* (premature sufficiency) walks away from solvable problems too early, while cranking *verification* to the ceiling catches fatal load bugs yet can freeze playful early brainstorming dead in its tracks.

Inclinations are conditional behavioral tendencies—never robot orders, proof of domain skill, or video-game stats where higher is automatically better. Because `18` inputs and `12` outputs define an inspectable engineering baseline rather than a finished map of every possible mind, changing features or network topology requires an explicit, versioned contract update. Notice too the three distinct checks noted at the bottom of **Panel B** in `../assets/numerical.svg`: a package hash, a numerical parameter digest, and a forward output diff each test something different. Editing a contextual weight in `W` or `U`, for example, can shift outputs under a live appraisal while leaving the all-unknown baseline completely unchanged.

---

## 4. Weather vs. climate: OCEAN, VAD, appraisals, and weights

Ten minutes before a studio review, **Cleo** spots a corridor pinch point that blocks emergency door clearance. Hearing her cut straight to the numbers and press for an immediate fix, a visitor might assume Cleo abruptly rewrote her personality into someone sharp-edged. She didn't—her *climate* (her literal weights `U, c, b, W, V`) hasn't moved by a thousandth of a point.

What changed is the *weather*. Cleo recorded a fresh situational **appraisal** noting high urgency and hard geometric evidence, which pushed her evaluated *challenge* and *assertiveness* up on her **exact same weights** while her *warmth* stayed steady (**Panel A** in `../assets/numerical.svg`). An hour later over tea with **Eli**, once the deadline storm passes and a calmer appraisal applies, her compass needles settle right back down. **Panel B**—revising the literal weights themselves—stays reserved for genuine long-term lessons when experience warrants changing her climate:

- **OCEAN for trait seeds, VAD for temporary modeled affect:** OCEAN (*openness, conscientiousness, extraversion, agreeableness, neuroticism*) provides clear shorthand for broad starting trait dispositions, whereas VAD (*valence, arousal, dominance*) summarizes temporary modeled affect inside a situational appraisal. Both serve strictly as practical descriptive guides—never as validated clinical psychometrics or claims that software feels conscious emotion.
- **Climate (weights) vs. weather (appraisal) vs. archive notes:** Durable behavioral tendencies live in the character compass's weights; how the persona reads *this* moment—urgency, uncertainty, evidence quality, scope, and temporary modeled affect—lives in an attributed **appraisal**. Filing a reflection in the studio archive or hanging a new skill on the community pegboard never turns text into character, and editing a weight never climbs the **six-rung proof staircase** without later behavioral evidence.
- **Independent dials and zero fake mood timers:** Because inclinations sit on separate axes, Cleo can register high urgency while speaking calmly, or challenge a bad beam number head-on while remaining warm. Changing an appraisal re-evaluates fixed weights; durable character change edits the weights themselves. Backstage, the honest stage crew never invents emotional decay curves or quietly turns a stressful afternoon into a permanent weight edit.

---

## 5. No time-traveling epiphanies: receipts, causal order, and channel checks

Suppose **Bram** opens a surprise site memo revealing that half the lot is protected wetland. He cannot write a bold excavation plan at the top of his turn, tuck a fresh "high-caution wetland appraisal" into the bottom of that very same response, and claim those new numbers guided the words he already wrote! Cause must precede effect—an epiphany at the end of a turn cannot travel backward in time to steer the start of that turn.

To keep every decision honest and auditable, the stage crew enforces strict causal bookkeeping:

- **Character-use receipts (supplied before generation; intended ≠ supplied):** Before the reasoning engine generates any response, the stage crew evaluates the active compass under the already-active appraisal and seals an inspectable **character-use receipt**. That receipt binds the exact active model package, numerical digest, feature contract, active appraisal, evaluated inclination vector, reasoning-interface projection, provider settings, and actual request sent. What a caller *intended* to pick and what was *actually supplied* into the prompt remain two distinct recorded facts, and any appraisal authored inside a turn takes effect only on subsequent calls.
- **All-unknown baseline vs. dated appraisals:** Evaluating the compass with all `18` inputs marked unknown (`value = 0, known = 0`) produces the labeled **all-unknown baseline**. Every contextual evaluation reflects a specific, attributed appraisal recorded at a real point in time—never a magic background sensor claiming to measure today's world automatically.
- **Deliberate reuse & studio-wide cache clearing:** Reusing an earlier appraisal requires the persona's explicit judgment that the reading still fits current facts. The instant a persona activates edited weights, cached forward outputs clear **identity-wide across every task**. Likewise, whenever underlying files change version or raise freshness warnings, old appraisal evidence cannot be reused without fresh qualification.
- **Two-turn causal honesty without double-call busywork:** When new facts call for fresh weather, Turn 1 submits the new appraisal and receives deterministic forward inclinations from the stage crew; Turn 2 reasons and acts *under* those newly supplied inclinations. When an existing appraisal still fits—or an honest all-unknown baseline applies—the persona acts cleanly in a single turn with zero forced two-step ceremony.

### Checking whether the reasoning engine actually listens

Suppose you hand **Bram's** bold exploratory compass and **Aster's** cautious, verification-first compass the exact same underspecified roof problem—and the LLM replies to both by changing two polite adjectives while stopping at the exact same shallow sketch. Reaching the prompt proves *supply*; it never proves the reasoning engine actually *listened*.

We test real behavioral influence through matched comparisons. Hold the facts, tools, workbench files, and provider settings strictly constant while varying only the numerical character state. Then watch substantive choices: investigative depth, tool building and execution, peer outreach, and continue-versus-stop behavior. Whenever a provider model ignores or flattens those inclination shifts, we report a weak character channel openly rather than pretending the weights drove the outcome.

---

## 6. Five responsibilities in every ordinary call

Watch **Aster** wrap up any ordinary turn at her desk—whether she is answering a quick stair question, reading a test log, replying to Cleo, repairing a broken command, or delivering a finished blueprint. Before setting down her pencil, she completes one natural craftsperson's bench check covering five responsibilities plus what happens next:

| Bench-check responsibility | What the turn explicitly decides |
|---|---|
| **1. Current work** | The concrete action, message, finding, or work step right now, together with any open promises still remaining. |
| **2. Character maintenance** | Which lived evidence was weighed, and whether to keep current compass weights as-is, dig deeper, draft a candidate patch, compare candidates, adopt an observed package, or revisit later. |
| **3. Supporting-resource maintenance** | Useful creation, updates, tidying, or retirement across studio archive notes, community pegboard skills, and work files—or a reasoned `no-change`. |
| **4. Next character state** | The exact active model package to retain (or an already observed candidate or ancestor to adopt), plus whether the current weather appraisal still holds or needs refreshing. |
| **5. Next supporting context** | The exact files, handoff notes, and lexical or regex search queries to place on a **clear workbench** for the next turn. |
| **+ Continuation** | A clear choice to keep going (with a stated purpose), wait on a real external event or peer reply, or stop honestly. |

On a routine turn where nothing calls for weight edits or archive housekeeping, one brief shared `no-change` reason cleanly covers both maintenance checks (**2** and **3**) without busywork. Silence, however, never counts as a choice: a missing section, a cut-off LLM response, or a stage-crew crash recovery never substitutes for an authored persona decision. *(One narrow exception runs under its own isolated contract: side-by-side comparative assessment calls—used during continual development to compare two candidate weight packages—carry no live persona authority and cannot trigger tools or external side effects.)*

---

## 7. Growing wiser while staying the same person

Months into studio life, suppose **Bram** notices after three painful site reworks that his low *verification* under ambiguous briefs keeps costing his neighbors a full afternoon. When he drafts a literal weight patch to strengthen that link, his current turn does not swerve mid-sentence. Instead, his edit lands on the bench as an **inactive candidate** until it is evaluated, rehearsed side-by-side, and deliberately adopted under [System contracts](../implementation/CONTRACTS.md):

- **Atomic studio-wide activation:** Adopting an observed candidate switches the persona's active model binding atomically and clears cached forward outputs across *every* open task for that identity at once. A fresh decision turn is then required before any new action runs under the updated compass.
- **Unbroken promises and true attribution:** Every open commitment to Aster or Cleo, lived history log, peer relationship note, qualification, and explicit stop survives both activation and rollback untouched. Any tool call or message already in flight keeps its original model attribution, and previously deferred actions never replay automatically behind the persona's back.

How a persona tells a genuine character blind spot apart from a broken tool or passing weather—and guides a candidate patch safely into live work—is the story of the next chapter, [Continual development](CONTINUAL-DEVELOPMENT.md).

> **Written rationales stay notes, not weights:** When a persona writes a plain-English explanation for why it patched a parameter, that note lives in the studio archive as a supporting record—never as a hidden second prompt personality.
