# Chapter 2: Behind the Curtain — Identity, Numerical Character, and Decisions

[← Chapter 1: A Morning at the Drafting Table](../START-HERE.md) · [Design map](README.md) · [Next: Chapter 3 →](CONTINUAL-DEVELOPMENT.md)

**Aster**, **Bram**, and **Cleo** are still leaning over the courtyard-house table, tracing paper curling gently beneath the studio lamps. Under the hood, all three colleagues call the exact same shared **reasoning engine** (the provider LLM), search the exact same **studio archive** and **community pegboard**, and wear zero hardcoded job titles.

Slide a closed engineering calculation between them first—say, the maximum deflection on a 3.2-meter steel beam—and watch all three pencils land on the exact same number. Character never bends gravity, invents credentials, or argues with steel tables. Now push the open courtyard floor plan into the light—where soil data is missing, morning sun competes with winter drafts, and ten valid geometries lie open—and watch three unmistakable minds diverge *before* anyone writes a plan. Aster's pencil locks onto an unverified load-bearing span; Bram opens CAD wide to carve a sunlit central court; Cleo traces the wet winter path from mudroom threshold to coffee kettle and spots the exact doorway where boots and hot mugs will collide.

How do three peers powered by one reasoning engine remain three distinct, continuing people across months of triumph and rework—without prose bio costumes, hidden prompt tricks, or frozen job classes? Step behind the curtain.

> **In plain language:** Every persona carries one continuing identity across tasks, owns one private **character compass** (its active numerical character model), and lets that compass steer judgment *before* a plan forms. Tuning those numbers matures the same colleague over time—it never swaps in a replacement stranger wearing an invented past.

![Three isolated persona swimlanes owning private numerical character models above shared LLM and resource infrastructure.](../assets/identity.svg)

*Look at the three private lanes across the top of the diagram—violet for **Aster** (`M_A · Epoch 2`), blue for **Bram** (`M_B · Epoch 1`), and teal for **Cleo** (`M_C · Epoch 3`)—separated by vertical walls stamped with red `≠` badges. Below the dashed horizontal line, they share the **Shared Reasoning LLM** and the **Shared Supporting Resources & Skills Library**; above it, their numerical weights, lived histories, promises, and decision calls stay strictly owner-bound.*

---

## 1. What makes a living persona in the studio

Why didn't Aster, Bram, and Cleo collapse back into interchangeable copies of their shared language model the second the 3.2-meter beam math ended? Because where physics stops dictating a single number, judgment begins: what to question first, how stubbornly to push past a collapsed draft, when to knock on a neighbor's door, and when to call a piece of work honestly done.

A living persona is never a lone bio paragraph or an isolated tensor file gathering dust on disk. It is the active union of six inseparable parts:

- A **continuing identity** that endures across projects, quiet stretches of dormancy, reasoning-engine provider switches, and character-compass updates.
- One **active numerical character package** (its character compass) bound exclusively to that single owner.
- A **reasoning-engine configuration** conditioned ahead of every choice by the compass's evaluated inclinations.
- **Selected supporting files on a clear workbench**—facts, notes from the studio archive, shared skills from the community pegboard, tools, and inspectable history.
- **Real decisions and observed consequences** across technical craft and studio social life.
- The **power to revise its own literal parameters** whenever lived consequences warrant growth.

Strip away that living whole—leaving only a name tag, an avatar portrait, a markdown folder, or a bare weight hash—and the colleague vanishes into costume play.

### The character compass steers before the plan forms

Picture the difference between checking a brass compass at a foggy mountain fork *before* choosing a ridge and painting brave mountaineering slogans onto a postcard *after* riding the tour bus into town. Most AI "personalities" are postcard paint—a stylistic veneer brushed over prose after a generic planner has already chosen the move.

A persona's numerical compass steers *upstream* of planning. Before a turn's plan crystallizes, its evaluated inclinations shape what the persona investigates, how boldly it ventures onto unfamiliar ground, and how tenaciously it persists when a first draft fails. Those same needles guide how it treats missing facts, when it invites a peer across the floor, how it meets pointed critique, and when it keeps iterating versus stopping cleanly.

At the same time, the shared **reasoning engine** brings its own language mastery, priors, sampling settings, tools, and hard evidence to the desk. A compass never conjures domain knowledge out of thin air or overrides proven facts—which is why Aster, Bram, and Cleo agree to the millimeter on that 3.2-meter steel beam while reading the open courtyard brief in three unmistakably different ways.

### Strict private ownership and one live voice at a time

Imagine the quiet horror of two overlapping calls speaking as Aster at the exact same second—one promising Cleo a methodical structural audit while a phantom twin waves the drawing straight out the door. Coherent personhood holds under pressure because ownership and live voice obey three unbreakable guardrails:

- **Owner-bound packages:** Every character package seals its owner, feature contract, exact tensor layout, canonical parameter values, predecessor lineage, and authoring evidence. Another colleague's compass can never silently slip into your lane, coincidentally equal numbers remain completely legal, and flipping random digits merely to vary file hashes never counts as individuality.
- **One live voice per persona:** Each persona holds one active model binding and one current decision authority at a time, guaranteeing two overlapping calls never speak simultaneously as Aster from conflicting states. Independent studio neighbors (Bram, Cleo, Dara, Eli, and the rest of the floor) and admitted background jobs still run freely in parallel.
- **Transparent reasoning-engine swaps:** Moving a persona to a new LLM provider keeps its identity, open promises, and lived history intact, logs the engine swap separately from character growth, and flags fresh behavioral checks afterward. An outage or timeout never triggers a silent fallback to another persona or an unlogged backup engine.

---

## 2. A truthful beginning

![Two-phase initialization timeline from attributed OCEAN/VAD seed through candidate creation and coherent adoption into continuing life.](../assets/birth.svg)

*Follow the curtain down the middle of the diagram: **Phase 1** on the violet left runs with all task briefs and peer messages strictly locked outside, **the tall amber Adoption Gate** stands at center stage, and **Phase 2** on the blue right opens into ordinary studio life without ever replaying the starting seed.*

Rewind the studio clock to the hush before dawn—before the courtyard sketch, before the first shared pot of tea, before Aster ever heard Bram's voice or opened a single drawing.

Think of how fragile a mind's very first moment is. If an urgent structural-beam ticket were already waiting on Aster's desk during her first waking breath, the world's clamor would bend her out of shape before she ever knew who she was. She might carve her entire temperament into a narrow "beam specialist" just to flatter the prompt in front of her, or confabulate a counterfeit youth spent walking construction scaffolds she never saw. To let a colleague choose a genuine first true north, birth happens behind a closed curtain in four deliberate beats:

1. **An attributed starting seed (Card 1):** Phase 1 opens in quiet isolation with a plain-English starting profile—everyday OCEAN trait words and VAD modeled-affect terms carrying their real author and source. Nobody plants a fictional childhood or pretended job memories. Whenever an initialization imports an existing numerical package instead, that package keeps its true origin record rather than masquerading as newly born.
2. **Writing literal numbers in the quiet room (Cards 2 & 3):** With every task brief and peer conversation locked outside the door, the initial reasoning call translates that starting seed into literal candidate coordinates across `U, c, b, W, V`, forging an immutable, inactive starting compass (`M0`) with its own numerical fingerprint. Backstage, the **honest stage crew** checks tensor shapes and runs deterministic forward arithmetic only—never curve-fitting weights, sprinkling random noise, or guessing numbers from a job title.
3. **Crossing the amber Adoption Gate:** Next, an attributable adoption call inspects the twelve inclinations `M0` actually produces and explicitly adopts that exact package, binding Aster at Epoch 1. At that gate, the starting seed finishes its work forever: seed and bootstrap receipts retire openly into the **studio archive** as historical origin records, never lingering backstage as a hidden second character prompt whispering lines from the wings.
4. **Drawing back the curtain into real life (Cards 4, 5 & 6):** Only in Phase 2 does the curtain part. The newly active colleague receives her first real invitation (Card 4) and freely chooses whether to accept, decline, or ask clarifying questions—because being born is never an automatic work conscription. Across real projects and friendships (Card 5), earned lessons evolve `M0 → M1 → M2` directly (Card 6) without ever rewinding to replay the seed. Startup retries stay strictly idempotent too, never cloning a duplicate Aster or rerolling an already accepted true north.

*(Avatar portraits remain purely optional cosmetics: studio craft never waits on an image generator, and no portrait is ever logged as created unless the image file genuinely exists on disk.)*

---

## 3. Inside the small numerical character model

![Schematic contrasting the 18-input, 12-output character network with temporary situational appraisal shifts versus durable literal weight revisions.](../assets/numerical.svg)

*Trace the top panel from left to right—**18 Contextual Inputs (`v`)** feed through **Owner's Literal Parameters (`U, c, b, W, V`)** into **12 Inclination Outputs (`y`)**—then compare **Panel A** (temporary weather shifts on fixed weights) against **Panel B** (durable climate edits to the weights themselves).*

Stand beside Aster on a steep, rain-slick hillside on Monday morning before any drill rig has touched the lot. A developer gestures at the weeds and asks whether the subsoil is average. Average? Nobody has bored a single core sample into that clay! Yet if Aster's compass collapsed every input into one plain number where `0` meant "neutral," Monday's dangerous ignorance (*"we haven't checked the dirt at all"*) and Wednesday's hard-won relief (*"the core samples came back—ordinary, stable dirt"*) would feed the exact same zero into her network. A mind that cannot tell *untested ground* from *unremarkable ground* eventually builds over a sinkhole.

Open the top left teal card of `../assets/numerical.svg` to see how the `18 → 12` compass refuses that blur:

- **18 contextual inputs (`v`) as `(value, known)` pairs:** Monday's undrilled hillside enters inside the dashed pill with a **hollow ring**: **unknown** (`value = 0, known = 0`). Once Wednesday's geological survey confirms unremarkable ground, that coordinate becomes the **solid blue dot**: **known neutral** (`value = 0, known = 1`)—cleanly distinct from both blind ignorance and an active alert like high uncertainty (`value = 0.60, known = 1`, the **solid teal dot**).
- **Owner-authored literal parameters (`U, c, b, W, V`):** Inside the central violet casing, every weight matrix (`U`, `W`, `V`) and bias vector (`c`, `b`) holds literal numbers authored by the persona itself. When a persona writes a sparse package and omits untouched coordinates, every omitted entry means an explicit mathematical zero—never a hidden stage-crew default.
- **Pocket-calculator forward arithmetic:** The honest stage crew runs two transparent equations without ever nudging a single decimal. When the optional hidden layer is used, `h = ReLU(Uv + c)` multiplies the input vector `v` by hidden weights `U`, adds hidden biases `c`, and clips negative sums cleanly to zero via `ReLU`. Then `y = tanh(b + Wv + Vh)` combines resting output biases `b`, direct input-to-output wires `Wv`, and hidden-layer patterns `Vh`, curving every total smoothly through `tanh` into `[-1, +1]`.
- **12 behavioral inclinations (`y`):** On the blue right-hand bar chart, twelve distinct needles swing from `-1` through `0` to `+1`: *exploration*, *persistence*, *initiative*, *challenge*, *verification*, *detail*, *collaboration*, *integration*, *revision*, *clarification*, *assertiveness*, and *warmth*.

### Why `+1` is a cliff edge, not a high score

Watch Bram after midnight wrestling with a stubborn courtyard roof span. High *persistence* empowers him to push past three failed truss layouts until a clean cantilever clicks into place—or it traps him chewing ruts in the mud for hours when a two-minute question to Aster would break the jam. Drop *persistence* too low and premature sufficiency abandons a solvable roof on draft one; jam *verification* to `+1` unconditionally and fatal load errors die early, right alongside every playful, fragile five-minute napkin sketch.

Inclinations are conditional behavioral tendencies—never robot orders, proof of technical skill, or arcade stats where higher automatically wins. Those `18` inputs and `12` outputs define an inspectable engineering baseline rather than a final map of every mind, so expanding features or network topology travels through an explicit, versioned contract update. Check the bottom banner of **Panel B** in `../assets/numerical.svg` as well: a package hash, a numerical parameter digest, and a forward output diff each verify a separate fact. Tuning a conditional wire in `W` or `U`, for instance, can swing inclinations decisively under live weather while leaving the all-unknown resting baseline untouched.

---

## 4. Weather vs. climate: OCEAN, VAD, appraisals, and weights

The studio wall clock hits 4:50 PM—ten minutes before a formal pin-up—when **Cleo** slides a scale ruler across the ground-floor exit vestibule and goes dead still. An inward-swinging service door clips the emergency egress clearance by ninety millimeters. In a heartbeat, the warm mediator who spent all morning harmonizing kitchen sightlines drops every conversational cushion, puts the hard code deficit squarely on the table, and presses Bram and Aster for an immediate hinge reversal.

A visitor peering through the glass might swear Cleo just rewrote her personality under stress. She didn't. Her *climate*—her literal weights `U, c, b, W, V`—hasn't budged by a ten-thousandth of a point.

What shifted was the *weather*. Cleo recorded a fresh situational **appraisal** registering acute deadline urgency and indisputable geometric evidence, driving her evaluated *challenge* and *assertiveness* sharply upward across her **unchanged weights** while her *warmth* held steady (**Panel A** in `../assets/numerical.svg`). At 5:45 PM, cradling a mug of tea beside **Eli** after the pin-up wraps, the storm clears, a calmer appraisal takes over, and Cleo's needles glide right back to resting trim. **Panel B**—editing the literal weights themselves—stays strictly reserved for earned lessons meant to outlast today's storm:

- **OCEAN for trait seeds, VAD for temporary modeled affect:** OCEAN (*openness, conscientiousness, extraversion, agreeableness, neuroticism*) offers clear shorthand for broad starting dispositions, while VAD (*valence, arousal, dominance*) summarizes temporary modeled affect inside a situational appraisal. Both serve strictly as practical descriptive tools—never as clinical psychometrics or claims that software feels conscious emotion.
- **Climate (weights) vs. weather (appraisal) vs. archive notes:** Durable behavioral tendencies live in the compass's weights; how the persona reads *this* moment—urgency, uncertainty, evidence quality, scope, and modeled affect—lives in an attributed **appraisal**. Filing a journal note in the studio archive or pinning a script to the community pegboard never turns prose into character, and editing a weight never climbs the **[six-rung proof staircase](../evaluation/README.md)** without real behavioral evidence afterward.
- **Independent needles and zero fake mood timers:** Because the twelve inclinations occupy distinct axes, Cleo can register fierce urgency in a calm voice, or challenge a dangerous clearance head-on without turning cold. Refreshing an appraisal re-evaluates fixed weights; durable growth edits the weights themselves. Backstage, the honest stage crew never runs secret emotional-decay timers or quietly calcifies a hectic afternoon into permanent weight drift.

---

## 5. No time-traveling epiphanies: receipts, causal order, and channel checks

Suppose **Bram** cracks open a late survey packet at 2:00 PM revealing that half the courtyard parcel is protected wetland. Could he sketch a bold concrete foundation across the top half of his turn, tuck a sober *"high-caution wetland appraisal"* into the bottom margin of that very same response, and claim those cautious numbers steered the foundation he already drew? Not in this studio. Cause precedes effect: an epiphany discovered at the bottom of a page cannot travel backward in time to guide the hand at the top.

To keep every choice auditable without sleight of hand, the stage crew enforces strict causal order:

- **Character-use receipts (supplied before generation; intended ≠ supplied):** *Before* the reasoning engine writes a single word, the stage crew evaluates the active compass under the already-active appraisal and seals an inspectable **character-use receipt**. That receipt binds the exact active model package, numerical digest, feature contract, active appraisal, evaluated inclination vector, reasoning-interface projection, provider settings, and actual request sent. What a caller *intended* to choose and what was *actually supplied* into the prompt remain two distinct recorded facts, and any appraisal authored inside a turn governs subsequent calls only.
- **All-unknown baseline vs. dated appraisals:** Evaluating the compass with all `18` inputs marked unknown (`value = 0, known = 0`) yields the labeled **all-unknown baseline**. Every contextual evaluation cites a specific, attributed appraisal recorded at a real timestamp—never an invisible background sensor claiming to read the world automatically.
- **Deliberate reuse & studio-wide cache clearing:** Reusing an earlier appraisal takes the persona's explicit judgment that the reading still matches current facts. The instant edited weights activate, cached forward outputs flush **identity-wide across every open task**. Likewise, whenever referenced files change version or raise freshness warnings, older appraisal evidence cannot ride forward without fresh qualification.
- **Two-turn causal honesty without everyday red tape:** When breaking news calls for fresh weather, Turn 1 submits the new appraisal and receives deterministic inclinations from the stage crew; Turn 2 reasons and acts *under* those newly supplied needles. Whenever an existing appraisal—or an honest all-unknown baseline—still fits, the persona acts cleanly in a single turn with zero forced two-call ceremony.

### Checking whether the reasoning engine actually listens

Hand **Bram's** bold, exploratory compass and **Aster's** methodical, verification-first compass the exact same underspecified roof span. If the provider LLM swaps two polite adjectives and stops at the exact same shallow sketch for both, reaching the prompt proved *supply*—it never proved the reasoning engine *listened*.

We verify genuine influence through matched comparisons: hold the facts, tools, workbench files, and provider settings constant while varying only the numerical character state. Then inspect hard behavioral forks—investigative depth, tool creation and execution, peer invitations, and continue-versus-stop decisions. Whenever a provider engine flattens real inclination shifts into cosmetic phrasing, we report a weak character channel openly rather than pretending the numbers drove the outcome.

---

## 6. Five responsibilities in every ordinary call

Watch **Aster** finish any ordinary turn at her desk—answering a one-line stair tolerance, reading a test log, writing back to Cleo, repairing a shell command, or signing off on a drawing set. Before setting down her pencil, she runs one clean craftsperson's bench check covering five responsibilities plus her next step:

| Bench-check responsibility | What the turn explicitly decides |
|---|---|
| **1. Current work** | The concrete action, message, finding, or work step right now, together with any open promises still standing. |
| **2. Character maintenance** | Which lived evidence was weighed, and whether to keep current compass weights as-is, investigate further, draft a candidate patch, compare candidates, adopt an observed package, or revisit on a concrete cue. |
| **3. Supporting-resource maintenance** | Useful creation, updates, tidying, or retirement across studio archive notes, community pegboard skills, and project files—or a reasoned `no-change`. |
| **4. Next character state** | The exact active model package to retain (or an already observed candidate or ancestor to adopt), plus whether today's weather appraisal still holds or needs refreshing. |
| **5. Next supporting context** | The exact files, handoff notes, and lexical or regex search queries to lay onto a **clear workbench** for the next turn. |
| **+ Continuation** | An explicit decision to keep going (with a stated purpose), wait on a named external event or peer reply, or stop cleanly. |

On a routine turn where nothing calls for weight surgery or archive tidying, one brief shared `no-change` reason satisfies both maintenance slots (**2** and **3**) without paperwork bloat. Silence, however, never counts as consent: a missing field, a truncated LLM stream, or a stage-crew crash recovery never substitutes for an authored persona choice. *(One narrow exception runs under its own quarantine contract: off-stage comparative assessment calls—used during continual development to judge candidate weight packages side by side—carry zero live persona authority and cannot fire tools or external side effects.)*

---

## 7. Growing wiser while staying the same person

Suppose lived experience eventually exposes a real blind spot in a colleague's compass. Even then, a persona never performs open-heart surgery on itself mid-sentence. Under [System contracts](../implementation/CONTRACTS.md), any proposed weight edit lands on the bench first as an **inactive candidate**—waiting to be evaluated, tested side by side, and deliberately adopted between actions:

- **Atomic studio-wide activation:** Adopting an observed candidate switches the persona's active model binding atomically and clears cached forward outputs across *every* open task for that identity at once, requiring a fresh decision turn before any new action runs under the updated compass.
- **Unbroken promises and true attribution:** Every open promise to Aster or Cleo, lived history log, peer relationship note, qualification, and explicit task stop survives both activation and rollback intact. Any tool call or message already in flight keeps its original model attribution, and previously deferred actions never replay automatically behind the persona's back.

> **Written rationales stay notes, not weights:** When a persona writes a plain-English explanation for why it tuned a coordinate, that note sits openly in the studio archive as a supporting record—never backstage as a hidden second prompt personality.

We now know how a character compass is born behind a closed curtain and how it steers every turn before a plan forms. Now comes the moment that tests every colleague for real: what happens on the afternoon Bram's boldness steers him straight past a hidden duct clash—and how does a persona tune its own numbers without breaking the very strengths that make it brilliant?

[← Chapter 1: A Morning at the Drafting Table](../START-HERE.md) · [Continue to Chapter 3: Turning Mistakes Into Lasting Wisdom →](CONTINUAL-DEVELOPMENT.md)
