# Chapter 12 · Twelve split-second promises: observable stage-crew contracts

[← Chapter 11: Meet the Honest Stage Crew](README.md) · [Design map](../design/README.md) · [Next: Chapter 13 →](DEPLOYMENT-DECISIONS.md)

Freeze that split second inside the control booth. A power cord pulls out mid-click; two overlapping triggers lunge for Aster's microphone at once; Bram's reply slides under the heavy stage door at the exact instant a crew hand reaches up to hang a *"Waiting"* sign. Out in everyday software, those are the moments where systems quietly bluff to keep looking smooth: the second browser tab overwrites the first without a murmur, an anxious retry loop blind-fires a duplicate order after a socket blip, or a forgiving parser presses the red button on the first half of a cut-off LLM sentence. Backstage here, **the honest stage crew** refuses every single bluff.

> **What these contracts are (and are not):** Record what was actually chosen, placed on the clear workbench, inked in the outbox, dialed, and observed—and never let a cut-off, stale, or uncertain event masquerade as a clean finish. These twelve promises are **state-integrity guarantees**, never a fixed team workflow or a permission gate.

Follow the pulled-power-cord recovery board below before stepping through the twelve promises. Across the top three-step spine, **Step `1` (*Single Microphone & Freshness Fence*)** confirms the colleague's active compass epoch, brief version, and admitted input bytes while dropping stale late-arriving turns harmlessly (`fresh` →). **Step `2` (*Ink the Ledger + Durable Outbox*)** commits the accepted turn and outside intent all-or-nothing *first*—so any repeated request ID simply returns its saved receipt (`inked` →). **Step `3` (*Dial Outside World Once*)** dispatches the command, message, or order once, remembering that dialing the wire never equals confirmed arrival and local retry never duplicates committed state. From that instant, every turn lands honestly in one of three outcome lanes:

- **Lane A (Teal — *Confirmed Reality: Clean Exit or Observed Error*):** **Exit Code / Output Arrives** back down the wire → the crew runs **Log Exact Observation** verbatim → the colleague stands **Ready for Next Turn at the Bench**.
- **Lane B (Amber — *Wire Snapped Before Dispatch: Nothing Left the Building*):** A **Timeout / Refusal / Cut Stream** strikes *before* anything leaves the building → the crew runs **Log Failure (Zero Fake No-Change)** without inventing cover-up choices → a **Fresh Logged Retry (If Still Active)** may run when continuation still allows.
- **Lane C (Dashed Rose — *Crash Five Seconds After Dialing: Outside Outcome Unknown*):** The power cord pulls out five seconds *after* Step `3`'s packet already left the router. Because a dark local screen proves neither remote failure nor `$0` cost, the crew raises **Uncertain Outside Effect** and runs **Check the Real Destination First**—inspecting remote state and retained receipts *before* retrying, never blind double-sending. Reconciled reality (or honest remaining uncertainty) then enters **Fresh Turn With True Facts** so the colleague chooses the next move with open eyes.

![When the power cord pulls out mid-click: Single Microphone & Freshness Fence, Ink the Ledger + Durable Outbox, and Dial Outside World Once branch into Lane A Confirmed Reality, Lane B Wire Snapped Before Dispatch, or Lane C Crash Five Seconds After Dialing where the crew checks the real destination before any retry.](../assets/recovery.svg)

*Unplugging a local monitor never proves a remote kiln turned off—reboots preserve promises, sleeping stops, and unknown effects until checked at the destination.*

---

## 1. Exact identity, authority, and atomicity

*One live microphone per persona, even while the whole studio is roaring.* Listen to the studio floor at peak hour: Bram's structural solver is humming in an isolated background lane, Dara and Eli are trading circuit notes down the hall, and Cleo is sketching hallway clearances—all in parallel. Yet at Aster's own bench, there is only **one live microphone** (one current decision authority), stamped to exact byte versions rather than a slippery folder label like `latest-draft`. If the user amends the brief mid-breath, taps Pause, or Aster switches her character compass, her superseded draft drops cleanly onto the cutting-room floor before crossing the fence. Meanwhile, an ordinary chat note from Cleo slips quietly into Aster's inbox without blowing up unrelated work already in flight.

- **Explicit version binding:** Every adopted transition binds the exact acting persona, causal work item, mandate revision, decision epoch, active character compass package, and exact input versions. A mutable file path or friendly alias never stands in for exact content.
- **One decision authority per persona, full studio concurrency:** Independent studio colleagues and already-admitted background jobs run concurrently, while any single persona holds at most one current decision authority at a time. User mandate amendments, control changes, or active compass switches immediately invalidate stale dependent decisions. Ordinary newly arriving peer messages wait politely in the inbox without needlessly aborting independent in-flight turns.
- **All-or-nothing adoption behind the freshness fence:** Stale authority holders never cross the freshness fence to overwrite newer versions. Failed whole-response adoption commits **zero state mutations** and **zero new outbox effects**, while leaving previously accepted independent records and already-dispatched outside effects untouched.

---

## 2. Core semantic records

*Twelve ledgers in the vault—and why fixing a typo on a spice-jar label never changes the spice inside.* Suppose Bram spots a misspelled word in the prose rationale attached to his character compass and fixes the spelling without touching a single decimal weight. Did his numerical climate shift? Not by a millionth of a point—rewriting the tape on the outside of a jar leaves the recipe inside untouched. That is why **Model package** (which carries prose rationale, lineage, and evidence links) and **Numerical identity** (a separate fingerprint of the feature contract, tensor shapes, and canonical numbers alone) sit on separate lines alongside ten other studio ledgers. Any database engine conforms so long as it never blurs these twelve meanings:

| Record | Required semantic content |
|---|---|
| **Persona** | Stable owner ID, truthful creation origin, current lifecycle state, active character compass binding, and reasoning-engine configuration. |
| **Model package** | Owning persona, versioned feature contract, tensor shapes, canonical parameter values, predecessor package, persona-authored rationale, and evidence links. |
| **Numerical identity** | Separate fingerprint of feature contract, tensor shapes, and canonical parameter numbers alone—completely independent of metadata, timestamps, or prose notes. |
| **Work & participation** | Original user need, accepted mandate amendments, peer invitations and explicit acceptances, commitments, outcomes, dependencies, and continuation state. |
| **Appraisal** | Situational *weather* values, explicit known/unknown flags, supporting evidence links, applicability scope, authoring persona, and reconsideration triggers. |
| **Character use** | Exact active compass package, bound appraisal, evaluated inclination outputs, reasoning projection, actual reasoning-engine input receipt, and unique invocation ID. |
| **Resource** | Exact retained revision and raw bytes, truthful origin, lexical/regex discovery cues, required operative qualifications or warnings, and current availability. |
| **Experience** | What actually happened, arrived, or was observed, its attributable source context, and linked later outcomes (including explicit uncertainty). |
| **Development item** | Persona-owned growth hypothesis, supporting and contrary evidence links, current disposition, candidate package links, and concrete revisit trigger. |
| **Assessment** | Exact compared compass alternatives, matched appraisals and workbench resources, reasoning-engine settings, actual full responses, comparison scope, and failures. |
| **Adoption** | Exact old and new active compass bindings, current decision authority, persona rationale, actually inspected evidence basis, and post-adoption follow-up plan. |
| **Effect & delivery** | Accepted external intent, unique execution identity, dispatch and observation status, unknown outside effects, and coherent delivered artifact assembly kept distinct from user acceptance. |

---

## 3. Every ordinary persona invocation

*When the wire snaps mid-sentence, nobody presses the button on the first half.* Picture Cleo leaning into her microphone—*"Archive the old circulation sketch, send Bram the revised doorway dimensions, and—"*—when the provider socket drops dead. If an overeager crew executed the valid-looking opening clause of her severed sentence, the old sketch would vanish into the vault without the new dimensions ever reaching Bram's desk. Worse yet, if the crew quietly penciled in *"Cleo chose no-change on character maintenance"* just to tidy up the broken call, the ledger would testify to a choice Cleo never made.

- **Complete oak-bench and compass input:** Every ordinary call to the **Shared Reasoning Engine** supplies **Today's Open Commission** (verbatim brief, accepted changes, kept promises, and active user pause/stop controls) alongside the `12` inclinations evaluated from the **Active Character Compass**. On the clear workbench beside them sit **Chosen Workbench Pages**, fresh tool outputs or peer replies, character care and archive/pegboard duties, and next-compass/next-workbench setup duties.
- **Whole-response (`5 + 1`) stage-crew gate:** Every accepted response explicitly answers all five bench checks in [Persona core](../design/PERSONA-CORE.md#6-five-responsibilities-in-every-ordinary-call) (*Today's craft*, *Character care*, *Archive & pegboard*, *Next compass state*, and *Next clear workbench*) plus explicit *Step-forward choice*. The **Honest Stage-Crew Gate** validates the **entire** turn before moving to *Accepted → Ink & Run*—routing any truncated, malformed, or ambiguous reply to *Cut Off / Malformed → Drop* so zero half-sentences ever press a button.
- **Zero fake `'chose no-change'` cover-ups:** A calm, concise `no-change` is valid only when authored by the colleague itself. Failed, refused, or timed-out calls **never** receive a host-synthesized `no-change`. User pause, stop, and cancel controls, token and cost logs, and transport receipt retention stay live even when the gate drops a cut-off response.
- **Distinct milestones on the six-rung proof staircase:** Authoring a proposal, saving an accepted record, actually supplying it to the reasoning engine, observing external execution, and achieving a useful behavioral outcome remain distinct facts in both storage and the UI.

---

## 4. Numerical patching, evaluation, and activation

*Changing your own compass in one quiet beat between swings.* When Bram decides to retune his `18 → 12` climate weights (`M0 → M1`) so he flags structural premises earlier, he never swaps compasses mid-swing while shell commands are flying. First he writes literal coordinate edits against exact old values and actually *opens and reads* the side-by-side comparison outputs—or states out loud that he is taking an unassessed exploratory leap, rather than pretending a report's filename counted as reading its pages. Only then does he step into a **dedicated, operation-free beat** that switches his active compass and flushes old cached inclinations across every project carrying his name.

- **Exact literal coordinate patches:** Every patch specifies the exact base model package, owning persona, expected old coordinate values, valid tensor indices, finite new numbers, and a persona-authored rationale citing originating observations or an explicit exploratory hypothesis. Submitting unchanged numeric values is logged truthfully as a **numerical no-op**—a metadata-only package hash change never masquerades as parameter learning.
- **Deterministic forward math:** Evaluating a character compass logs exact appraisal inputs, known/unknown masks, the deterministic forward function, and exact inclination outputs. Invalid shapes or nonfinite arithmetic fail explicitly. Output diffs apply strictly to the compared appraisals—never claiming global equivalence across unmeasured weather.
- **Genuine inspection before activation (typed evidence):** Candidate packages stay inactive until separately adopted. To activate a candidate on the basis of a comparative assessment, the persona must actually inspect both the candidate and the assessment body—glancing at metadata pointers never counts. Activation on an explicit exploratory rationale stays completely welcome so long as it never claims reliance on uninspected assessment bodies. Storage keeps **named**, **read**, **selected**, and **fully supplied** evidence cleanly typed.
- **Atomic, operation-free activation:** Activating a candidate—or rolling back to an ancestor compass—runs in an **operation-free decision** checked behind the freshness fence against the exact expected active binding. It atomically switches identity-level compass authority and invalidates cached inclination evaluations across **every** participation of that persona. Taking fresh actions under the new climate requires a fresh subsequent turn under the new authority.
- **Honest reconciliation, stale candidates, and ancestor rollback:** Unknown activation outcomes block assumptions until reconciled. Stale candidates built on superseded bases are **never** silently rebased or merged, and rolling back to an ancestor compass preserves all intervening history, open duties, and uncertain outside effects intact.

---

## 5. Appraisals and temporal order

*Yesterday's storm report isn't Wednesday's sky—and an epiphany at the bottom of the page cannot travel backward to steer the top.* If Aster judged a hillside brief "highly ambiguous" on Tuesday morning before three soil surveys arrived on Wednesday, the stage crew never scratches out Tuesday's date to make her old weather reading look freshly measured. Nor can Aster announce inside Turn 5 that a brand-new weather appraisal she *requests at the bottom of Turn 5* somehow steered the reasoning that already produced Turn 5.

- **Explicit reuse provenance:** Reused situational appraisals keep their originating decision, bound evidence versions, applicability scope, and the persona's explicit judgment that they still fit—newly arriving events never silently convert an old appraisal into a fresh measurement.
- **Numeric cache clearing vs. semantic reconsideration:** Changing active compass weights automatically invalidates cached numeric inclination outputs, whereas judging whether the situational *weather* itself calls for a fresh semantic re-appraisal stays with the persona.
- **Strict causal ordering:** A refreshed appraisal must be numerically evaluated **before** the reasoning-engine call that consumes its inclination outputs. An evaluation requested inside a response can never claim to have informed that same response. Independent work that does not depend on the refresh may still proceed under the existing evaluated character.
- **Labeled unknown-input baselines:** Baselines containing unknown situational inputs stay explicitly labeled as unknown-input baselines, and UI charts must either reflect the exact active compass model or clearly mark historical views.

---

## 6. Experience indexing, development continuity, and late feedback

*Three echoes from one broken test aren't three lived scars—and next month's postcard updates today, not last month's diary.* When an anxious webhook fires three duplicate alerts at Dara about the exact same failed circuit test, Dara lived through **one** failure, not three. And when a homeowner sends a postcard thirty days after move-in noting that a kitchen island pinches the breakfast rush, that late dispatch updates what Cleo knows *today* on an open growth hypothesis that outlived the house job—without sneaking back into the archive to doctor what she knew on delivery afternoon.

- **Single-event indexing and five epistemic source types:** Real attributable events are indexed once under stable source IDs so repeated alerts never multiply into duplicate memories. Storage keeps **observed facts**, **received claims**, **persona interpretations**, **hypothetical comparisons**, and **imported examples** sharply distinct.
- **Persona-driven, scoped cross-work search:** Searching lifetime experiences across earlier projects is explicitly chosen by the persona and returns scoped pointers—never silently dragging old task obligations into current work or dumping full raw archives onto the clear workbench.
- **Task-surviving development items:** Identity-level development items live on after individual projects close. Deferrals carry a concrete revisit condition (or close honestly). Whenever matching future events surface an item, the stage crew presents the match cleanly without preaching a moral or forcing a weight edit.
- **Non-revisionist late feedback and five follow-up states:** Late feedback links directly back to the original experience and adoption follow-up—updating what is known **now** without rewriting earlier decision records. Storage and UI keep **adopted and under observation**, **supported**, **unassessed**, **regressed**, and **rolled back** distinct.

---

## 7. Resources, selective discovery, and supply

*Spotting a book's spine on a high shelf isn't reading page 42—and the crew never takes secret scissors to an oversized packet.* When Eli runs a regex search across the studio archive or scans the community pegboard for a timber-framing checklist, a title match does not teleport those bytes onto his clear workbench—and reading a memo *mentioning* a CAD drawing never supplies the drawing itself. If Eli bundles a massive packet that trips the reasoning provider's context ceiling, the stage crew never snips off the bottom pages in the dark. Instead, it hands back a plainly labeled recovery index so Eli chooses the exact excerpts he wants on the bench.

- **Exact bytes and attached warnings:** Resource records preserve exact selected bodies or line/byte ranges, source versions, required operative qualifications, active warnings, and dependencies. A search hit or discovery cue is never executable authority or read evidence, and a note referencing another file never supplies that file's bytes.
- **Bulk warehouse outside, known tools direct:** The bulk tool, skill, and history catalogue stays locked outside both provider API payloads and reasoning-engine context, while personas invoke familiar current tool interfaces directly without mandatory rediscovery. Storage still records **discovery**, **reading**, **selection**, **provider exposure**, **invocation**, and **observation** as six distinct facts—without ever forcing six sequential turns.
- **Lineage across renames and honest vanished bytes:** Renaming, splitting, merging, or retiring files preserves exact version lineage, and current file paths never rewrite historical supply receipts. If an underlying file vanishes, it stays honestly unavailable—a saved hash never pretends to resurrect missing bytes.
- **Shared skills on the community pegboard:** Shared skills retain both original source versions and adapted revisions, discovery cues, dependencies, and observed real-world usage—never confusing *hanging* a skill on the pegboard with *using* it or *proving* it helped.
- **Honest provider-capacity recovery:** On a genuine provider context-capacity refusal, the stage crew returns an explicitly labeled recovery view with metadata and exact pointers so the persona selects excerpts deliberately. It **never** silently truncates text, pretends metadata headers counted as full reading, or replays already-finished commands.

---

## 8. Coherent execution and provenance

*Ink the outbox before throwing the switch—and a green calculator screen never proves the bridge will stand.* Before the stage crew fires a single outside command for Bram, it seals his accepted turn and durable outbox intent atomically so no action ever slips off the books. While Bram can chain fresh internal studio drafts whose exact bytes are already established inside that turn, he can never read the output of an outside shell script inside the very turn that just asked to run it. Just as vital, confirming a structural solver is *installed*, confirming Bram *ran* it, and proving the bridge design is *sound* stay three separate truths—while bold, unverified napkin sketches remain welcome whenever labeled unverified.

- **Atomic outbox before dispatch, no same-turn external consumption:** Accepted internal state and external-effect intents persist to the durable outbox together atomically. External dispatch starts only after commit, honors explicit step dependencies, and never lets an operation consume an unobserved external result requested in that same decision.
- **Same-turn chaining for established internal bytes:** Coherently saved internal studio artifacts whose exact bytes and accepted IDs are already established within the turn *may* feed explicitly dependent operations in that same response—without ever substituting for pending external imports, host commands, or remote API responses.
- **Availability ≠ execution ≠ verified correctness:** Storage separates **tool availability**, **actual execution**, and **verified correctness**—running a tool never proves correctness automatically, and unverified exploratory outputs stay valid when clearly labeled unverified. Every host execution records exact working directory, tool or service identity, environment or account binding, and observed outputs, while missing tools or directories fail explicitly rather than falling back silently.
- **Honest background job tracking:** Isolated background jobs track owning persona, originating decision, exact inputs, submission/launch/terminal states, and partial or complete output observations. Sending a cancellation signal **never** proves a process actually exited, and stale operating-system PIDs after a host reboot are **never** assumed to be live studio jobs.

---

## 9. Retry, crash, and uncertainty recovery

*Power cord pulled five seconds after dialing—when the packet already left the router.* Suppose Aster green-lights a kiln controller or outside webhook: Step `2` (*Ink the Ledger + Durable Outbox*) commits her intent, Step `3` (*Dial Outside World Once*) sends the packet out the router—and the power cord yanks out five seconds later before the HTTP receipt arrives (dashed-rose **Lane C** on the recovery board). Did the remote kiln fire or drop the packet? Did an LLM provider meter charge tokens a heartbeat before a socket reset? Unplugging a local monitor never proves a remote kiln turned off. Instead of panicking and blind double-sending in the dark, the stage crew reboots, keeps promises and sleeping stops intact, flags **Uncertain Outside Effect**, and runs **Check the Real Destination First** before anyone touches Retry.

- **Idempotent request IDs and explicit conflicts:** Repeating an exact request ID with identical content returns its saved receipt and disposition, whereas submitting altered content under the same request ID fails with an explicit conflict. Missing historical receipts stay honestly unavailable, and local retries never duplicate committed state.
- **Five effect states and destination check before retry:** Storage separates **prepared**, **unattempted**, **observed failure**, **completed**, and **uncertain outside effect**. Uncertain post-dispatch effects must be checked against real destination state and retained receipts **before** repeating—a dark local screen never proves remote non-execution or `$0` cost, and reconciled reality (or honest remaining uncertainty) feeds a **Fresh Turn With True Facts**.
- **Single-microphone check on retained responses:** Complete responses retained across an interruption adopt only while their original turn microphone (decision authority) and input bytes still clear the **Single Microphone & Freshness Fence**. Host reboots never resurrect superseded drafts, deferred old plans, or expired authority IDs as fresh live work.
- **Fresh logged pre-dispatch retries (Lane B):** When the wire snapped before dispatch (*Nothing Left the Building*) so zero decision or effect was committed, the crew logs the failure with **zero fake `no-change`** entries and may run a **Fresh Logged Retry (If Still Active)** when continuation allows. Recovery **never** blind-replays outside tools, **never** lets half-sentences press a button, and always reports unknown remote charges honestly.

---

## 10. Messages, waits, and continuation races

*The note sliding under the door in the exact millisecond the "Waiting" sign hooks onto the nail.* Watch Aster close her turn with *"Wait until Bram sends the roof-pitch numbers,"* and in the exact split second while the crew hand is hooking her *Waiting* sign onto the door, Bram's roof-pitch note whispers across the threshold beneath his boots. Without an atomic admission fence, that note would sit unseen on the floorboards while Aster slept forever. Yet if the user had hung a red **Stopped** tag on Aster's bench instead, not ten urgent knocks from Bram—nor a late background solver finishing at 3 a.m.—could quietly switch her lamp back on.

- **Message provenance vs. reading:** Messages bind exact sender, recipient, work context, full content, and referenced artifact versions—keeping inbox **delivery** distinct from recipient **acknowledgment** and **interpretation**.
- **Atomic admission-boundary wait reconciliation:** Registering a wait atomically reconciles matching arrivals occurring after the decision's admission boundary so in-flight replies never get stranded, while older unrelated messages never falsely satisfy a fresh wait. Ordinary replies from child or delegated work keep their true origin without silently creating parent-group membership or ongoing parent duties.
- **Stop ≠ pause ≠ wait:** Matching arrivals can wake an eligible **wait**, whereas a peer message, a compass model update, a late background-tool result, or a host restart **never** silently resumes a **stop** or overrides a user **pause**.

---

## 11. Review, warnings, and coherent release

*Shifting one corridor wall ten minutes after sign-off voids the stamp—and halting a repair never tears down a warning sign.* Suppose Cleo measures every doorway on Revision 4 of a floor plan and stamps egress widths approved, and ten minutes later Bram nudges one corridor wall three inches inward to save Revision 5. Revision 4's green stamp refuses to slide onto Revision 5—and Bram cannot staple Revision 5's corridor sheet onto Revision 4's egress table and ship the mixed bundle as reviewed. By the exact same rule, if Aster pins an authoritative warning tag onto a shared pegboard skill and later aborts a half-finished repair turn, stopping the repair never rips off her warning tag—while a critical quote copied out of peer chatter never acts as an automatic host lock.

- **Exact byte and criteria binding:** Reviews bind the exact subject revision and bytes, inputs, criteria, reviewer identity, and adopted independence policy. Modified inputs never silently inherit an earlier pass.
- **Enduring warnings and non-veto peer quotes:** Feedback **delivery**, **reading**, **acknowledgment**, **disposition**, and **actual repair** stay five distinct facts. Primary-authored warnings retain their accepted scope: stopping a repair never clears an active warning, failed patches never revive unqualified guidance, and copied peer criticism is never an automatic host veto.
- **One coherent release assembly:** Final delivery binds **one coherent assembly of artifact versions** to the current mandate rather than shipping mixed revisions under an outdated review. Storage and UI keep **activity**, **delivery**, **user acceptance**, **outside validation**, and **full mandate completion** distinct.

---

## 12. Migration, retention, and `UR-052` boundaries

*Moving house with clean books, honest deletion borders, and zero cages (`UR-052`).* Whether upgrading database schemas at midnight, retiring an archived workspace, or backing a bold twenty-step engineering experiment, the stage crew tells the unvarnished truth and stays out of the actor's creative lane. Schema migrations never invent a fake childhood, local deletions never pretend they clawed back copies already emailed across the internet, and [UR-052](../USER-REQUIREMENTS.md#no-application-limits-or-safety-gates) bans artificial turn quotas and approval cages outright while keeping state records airtight and user controls instant.

- **Truthful migration:** Migration preserves original bytes, historical schemas, active character compasses, user controls, open duties, unresolved outside effects, and real creation provenance—never fabricating past learning or reclassifying static text profiles as earned numerical maturation.
- **Honest erasure limits:** Erasure, retirement, and accidental data loss report actual local outcomes plainly without promising reclamation of copies already held by outside systems.
- **Uncaged work under `UR-052` with full integrity and privacy:** Application turn quotas, forced edit cadences, hidden semantic selectors, and safety or approval gates remain removed altogether under [UR-052](../USER-REQUIREMENTS.md#no-application-limits-or-safety-gates). At the same time, the stage crew preserves strict structural validity, exact ledgers, immediate user stop/pause/cancel controls, and honest reporting of external provider, host, or physical limits. Shared or exported records never expose private credentials or unredacted user secrets.

---

*Those twelve handoff promises hold whether the stage crew runs on a single quiet workstation or a distributed cloud cluster. Because different hosts pick different engines, databases, and hardware under the hood, every deployment owes its users ten plain-English labels right on the outside of the box.*

**[← Chapter 11: Meet the Honest Stage Crew](README.md) · [Continue to Chapter 13: Ten Honest Labels on the Box →](DEPLOYMENT-DECISIONS.md)**
