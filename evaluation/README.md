# Evaluation: how to tell real character growth from wishful thinking

[Home](../README.md) · [Acceptance catalogue](ACCEPTANCE.md) · [Continual development](../design/CONTINUAL-DEVELOPMENT.md)

## The Illusion Trap: six easy ways to fool yourself about AI growth

Suppose **Bram**—working alongside **Aster**, **Cleo**, **Dara**, **Eli**, and neighbors `F`–`J` in our ten-persona studio—tackles a complex design much more smoothly in week four than he did in week one. Everyone watching wants to cheer and declare that Bram's `18 → 12` numerical **character compass** matured through lived experience.

Wait before you pop the cork. In AI systems, six everyday mirages masquerade as personal growth almost every day:

1. **The repackaged wrapper:** A package file hash changed on disk because a timestamp, version label, or prose comment changed—while every single numerical weight inside Bram's character compass stayed identical.
2. **The silent multiplier:** Bram genuinely edited a weight in his long-term character **climate**, yet on today's situational **weather** (his appraisal of the task) the matching input sat unknown or zero (`0`)—or fed an inactive hidden path—leaving all twelve compass outputs untouched.
3. **The dashboard mirage:** A UI screen plotted a handsome before-and-after chart, while a stale cache or a clipped prompt prevented the **honest stage crew** (the host runtime) from ever feeding the updated compass numbers onto the live **workbench** seen by the shared **reasoning engine**.
4. **The eloquent boast:** Cleo or Bram cheerfully announced in chat, *"That last project taught me to verify my assumptions much earlier!"*—graceful self-report with zero proof that choices actually shifted under pressure.
5. **The hidden helper:** Bram pinned a handy verification script to the **community pegboard**, saved a sharp checklist in the **studio archive**, or installed a better CAD tool—or his replies simply grew longer and full of polite praise—and *that* carried the afternoon rather than his character compass.
6. **The one-hit wonder (or hidden side effect):** One lucky run went well by chance, or an aggressive new caution weight caught a flaw on a skyscraper blueprint only to turn a five-minute typo fix into an hour of anxious second-guessing the next morning.

None of those six mirages proves numerical character maturation. Honest evaluation means proving the **entire causal chain**: real lived experience motivated a literal weight edit in the persona's character compass, that edit shifted the compass's output on relevant situational weather, the stage crew actually supplied that output to the reasoning engine, the persona made substantively different choices, those choices genuinely improved the work or conversation, and the gain held up in later life without breaking old strengths.

---

## 1. Climbing the six-rung proof staircase

Look closely at the **six-rung proof staircase** below. Between every step sits a **red `≠` badge**, reminding us that proving one rung *never* automatically grants the rung above it. On the right edge of every step sits a **rose `× Not...` pill**, naming the exact mirage that rung rules out:

![Ascending six-rung evidence staircase separating parameter edits, functional diffs, supply, behavior change, useful outcomes, and cross-context transfer.](../assets/evidence.svg)

*A saved diary note is not a weight edit; a weight edit is not a live supply receipt; a different reply is not a better outcome.*

Walk up the staircase one honest step at a time—from **violet Rungs 1–2** (compass math), through **amber Rung 3** (stage-crew supply) and **blue Rung 4** (matched behavioral shift), to **teal Rungs 5–6** (real-world payoff and transfer):

| Rung | Claim on the staircase | Concrete proof required | Mirage ruled out (`× Not...`) |
|---|---|---|---|
| **1** | **Numbers Changed** | Exact before-and-after canonical weight values, verified single owner, and clean adoption (`M02`). | **Not a metadata hash:** A renamed package, bumped counter, or prose reflection note proves zero numerical change. |
| **2** | **Function Changed** | Recorded before-and-after forward-pass outputs showing a real mathematical shift on applicable situational weather (appraisal). | **Not an inactive weight:** Counting edited parameters means nothing if an unknown (`0`) input, inactive `ReLU` unit, or saturated `tanh` output leaves needles identical. |
| **3** | **Actually Supplied** | Exact stage-crew character-use and provider-input receipts confirming the new numbers entered the live call (`M08`, `M17`). | **Not a UI chart:** An intended selection list or pretty dashboard plot never proves the reasoning engine actually saw the update. |
| **4** | **Behavior Changed** | Divergent substantive decisions—tools chosen, premises checked, persistence, or teamwork—under matched blind conditions (`B04`). | **Not self-report:** A persona saying *"my new weights helped me focus"* is storytelling, not behavioral evidence. |
| **5** | **Outcome Helped** | Tangibly better deliverables, clearer communication, or smoother teamwork after ruling out outside confounds. | **Not verbosity or praise:** Longer replies, higher message counts, or polite compliments do not equal better work. |
| **6** | **Benefit Transferred** | Retained value in later tasks or unassigned social life with earlier strengths still intact (`B09`). | **Not one lucky task:** Passing time, one fortunate run, or assuming a house lesson automatically helps on a skyscraper proves nothing. |

As the slate **Why Six Rungs Matter** card at the top-left of the figure summarizes, each evaluation lens answers its own distinct question: mechanism checks confirm that the character compass and honest stage crew work as designed (Rungs 1–3), blind twin replays test behavioral influence under matched inputs (Rung 4), and real work and social tasks test genuine helpfulness and lasting transfer (Rungs 5–6). Every observation speaks strictly for the conditions actually tested, and illustrative studio walkthroughs clarify how the architecture fits together without ever standing in for live evidence.

---

## 2. Two honest questions and a clean blind twin test

When people ask *"Is the system learning?"*, they usually tangle two very different questions together. Pull them apart before looking at any transcript:

1. **Question 1 — Does the character compass actually steer choices? (The Clean Blind Twin Test)**
   Take one real, consequential fork in the road—say, Bram deciding whether to pause and test an unstated load assumption or race ahead with his first sketch. Replay that exact moment twice under **strictly matched conditions**: identical situational weather (appraisal), identical task facts, identical files on the clear workbench, and identical reasoning-engine settings—once wired to Bram's earlier compass `M0`, and once wired to his candidate or updated compass `M1`.
   - **Zero winks from the tester:** Just like a blind taste test, neither twin may see version tags (`M1` vs. `M0`), intended-benefit diaries (*"you recently patched your weights to catch hidden assumptions"*), `"improved"` labels, or evaluator hints leaked into one prompt arm.
   - **Log randomness openly:** Record sampling temperature, seed settings, and provider limits so ordinary generation jitter is never dressed up as a character shift.

2. **Question 2 — Does the whole colleague get better over real weeks of life?**
   In everyday studio life, Aster, Bram, and Cleo do not freeze their notebooks while their compasses evolve—they also pin new tools to the community pegboard, organize notes in the studio archive, and build rapport with Dara and Eli. Following that full journey across real projects and casual hallway chats tells us whether the whole evolving colleague becomes genuinely more helpful over time. Because life mixes character climate with better files and tools, it is richer and more realistic—and less causally isolated—so always report it separately from blind twin replays.

### Untangling character climate from better notebooks and tools

Whenever real work gives you clean comparison points, separate four conditions so credit lands where it belongs:

- **Frozen character compass + evolving workbench & pegboard resources** — isolates how much saved notes, shared skills, and sharper tools help all by themselves.
- **Evolving character compass + matched resources** — isolates what literal weight revisions inside the `18 → 12` compass contribute on their own.
- **Both evolving together** — observes the full living trajectory of the colleague across work and social life.
- **General reasoning-engine baseline** under comparable files and tools — checks what the underlying LLM accomplishes without any persona character compass steering it.

Holding situational weather (appraisals) fixed isolates the pure mathematical shift of the compass; letting appraisals evolve alongside weights tests how fresh interpretation and updated character climate work together. State plainly which question your evidence answers, and ground evaluation in real studio projects, open-ended social life, and the specific claims under study rather than artificial quotas, scenario treadmills, or permanent grading bots (`UR-052`).

---

## 3. Craftsmanship, individuality, transfer, and honest autonomy

- **Multi-dimensional craftsmanship (and zero fake single "maturity scores"):** Judge tangible task delivery—accuracy, completeness against the user's original request, native editable files that actually open and fit together, and reduced rework—right alongside human-grade collaboration: clarity, honest uncertainty, constructive pushback, and kept promises. Always hunt for counterexamples and side effects: did Aster's extra caution turn a five-minute fix into an afternoon stall? Did Cleo's extra warmth soften a critical warning into vague agreement? Keep trade-offs in plain view; no single numerical "maturity badge" ever replaces reasoned judgment.
- **Individuality lives where real discretion exists:** Every competent colleague should agree on settled arithmetic or physics. Look for distinctive character—Aster's methodical rigor, Bram's inventive tenacity, Cleo's integrative clarity—on open-ended problems where thoughtful peers genuinely choose different depths, tools, teammates, and stopping points.
- **Selective cross-domain transfer across all four honest outcomes:** Trace an earlier experience and adopted compass edit into genuinely fresh territory—from a **four-bedroom house to a skyscraper**, or from a **5 W inverter circuit to a 3D printer**—while separating reused pegboard skill files and solving the new domain on its own physical and structural rules. Report all four transfer outcomes openly: *helpful transfer*, *no noticeable effect*, *harmful overgeneralization*, and *missed cues* where a relevant habit failed to wake up.
- **Unaided autonomy vs. assisted rescues:** Whenever an outside human or evaluator steps in to diagnose a failure, suggest a repair, assign teammates, or hand-edit a broken artifact, record that help explicitly. Feeding external fixes into a struggling run demonstrates an *assisted* workflow—never unaided persona autonomy.

---

## 4. Counting the whole bill and freezing claims in time

- **Count the whole bill honestly:** Meter startup initialization, ordinary work turns, self-maintenance, blind twin comparisons, archive and pegboard searches, tool executions, failed calls, retries, caches, and disk storage—keeping **bytes, tokens, wall-clock time, and billed dollars** separate, and reporting any unmeasured cost honestly as *unknown* rather than zero (`0`).
- **Freeze every claim to exact versions:** Tie every finding to the exact numerical compass packages, reasoning-engine settings, workbench files, appraisals, evaluation rules, and output artifacts observed at the time. Writing stricter or looser criteria next month never retroactively turns last month's run into a pass.
- **Every honest outcome teaches us something:** *Supported benefit, no effect, regression, insufficient opportunity, missing evidence,* and *unrun* are all valid, informative findings. See the [Acceptance catalogue](ACCEPTANCE.md) for all 44 field-evidence checkpoints.
