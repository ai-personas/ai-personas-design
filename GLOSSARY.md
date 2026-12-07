# Glossary: plain-English guide to studio terms

[Home](README.md) · [Start here](START-HERE.md) · [Visual guide](VISUAL-GUIDE.md) · [Design guide](design/README.md)

Words like *experience*, *maturity*, and *commitment* get slippery fast when people talk about AI—one minute they describe a clever prompt, and the next people talk as if a server woke up with human feelings. Across our studio of ten neighbors—methodical **Aster** (violet), bold **Bram** (blue), and warm **Cleo** (teal), alongside **Dara**, **Eli**, and `F` through `J`—every term below names a concrete, inspectable studio mechanism. None of them claims human consciousness or felt emotion; each points to explicit numbers, auditable receipts, and lived behavioral evidence.

![Schematic contrasting a temporary appraisal change on the same model against a durable literal weight revision.](assets/numerical.svg)

*Weather versus climate at a glance: a fresh situational appraisal recomputes today's weather across the same fixed weights, whereas a durable parameter edit changes the underlying climate of the character compass itself.*

---

## Identity & character

When reserved, methodical **Aster** reads a vague, urgent request, her private *character compass* moves beyond its resting **baseline evaluation** and turns her reading of today's *weather* (an **appraisal** paired with an explicit **known mask**) into behavioral **inclinations**. Those inclinations condition the shared *reasoning engine* before she writes a single word—leaving her separate from **Bram** and **Cleo**, keeping the provider's **reasoning model** untouched, and treating her day-one **seed** purely as birth provenance.

| Term | Meaning |
|---|---|
| **Persona** | A continuing individual identity—like Aster, Bram, or Cleo—that thinks, works, talks with neighbors, and develops over time through its own numerical character compass, selected context, and lived choices. Sharing an LLM provider or skill library leaves each persona an independent colleague rather than a shared mind or fixed specialist role. |
| **Character model** | The small, persona-owned `18 → 12` numerical network—a personal *character compass*—that maps a reading of the current situation to twelve behavioral tendencies. It is a compact mathematical function owned by one persona, distinct from both the full language model and any prose role prompt. |
| **Parameter / weight** | A literal number inside a persona's character model governing how strongly a situational input pushes or pulls a behavioral output—forming the durable *climate* of character. Changing these numbers is only step one and requires separate functional and live evidence before claiming wiser behavior. |
| **Reasoning model / LLM** | The general-purpose language model—the shared *reasoning engine*—that handles reading, planning, coding, conversation, and problem-solving across studio calls. Updating a persona's small character compass leaves the provider LLM's own weights completely untouched. |
| **Appraisal** | How a persona reads the *weather* of the current moment—its attributed estimate of urgency, uncertainty, stakes, evidence, and working premises right now. Shifting an appraisal changes today's output on the exact same weights rather than recording durable character growth. |
| **Known mask** | A companion flag on every character-model input separating "we have not checked yet" (`value=0, known=0`) from "we checked and things are calm or balanced" (`value=0, known=1`). Keeping those two states apart stops missing information from masquerading as a confident neutral reading. |
| **Inclination** | One of the twelve behavioral tendencies—such as persistence, exploration, verification, collaboration, or warmth—evaluated by the character compass before the LLM chooses an action. Inclinations nudge judgment rather than issuing rigid commands, and turning a dial higher is no proof of skill or better outcomes. |
| **OCEAN** | Openness, conscientiousness, extraversion, agreeableness, and neuroticism—plain-English trait words used to sketch starting tendencies. Here they act strictly as accessible authoring guides rather than validated human psychometric scores. |
| **VAD** | Valence, arousal, and dominance—compact shorthand for modeled situational pleasantness, activation energy, and sense of control. They represent situational tone mathematically without claiming that software feels human emotion. |
| **Seed** | The attributed starting sketch—such as an OCEAN and VAD profile with its true author recorded—used behind the curtain at birth to author a persona's initial `M0` model. Once `M0` is adopted, the seed remains recorded solely as birth provenance rather than acting as lived memory or live instructions. |
| **Baseline evaluation** | Running the character compass when all 18 situational weather inputs are marked unknown (`value=0, known=0`), showing the persona's resting inclinations before any specific situation arrives. Conditional weight edits can change live situational responses even when this resting baseline stays flat. |

---

## Development & model lifecycle

After warm, clarifying **Cleo** spots an unstated premise that bold **Bram** rushed past on a circuit build, Bram logs a **development item** grounded in firsthand **experience**. He drafts an inactive **candidate** patch and tests it in a matched **counterfactual comparison** before **activation** advances his decision **epoch**. Even then, only later tasks and peer exchanges can demonstrate true **maturation** or cross-arena **transfer**—and if a revision misfires, **rollback** restores an earlier compass cleanly.

| Term | Meaning |
|---|---|
| **Candidate** | A newly proposed numerical character package holding edited weights and rationale on the workbench before adoption. Until it is explicitly inspected, compared, and activated, a candidate remains completely inert and steers zero live decisions. |
| **Activation** | An instant, operation-free binding switch by the *honest stage crew* that promotes an exact candidate package into active authority for its owner. Flipping that binding immediately invalidates older cached character evaluations across all of that persona's tasks. |
| **Epoch** | A monotonic generation counter that increments whenever a persona activates a different character model so the runtime can verify current decision authority. Higher epochs track version ordering alone—not age, wisdom, or verified maturity. |
| **Package digest** | A cryptographic hash covering the complete immutable character-model bundle, including lineage metadata, timestamps, and prose rationale. Because editing a note changes this hash even when every weight stays identical, a new package digest alone cannot prove the math moved. |
| **Numerical digest** | A dedicated fingerprint computed strictly from input/output semantics, tensor shapes, and canonical parameter values. Comparing numerical digests tells you straightaway whether the literal character weights changed, regardless of metadata or commentary. |
| **Forward evaluation** | Deterministic arithmetic propagating situational inputs through a persona's literal weights (`h = ReLU(Uv + c)`, `y = tanh(b + Wv + Vh)`) to compute twelve inclinations. The *honest stage crew* runs pure forward math only—with zero hidden gradient fitting, randomization, or background optimization. |
| **Development item** | A durable, persona-wide behavioral question or hypothesis on a persona's growth agenda linking triggering evidence, candidate patches, comparison results, and revisit triggers. Keeping items on the agenda lets a persona defer premature edits cleanly instead of forcing hasty weight changes. |
| **Maturation** | Lasting, helpful behavioral growth verified in *later* live work and social interactions up the *six-rung proof staircase*. Calendar time, higher epochs, frequent weight edits, and reflective prose diaries cannot establish maturation on their own. |
| **Experience** | Something a persona actually did, received, or witnessed firsthand, retained with its true source and version history. A neighbor's story counts as received peer communication—useful to learn from, yet kept distinct from firsthand personal memory. |
| **Rollback** | Deliberately switching a persona's active compass back to a retained ancestor package with a recorded reason when a newer model regresses or overgeneralizes. Restoring earlier weights leaves intervening history, open commitments, and user stops intact. |
| **Transfer** | When a conditional behavioral refinement sparked in one arena—such as a candid peer critique—genuinely improves judgment later in an unfamiliar project or relationship. True transfer carries a calibrated habit across settings without copy-pasting an old domain solution. |
| **Counterfactual comparison** | A matched, side-by-side test evaluating two character-model packages on the exact same task inputs, situational appraisals, and supporting excerpts. Holding every non-character input fixed isolates what the weight delta changed while keeping private patch rationale out of either test arm. |

---

## Context, resources & receipts

When **Cleo** prepares a design review, she leaves the bulk filing warehouse in host storage and scans a lightweight **discovery cue** first. From there, she pulls one reusable **skill** off the *community pegboard* and one **exact reference** from the *studio archive* onto her *clear workbench*. As the *honest stage crew* assembles the provider call, a **supply receipt** and a **character-use receipt** log every byte and inclination that actually entered the room.

| Term | Meaning |
|---|---|
| **Supporting asset** | Any document, dataset, script, tool schema, image, relationship note, reflection, or skill stored on the *clear workbench* or in the *studio archive* outside numerical character weights. Even when authored by the persona itself, a saved file remains an external resource rather than character parameters. |
| **Skill** | A reusable method, checklist, or practical workflow hung on the studio's *community pegboard* so personas can author, publish, discover, and adapt shared know-how. Borrowing a neighbor's skill sharpens execution without copying that neighbor's character weights. |
| **Exact reference** | A precise pointer to an immutable file revision, content digest, or byte range rather than a mutable folder path. Pinning exact versions keeps evidence and deliverables stable even if a working file is edited tomorrow. |
| **Discovery cue** | A lightweight filename, lexical/regex match, listing entry, or personal index note that helps a persona spot relevant material in host storage without bulk preloading. Matching a cue offers a search lead only—not proof of file contents or automatic prompt inclusion. |
| **Supply receipt** | An audited manifest written by the *honest stage crew* recording the exact byte ranges, tool schemas, and whole images actually sent in a provider request. It draws a crisp line between what a persona *asked* to inspect and what the reasoning engine *truly* saw. |
| **Character-use receipt** | A verifiable record binding one decision call to the exact active character package, situational appraisal, forward inclination outputs, and supplied provider payload. It establishes Rung 3 on the *six-rung proof staircase* (actual supply), while leaving behavioral impact and usefulness to higher rungs. |

---

## Collaboration, execution & recovery

Suppose **Aster** receives a user **mandate** and sends **Bram** an **invitation**, while **Dara**, **Eli**, and neighbors `F` through `J` stay uninvolved down the hall. Bram owes nothing until he authors an explicit **commitment**, and every turn must clear a **freshness fence** and record its **outbox** intent in one **atomic transition** before touching outside tools. If a crash strikes mid-flight, an **unknown effect** blocks blind replay, while an authored **wait** or **stop** states plainly whether work is paused on a dependency or closed.

| Term | Meaning |
|---|---|
| **Mandate** | The originating human or persona need together with any explicitly accepted amendments, constraints, and active user controls. A persona's internal task breakdown or partial checkpoint cannot quietly narrow or rewrite the mandate. |
| **Invitation** | A voluntary request asking another persona in the studio whether it wants to collaborate, review an angle, or pick up a slice of work. Extending an invitation—or writing a peer's name into a plan—creates zero duty until that peer explicitly accepts. |
| **Commitment** | A concrete obligation that a persona has explicitly authored and accepted for itself. Open commitments remain visible across turns, model updates, and restarts until fulfilled or honestly closed. |
| **Atomic transition** | The all-or-nothing commit rule requiring a complete `5 + 1` decision envelope to validate and persist as a single unit or leave state untouched. Timeouts and malformed responses are recorded as failures rather than executing partial prefixes or inventing fake "no-change" defaults. |
| **Freshness fence** | A pre-commit check confirming that the persona's active model epoch, mandate revision, and admitted base versions have not moved while the call was thinking. It prevents a late or stale response from overwriting newer state. |
| **Outbox** | A durable intent ledger where the *honest stage crew* commits accepted external commands or API calls before dispatching anything outside the host. Recording intent first ensures a sudden crash neither drops accepted work silently nor loses track of outbound actions. |
| **Unknown effect** | The explicit status recorded when a crash, disconnect, or missing receipt occurs *after* dispatch, leaving it uncertain whether the remote action ran. Reconciling against the real destination is mandatory before any retry so uncertain actions are not replayed blindly. |
| **Wait** | An authored, purposeful pause naming the exact external event, reply, or dependency arrival required before that blocked thread can continue. When matching observations arrive, the persona becomes eligible to decide again—distinct from both a transport failure and an ended participation. |
| **Stop** | An explicit closure of a persona's continuation—authored by the persona or the user—paired with an honest summary of completed work and remaining gaps. Once stopped, stray messages, model updates, and server restarts cannot silently pull that participant back into motion. |
