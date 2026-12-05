# Persona core: identity, numerical character, and decisions

[Design guide](README.md) · [Continual development](CONTINUAL-DEVELOPMENT.md) · [System contracts](../implementation/CONTRACTS.md)

> **In plain language:** Every persona keeps a continuing identity, owns one active numerical character model, and lets that character shape choices *before* acting. Updating its model develops the same persona—it never creates a replacement person with a fabricated past.

![Three isolated persona swimlanes owning private numerical character models above shared LLM and resource infrastructure.](../assets/identity.svg)

*A shared reasoning LLM and shared files are infrastructure; character weights, experience, and commitments stay strictly owner-bound.*

---

## 1. What constitutes an operating persona

An operating persona is the working whole of six connected parts:

- A **continuing identity** that survives across tasks, dormancy, provider changes, and model updates.
- One **active numerical character package** bound exclusively to that owner.
- A **reasoning LLM configuration** conditioned by the character model's evaluated inclinations.
- **Selected supporting resources** (facts, skills, tools, history).
- **Real decisions and observed consequences** in work and social life.
- The **ability to revise its own parameters** through experience.

No single piece—a name, portrait, profile text, file folder, or weight hash—creates a persona by itself.

### Character shapes choices before actions

The character network influences *how* the persona approaches a situation before it decides: what to investigate, how deeply to explore and persist through setbacks, how to handle uncertainty, when to invite help, how to respond to critique, and when to continue versus judge work sufficient. It is never a cosmetic tone rewrite applied after a generic planner has already chosen what to do.

At the same time, the reasoning LLM's own capabilities, priors, sampling, tools, and factual evidence all matter. Character does not invent expertise or override facts—instead, it shapes how ambitiously and tenaciously a persona tackles hard or open problems through research, tool-building, and iteration. Different personas should still agree on established facts while diverging naturally where discretion or open inquiry remains.

### One identity, one active numerical authority

- **Strict ownership:** Every model package records its owner, feature contract, exact tensor structure, canonical values, predecessor, and authoring evidence. Another persona's package never silently takes over. (Coincidentally equal values are allowed; random hash differences never prove individuality.)
- **Single decision authority:** One persona has one active model binding and one current decision authority at a time, preventing two concurrent decisions from speaking as the same persona under conflicting state. Independent personas and admitted background jobs still run concurrently.
- **Provider changes stay separate:** Switching reasoning providers preserves identity and history, is logged separately from character development, and requires fresh behavioral evidence. Failures never trigger silent fallback to another persona or provider.

---

## 2. A truthful beginning

![Two-phase initialization timeline from attributed OCEAN/VAD seed through candidate creation and coherent adoption into continuing life.](../assets/birth.svg)

*Task and peer details stay outside initialization so the task cannot covertly shape the persona's starting personality.*

1. **Attributed seed:** Initialization begins from an attributed starting description (including OCEAN traits and VAD modeled affect)—not an invented biography or past experience.
2. **Isolated initial authorship:** Pending initialization withholds ordinary task content and peer messages. The initial reasoning call authors literal numerical parameter values; the host validates them and runs deterministic forward arithmetic—never fitting weights, randomizing parameters, or guessing from a job title.
3. **Observed adoption:** A subsequent attributable decision inspects and adopts the exact candidate package. Bootstrap receipts stay inspectable as history rather than acting as a hidden second character prompt.
4. **Continuing life:** Only after adoption does the active persona receive an invitation and decide whether to participate. Retries never duplicate identity or rerandomize an accepted start, imported models keep their real origin, and later development always evolves the active model instead of replaying the seed.

*(Portraits are optional cosmetics: useful work never waits on portrait generation, and a portrait must actually exist before being reported as generated.)*

---

## 3. Inside the small numerical character model

The inspected runtime baseline uses a compact, directly editable network:

- **Inputs (`v`):** **18 contextual meanings**, each encoded as a `(value, known)` pair so the network cleanly distinguishes:
  - **Unknown:** `value = 0, known = 0`
  - **Known neutral:** `value = 0, known = 1`
- **Forward math:** Optional hidden layer `h = ReLU(Uv + c)`, combined with direct connections into outputs `y = tanh(b + Wv + Vh)` in `[-1, +1]`.
- **Parameters (`U, c, b, W, V`):** Literal numbers authored by the persona (omitted sparse coordinates are explicit zeros, never hidden defaults). The host computes forward arithmetic deterministically without adjusting weights.
- **Outputs (`y`):** **12 behavioral inclinations**—including *exploration, persistence, initiative, challenge, verification, detail, collaboration, integration, revision, clarification, assertiveness,* and *warmth*.

![Schematic contrasting the 18-input, 12-output character network with temporary situational appraisal shifts versus durable literal weight revisions.](../assets/numerical.svg)

*Key point: inclinations are conditional tendencies—not mandatory commands, certified skills, or "higher is always better" scores.*

Neither high nor low values are universally right: high persistence can break through a hard unsolved problem or waste effort in a sterile loop, while premature sufficiency abandons solvable work early; strong verification catches real errors or stalls early exploration. Because 18 inputs and 12 outputs form a practical engineering interface rather than a complete theory of personality, any feature or topology extension requires an explicit versioned contract change.

---

## 4. Stable tendencies, situational appraisals, and modeled affect

- **OCEAN & VAD as vocabulary:** OCEAN (*openness, conscientiousness, extraversion, agreeableness, neuroticism*) and VAD (*valence, arousal, dominance*) describe intended starting tendencies and modeled affect in ordinary language—not validated psychometric measurements or claims of felt emotion.
- **Stable weights vs. temporary appraisal:** Relatively stable tendencies live in the numerical character model. How the persona reads *this* situation—including temporary modeled affect, urgency, evidence, unknowns, and scope—lives in an attributed **appraisal**.
- **Independent dimensions:** A persona can appraise high urgency while speaking calmly, or challenge a flaw directly while remaining warm. Changing an appraisal shifts outputs on the *same* weights; durable character change requires revising the weights themselves. The host never invents emotional decay curves or converts a transient reaction into a stable weight edit.

---

## 5. Character must reach the decision that uses it

Every invocation records a **character-use receipt** binding the exact active model package, numerical digest, feature contract, appraisal, evaluated inclinations, reasoning-interface projection, provider settings, and actual request. *Intended selection* and *actual supply* are distinct facts.

- **Baseline vs. contextual evaluation:** Evaluating the model with all inputs unknown produces the labeled baseline. A contextual evaluation reflects a specific recorded appraisal—never an automatically refreshed measurement of today's world.
- **Explicit reuse & invalidation:** When reusing a prior appraisal, the persona explicitly judges whether it still applies. Any model parameter change immediately invalidates cached evaluations across every task for that identity, and changed source versions or warnings invalidate unqualified reuse of old appraisal evidence.
- **Correct temporal order:** When a new situation calls for a fresh appraisal, the persona first requests evaluation and receives its forward outputs; a *subsequent* decision then reasons under those outputs. An evaluation requested inside a response can never claim to have shaped that same response. (No forced double-call ceremony: reusable appraisals and honest baseline calls proceed in one turn.)

### Checking for a weak character channel

Supplying numbers to an LLM proves supply—not influence. A reasoning model might ignore numerical inclinations, interpret them inconsistently, or only vary tone. Check real influence by comparing matched situations under distinct numerical states (holding facts, tools, and LLM settings constant), watching substantive choices: investigative depth, tool use, communication, and continue-versus-stop behavior. If high-drive and low-drive states collapse into identical early cautious stops, report that channel limitation directly rather than assuming the weights worked.

---

## 6. Five responsibilities in every ordinary call

Every ordinary persona invocation—work, retrieval, tool follow-up, social exchange, reflection, repair, or final answer—explicitly accounts for five responsibilities plus continuation:

| Responsibility | What the response must explicitly cover |
|---|---|
| **1. Current work** | Intended action, communication, finding, or work disposition, plus remaining obligations. |
| **2. Character maintenance** | Which development evidence was considered, and whether to keep current weights, investigate, propose, compare, adopt, or revisit later. |
| **3. Supporting-resource maintenance** | Useful creation, revision, organization, retirement, or reasoned no-change for facts, skills, and artifacts. |
| **4. Next character state** | Exact model package to retain—or already observed candidate/ancestor to adopt—plus appraisal applicability or refresh needs. |
| **5. Next supporting context** | Exact resources, handoff notes, and discovery queries needed for the next decision. |
| **+ Continuation** | Explicit choice to proceed (with purpose), wait on a real event, or stop honestly. |

A concise shared no-change reason can cover both maintenance scopes. Silent omission, failed generation, and host recovery never count as authored decisions. *(Isolated comparative assessment calls run without live authority under their own contract and cannot execute tool effects.)*

---

## 7. Revision and continuity

Proposing a parameter edit creates an **inactive candidate**—it never changes current work on the spot. [Continual development](CONTINUAL-DEVELOPMENT.md) governs interpretation, comparison, and adoption, and [System contracts](../implementation/CONTRACTS.md) define exact transitions:

- Activation updates the identity-level binding atomically, invalidates cached outputs across all tasks for that persona, and requires a fresh decision before new operations run under the new character.
- Commitments, history, relationships, qualifications, and explicit stops remain intact across activation and rollback. Already-dispatched effects keep their original model attribution; old deferred actions never replay automatically.

> **Historical note:** The superseded prompt-fragment character model remains archived at [revision `60fc268`](https://github.com/ai-personas/ai-personas-design/blob/60fc268eea909ea2cfc4e91cf180c0020bde6ef1/design/PERSONA-CORE.md). Text explanations of parameter edits are supporting resources, never a second operative character store.
