# System contracts: twelve moments where software usually cuts corners—and how the runtime keeps its word

[Implementation guide](README.md) · [Design guide](../design/README.md) · [Traceability](REQUIREMENTS.md) · [Acceptance](../evaluation/ACCEPTANCE.md)

Everyday software cuts quiet corners whenever timing gets messy. Two browser tabs click Save at once, and the second silently overwrites the first. A socket drops after sending an order, and an eager retry loop ships a second crate. An LLM cuts off mid-sentence, and a forgiving parser presses the button on the first half anyway. Inside our ten-persona studio, **the honest stage crew** refuses every one of those shortcuts.

> **What these contracts are (and are not):** Record what was actually chosen, placed on the clear workbench, executed, and observed—and never let a half-cut, stale, or uncertain event masquerade as a clean success. These are **state-integrity guarantees**, never a fixed team workflow or a permission gate.

Walk through the recovery map below before reading the twelve rules. Across the top row, **Step `1` (Current Decision & Freshness Fence)** verifies that the persona's active character compass epoch, mandate revision, and admitted input versions have not moved underfoot. **Step `2` (Atomic Commit + Outbox Intent)** writes accepted state and external-effect intent to the durable **outbox** all-or-nothing *before* touching the outside world. **Step `3` (Dispatch Once)** then runs the external command or API call without pretending dispatch equals completion. From there, every turn lands honestly in one of three lanes:

- **Lane A (Teal — Confirmed Outcome):** A real exit code, output, or receipt comes back, is recorded verbatim, and feeds the persona's next eligible turn.
- **Lane B (Amber — Pre-Dispatch or Transport Failure):** A timeout, provider refusal, or malformed envelope happens *before* anything is adopted—the crew logs the failure, invents **zero fake `no-change` entries**, and permits a fresh, separately logged recovery call when eligible.
- **Lane C (Dashed Rose — Crash or Missing Receipt After Dispatch):** Power fails *after* Step `3` already sent an outside request. Because a local crash proves neither remote failure nor `$0` cost, the crew flags an **Unknown Outside Effect** and checks the **real destination** and retained receipts *before* any retry—never auto-replaying uncertain actions. A fresh persona decision then chooses the next step from those reconciled facts (or honest remaining uncertainty).

![State machine tracing freshness-checked decisions through atomic commit and single dispatch to confirmed observations, pre-dispatch failure recovery, or post-dispatch reconciliation.](../assets/recovery.svg)

*Missing confirmation means the outside outcome is unknown—never assumed success or permission to auto-replay.*

---

## 1. Exact identity, authority, and atomicity

*One microphone per persona, all-or-nothing turns.* Why can't two overlapping triggers speak *as Aster* at the exact same second—or bind a decision to a loose folder name like `latest-draft`? Across the studio, **Aster**, **Bram**, **Cleo**, **Dara**, and **Eli** can all think and build in parallel while isolated background jobs hum along beside them, yet Aster herself holds only **one live microphone** (one current decision authority) stamped to exact input versions. If the user amends the project brief mid-turn, clicks Pause, or Aster activates a new character compass, her stale in-flight draft is discarded cleanly. Meanwhile, a casual chat reply from Cleo waits politely in Aster's inbox without blowing up unrelated work in flight.

- **Explicit version binding:** Every adopted transition binds the exact acting persona, causal work item, mandate revision, decision epoch, active character compass package, and exact input versions. A mutable file path or friendly alias never identifies exact content.
- **One decision authority per persona, full studio concurrency:** Independent personas (`Aster` through `J`) and already-admitted background jobs run concurrently, while any single persona holds at most one current decision authority at a time. User mandate amendments, control changes, or active compass switches immediately invalidate stale dependent decisions. Ordinary newly arriving peer messages wait in the inbox without needlessly aborting independent in-flight turns.
- **All-or-nothing adoption behind the freshness fence:** Stale authority holders never cross the freshness fence to overwrite newer versions. Failed whole-response adoption commits **zero state mutations** and **zero new outbox effects**, while leaving previously accepted independent records and already-dispatched outside effects untouched.

---

## 2. Core semantic records

*Twelve records a database must never blur together.* Suppose Bram fixes a spelling mistake in the rationale note attached to his character compass without changing a single decimal weight. Did his numerical climate change? No—rewriting the label taped to a spice jar does not change the recipe inside. That is why **Model package** (which carries prose rationale, lineage, and evidence links) and **Numerical identity** (a separate fingerprint of the feature contract, tensor shapes, and canonical numbers alone) stay cleanly separated alongside ten other recoverable studio records. Any database schema conforms so long as it preserves all twelve meanings faithfully:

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

*Why a half-cut reply never presses a button.* Imagine Cleo is dictating her turn—*"Archive the old circulation sketch, send Bram the revised doorway dimensions, and..."*—when the provider connection drops mid-sentence. If the stage crew ran the valid-looking first half of her cut-off message, the old sketch would vanish without the new dimensions ever reaching Bram. Worse still, if the crew quietly filled in *"Cleo chose no-change on character maintenance"* to close out the broken call, the studio books would record an intention Cleo never authored.

- **Complete workbench and compass input:** Every ordinary call to the shared reasoning engine supplies the current need and accepted amendments, open obligations, active user controls, and evaluated inclinations from the active character compass. On the clear workbench beside them sit fresh observations, character and resource maintenance duties, and next-state/next-context preparation duties.
- **Whole-response (`5 + 1`) validation:** Every accepted response explicitly covers all five responsibilities in [Persona core](../design/PERSONA-CORE.md#6-five-responsibilities-in-every-ordinary-call) plus explicit continuation. The runtime validates the **entire** envelope before adopting any substantive operation—never executing a valid-looking prefix from a malformed, truncated, or ambiguous output.
- **Zero fabricated dispositions:** A concise, reasoned `no-change` is valid only when authored by the persona. Failed, refused, or timed-out calls **never** receive a host-synthesized `no-change`. Operator cancellation and stop controls, token and cost accounting, and transport receipt retention stay active even when validation rejects a response.
- **Distinct milestones on the six-rung proof staircase:** Authoring a proposal, saving an accepted record, actually supplying it to the reasoning engine, observing external execution, and achieving a useful behavioral outcome stay distinct facts in both storage and the UI.

---

## 4. Numerical patching, evaluation, and activation

*Trying on a weight change in a quiet beat.* When Bram decides to adjust his `18 → 12` climate weights so he surfaces structural assumptions sooner (`M0 → M1`), he never swaps compasses mid-swing while running shell scripts. First he proposes literal coordinate edits against exact old values and actually *reads* the matched comparison outputs—or states honestly that he is taking an unassessed exploratory leap rather than pretending a report title counted as reading the body. Only then does he activate the new compass in a **dedicated, operation-free beat** that clears old cached inclinations across every project he belongs to.

- **Exact literal coordinate patches:** Every patch specifies the exact base model package, owning persona, expected old coordinate values, valid tensor indices, finite new numbers, and a persona-authored rationale citing originating observations or an explicit exploratory hypothesis. Submitting unchanged numeric values is recorded honestly as a **numerical no-op**—a metadata-only package hash change never counts as parameter learning.
- **Deterministic forward math:** Evaluating a character compass logs exact appraisal inputs, known/unknown masks, the deterministic forward function, and exact inclination outputs. Invalid shapes or nonfinite arithmetic fail explicitly. Output diffs apply strictly to the compared appraisals—never claiming global equivalence across unmeasured weather.
- **Genuine inspection before activation (typed evidence):** Candidate packages stay inactive until separately adopted. To activate a candidate on the basis of a comparative assessment, the persona must actually inspect both the candidate and the assessment body—glancing at metadata pointers never counts. Activation on an explicit exploratory rationale remains welcome so long as it never claims reliance on uninspected assessment bodies. Storage keeps **named**, **read**, **selected**, and **fully supplied** evidence cleanly typed.
- **Atomic, operation-free activation:** Activating a candidate—or rolling back to an ancestor compass—runs in an **operation-free decision** checked behind the freshness fence against the exact expected active binding. It atomically switches identity-level compass authority and invalidates cached inclination evaluations across **every** participation of that persona. Taking fresh actions under the new climate requires a fresh subsequent turn under the new authority.
- **Honest reconciliation, stale candidates, and ancestor rollback:** Unknown activation outcomes block assumptions until reconciled. Stale candidates built on superseded bases are **never** silently rebased or merged, and rolling back to an ancestor compass preserves all intervening history, open duties, and uncertain outside effects intact.

---

## 5. Appraisals and temporal order

*Yesterday's weather isn't today's forecast—and math cannot travel backward in time.* If Aster judged a design brief "highly ambiguous" on Tuesday before three site surveys arrived on Wednesday, the stage crew never quietly stamps Tuesday's weather reading with Wednesday's date to make it look freshly measured. Nor can Aster claim inside Turn 5 that a brand-new weather appraisal she *requests inside Turn 5* somehow shaped the reasoning that already produced Turn 5.

- **Explicit reuse provenance:** Reused situational appraisals retain their originating decision, bound evidence versions, applicability scope, and the persona's explicit judgment that they still hold—newly arriving events never silently convert an old appraisal into a fresh measurement.
- **Numeric cache clearing vs. semantic reconsideration:** Changing active compass weights automatically invalidates cached numeric inclination outputs, whereas deciding whether the situational *weather* itself warrants a semantic re-appraisal remains the persona's choice.
- **Strict causal ordering:** A refreshed appraisal must be numerically evaluated **before** the reasoning-engine call that consumes its inclination outputs. An evaluation requested inside a response can never claim to have informed that same response. Independent work that does not depend on the refresh may still proceed under the existing evaluated character.
- **Labeled unknown-input baselines:** Baselines containing unknown situational inputs stay explicitly labeled as unknown-input baselines, and UI charts must either reflect the exact active compass model or clearly mark historical views.

---

## 6. Experience indexing, development continuity, and late feedback

*Hearing the same rumor twice isn't two lived memories—and next month's postcard updates today, not last month's diary.* When three webhook retries notify Dara about the exact same failed test run, she lived through **one** test failure, not three. And when a client writes a month after move-in that a kitchen island blocks morning traffic, that late postcard updates what Cleo knows *now* about a long-arc growth hypothesis that outlived the house project—without going back to rewrite what she knew on delivery day.

- **Single-event indexing and five epistemic source types:** Real attributable events are indexed once under stable source IDs so repeated alerts never multiply into duplicate memories. Storage keeps **observed facts**, **received claims**, **persona interpretations**, **hypothetical comparisons**, and **imported examples** sharply distinct.
- **Persona-driven, scoped cross-work search:** Searching lifetime experiences across earlier projects is explicitly chosen by the persona and returns scoped pointers—never silently dragging old task obligations into current work or dumping full raw archives onto the workbench.
- **Task-surviving development items:** Identity-level development items live on after individual tasks close. Deferrals carry a concrete revisit condition (or close honestly). Whenever matching future events surface an item, the runtime presents the match cleanly without authoring a moral or forcing a weight edit.
- **Non-revisionist late feedback and five follow-up states:** Late feedback links directly back to the original experience and adoption follow-up—updating what is known **now** without rewriting earlier decision records. Storage and UI keep **adopted and under observation**, **supported**, **unassessed**, **regressed**, and **rolled back** distinct.

---

## 7. Resources, selective discovery, and supply

*Seeing a book's spine on the archive shelf isn't reading page 42.* When Eli searches the studio archive or scans the community pegboard for a timber-framing checklist, a filename match does not place those bytes onto his clear workbench—and reading a note *mentioning* a CAD file never supplies the CAD file's actual contents. If Eli selects a massive packet and the reasoning engine refuses the call for exceeding its context window, the stage crew never takes scissors to the bottom half of the pages in secret. Instead, it returns a clearly labeled recovery index so Eli picks the exact excerpts he wants.

- **Exact bytes and attached warnings:** Resource records preserve exact selected bodies or line/byte ranges, source versions, required operative qualifications, active warnings, and dependencies. A search hit or discovery cue is never executable authority or read evidence, and a note referencing another file never supplies that file's bytes.
- **Bulk warehouse outside, known tools direct:** The bulk tool, skill, and history catalogue stays outside both provider API payloads and reasoning-engine context, while personas invoke known current tool interfaces directly without mandatory rediscovery. Storage still records **discovery**, **reading**, **selection**, **provider exposure**, **invocation**, and **observation** as six distinct facts—without ever forcing six sequential turns.
- **Lineage across renames and honest vanished bytes:** Renaming, splitting, merging, or retiring files preserves exact version lineage, and current file paths never rewrite historical supply receipts. If a source file vanishes, it stays honestly unavailable—a saved hash never pretends to resurrect missing bytes.
- **Shared skills on the community pegboard:** Shared skills retain both original source versions and adapted revisions, discovery cues, dependencies, and observed real-world usage—never confusing *saving* a skill with *using* it or *proving* its worth.
- **Honest provider-capacity recovery:** On a genuine provider context-capacity refusal, the runtime offers an explicitly labeled recovery view with metadata and exact pointers so the persona selects excerpts deliberately. It **never** silently truncates content, pretends metadata headers counted as full reading, or replays already-finished commands.

---

## 8. Coherent execution and provenance

*Ink the ledger before dialing—and running a calculator doesn't prove the bridge will stand.* Before the stage crew runs any outside tool for Bram, it commits his accepted turn and durable outbox intent atomically so nothing happens off the record. While Bram can chain fresh internal studio drafts whose exact bytes are already saved inside that turn, he can never consume the result of an outside shell command in the very same turn that just asked to run it. Just as important, knowing a structural solver is *installed*, confirming Bram *ran* it, and verifying that the bridge design is *sound* remain three separate truths—while quick, unverified napkin explorations stay completely welcome whenever labeled unverified.

- **Atomic outbox before dispatch, no same-turn external consumption:** Accepted internal state and external-effect intents persist to the durable outbox together atomically. External dispatch begins only after commit, honors explicit step dependencies, and never lets an operation consume an unobserved external result requested in that same decision.
- **Same-turn chaining for established internal bytes:** Coherently saved internal studio artifacts whose exact bytes and accepted IDs are already established within the turn *may* feed explicitly dependent operations in that same response—without ever substituting for pending external imports, host commands, or remote API responses.
- **Availability ≠ execution ≠ verified correctness:** Storage separates **tool availability**, **actual execution**, and **verified correctness**—running a tool never proves correctness automatically, and unverified exploratory outputs stay valid when clearly labeled unverified. Every host execution records exact working directory, tool or service identity, environment or account binding, and observed outputs, while missing tools or directories fail explicitly rather than falling back silently.
- **Honest background job tracking:** Isolated background jobs track owning persona, originating decision, exact inputs, submission/launch/terminal states, and partial or complete output observations. Sending a cancellation request **never** proves a process actually died, and stale operating-system PIDs after a host restart are **never** assumed to be owned live studio processes.

---

## 9. Retry, crash, and uncertainty recovery

*When the power goes out mid-click.* Suppose Aster approves dispatching an outside webhook, Step `2` inks the outbox intent, Step `3` transmits the packet—and the host machine loses power before the HTTP reply returns (dashed-rose **Lane C** in our recovery map). Did the remote service process the webhook or drop it? Did an LLM provider meter bill tokens before a socket reset? Instead of blindly firing the cannon a second time, the stage crew wakes up, marks the outside outcome uncertain, and checks the target before anyone touches Retry.

- **Idempotent request IDs and explicit conflicts:** Repeating an exact request ID with identical content returns its retained disposition, whereas submitting changed content under the same request ID fails with an explicit conflict. Missing historical receipts stay honestly unavailable, and local retries never duplicate accepted transitions.
- **Five effect states and destination reconciliation:** Storage separates **prepared**, **unattempted**, **observed failure**, **completed**, and **uncertain outside effect**. Uncertain post-dispatch effects must be reconciled against real destination evidence and retained receipts **before** repeating—a local crash never proves remote non-execution or zero monetary cost.
- **Current-authority check on retained responses:** Complete responses retained across an interruption adopt only while their original decision authority and input versions still clear the freshness fence. Host restarts never turn superseded responses, deferred old plans, or expired authority IDs into fresh live work.
- **Separately logged pre-dispatch inference retries (Lane B):** Known pre-dispatch or transport failures where zero decision or effect was adopted may permit a separately logged fresh reasoning-engine call when continuation allows. Recovery **never** replays external tools, **never** adopts truncated prefixes, and always reports unknown remote charges honestly.

---

## 10. Messages, waits, and continuation races

*The note slipped under the door while hanging the "Waiting" sign.* Picture Aster concluding her turn with *"Wait until Bram sends the roof-pitch numbers,"* and in the exact millisecond while the stage crew is hanging her *Waiting* sign, Bram's roof-pitch message slides across the threshold. Without an atomic admission fence, Bram's reply would get stranded in limbo while Aster slept forever. Yet if the user had hung a red **Stopped** sign on Aster's workbench instead, not even ten messages from Bram could quietly turn her machine back on.

- **Message provenance vs. reading:** Messages bind exact sender, recipient, work context, full content, and referenced artifact versions—keeping inbox **delivery** distinct from recipient **acknowledgment** and **interpretation**.
- **Atomic admission-boundary wait reconciliation:** Registering a wait atomically reconciles matching arrivals occurring after the decision's admission boundary so in-flight replies never get stranded, while older unrelated messages never falsely satisfy a fresh wait. Ordinary replies from child or delegated work keep their true origin without silently creating parent-group membership or ongoing parent duties.
- **Stop ≠ pause ≠ wait:** Matching arrivals can wake an eligible **wait**, whereas a peer message, a compass model update, a late background-tool result, or a host restart **never** silently resumes a **stop** or overrides a user **pause**.

---

## 11. Review, warnings, and coherent release

*Editing page 3 voids page 3's sign-off.* Suppose Cleo carefully inspects Revision 4 of a floor plan and signs off on egress widths, and ten minutes later Bram shifts a corridor wall to create Revision 5. Revision 4's approval stamp cannot quietly slide onto Revision 5—nor can Bram ship Revision 5's corridor stapled to Revision 4's egress table and call the mixed bundle approved. By the same token, if Aster attaches an authoritative warning to a shared pegboard skill and later halts an attempted repair turn, stopping the repair does *not* strip off her warning, while a critical quote copied from a peer conversation never acts as an automatic host lock.

- **Exact byte and criteria binding:** Reviews bind the exact subject revision and bytes, inputs, criteria, reviewer identity, and adopted independence policy. Modified inputs never silently inherit an earlier pass.
- **Enduring warnings and non-veto peer quotes:** Feedback **delivery**, **reading**, **acknowledgment**, **disposition**, and **actual repair** stay five distinct facts. Primary-authored warnings retain their accepted scope: stopping a repair never clears an active warning, failed patches never revive unqualified guidance, and copied peer criticism is never an automatic host veto.
- **One coherent release assembly:** Final delivery binds **one coherent assembly of artifact versions** to the current mandate rather than shipping mixed revisions under an outdated review. Storage and UI keep **activity**, **delivery**, **user acceptance**, **outside validation**, and **full mandate completion** distinct.

---

## 12. Migration, retention, and `UR-052` boundaries

*Moving house without fake trophies—and keeping the studio uncaged (`UR-052`).* Whether upgrading database tables, retiring an old persona workspace, or running a deep twenty-step engineering exploration, the stage crew tells the unvarnished truth and stays out of the actor's creative way. Database upgrades never manufacture fake numerical growth, local deletions never pretend they recalled copies already emailed outside the studio, and [UR-052](../USER-REQUIREMENTS.md#no-application-limits-or-safety-gates) forbids artificial turn quotas or approval cages while preserving rock-solid state integrity and user controls.

- **Truthful migration:** Migration preserves original bytes, historical schemas, active character compasses, user controls, open duties, unresolved outside effects, and real creation provenance—never fabricating past learning or reclassifying static text profiles as numerical maturation.
- **Honest erasure limits:** Erasure, retirement, and accidental data loss report actual local outcomes honestly without promising reclamation of copies already held by outside systems.
- **Uncaged work under `UR-052` with full integrity and privacy:** Application turn quotas, forced edit cadences, hidden semantic selectors, and safety or approval gates remain removed altogether under [UR-052](../USER-REQUIREMENTS.md#no-application-limits-or-safety-gates). At the same time, the runtime preserves strict structural validity, exact records, immediate user stop/pause/cancel controls, and honest reporting of external provider, host, or physical limits. Shared or exported records never expose private credentials or unredacted user secrets.
