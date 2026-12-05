# System contracts: observable handoff guarantees

[Implementation guide](README.md) · [Design guide](../design/README.md) · [Traceability](REQUIREMENTS.md) · [Acceptance](../evaluation/ACCEPTANCE.md)

> **In plain language:** Record what was actually chosen, supplied, executed, and observed—and never let an incomplete, stale, or uncertain operation pretend to be a clean success. These are state-integrity contracts, not a task workflow or approval gate.

![State machine tracing freshness-checked decisions through atomic commit and single dispatch to confirmed observations, pre-dispatch failure recovery, or post-dispatch reconciliation.](../assets/recovery.svg)

*Missing confirmation means the outside outcome is unknown—never assumed success or permission to auto-replay.*

---

## 1. Exact identity, authority, and atomicity

- **Explicit version binding:** Every adopted transition binds actor, causal work, mandate revision, decision epoch, active model package, and exact input versions. A mutable path or alias never identifies exact content.
- **One decision authority per persona:** Independent personas and already-admitted background jobs run concurrently, while one persona holds one current decision authority at a time. New user amendments, control changes, or model activations invalidate stale dependent decisions; ordinary newly arriving peer messages wait in the inbox without needlessly aborting independent in-flight work.
- **All-or-nothing adoption:** Stale holders never overwrite newer versions. Failed whole-response adoption commits zero mutations and zero new outbox effects, while leaving previously accepted independent units and already-dispatched effects intact.

---

## 2. Core semantic records

The runtime must preserve these twelve recoverable meanings (any storage schema that preserves them faithfully conforms):

| Record | Required semantic content |
|---|---|
| **Persona** | Stable owner ID, truthful origin, lifecycle state, active model binding, and reasoning configuration. |
| **Model package** | Owner, versioned feature contract, tensor shapes, canonical parameter values, predecessor, rationale, and evidence links. |
| **Numerical identity** | Separate fingerprint of feature contract, shapes, and canonical numbers—independent of metadata/prose. |
| **Work & participation** | Original need, accepted amendments, invitations/acceptances, commitments, outcomes, dependencies, and continuation. |
| **Appraisal** | Contextual values, known/unknown flags, evidence links, scope, author, and reconsideration conditions. |
| **Character use** | Exact model, appraisal, evaluated inclinations, reasoning projection, provider input, and invocation ID. |
| **Resource** | Exact retained revision/bytes, real origin, discovery cues, required qualifications, and availability. |
| **Experience** | What happened, was received, or was observed, its source context, and later outcomes (including uncertainty). |
| **Development item** | Persona-owned hypothesis, supporting and contrary evidence, disposition, candidate links, and revisit trigger. |
| **Assessment** | Exact compared alternatives, matched inputs/resources, provider settings, actual responses, scope, and failures. |
| **Adoption** | Exact old and new active bindings, current authority, rationale, inspected basis, and follow-up intent. |
| **Effect & Delivery** | Accepted intent, execution identity, dispatch/observation status, unknown outside effects; coherent delivered artifact assembly with separate user acceptance. |

---

## 3. Every ordinary persona invocation

- **Required input:** Supplies current need, obligations, controls, evaluated active numerical character, relevant observations, maintenance duties, and next-state/next-context duties.
- **Complete response validation:** Every accepted response explicitly covers all five responsibilities in [Persona core](../design/PERSONA-CORE.md#6-five-responsibilities-in-every-ordinary-call) plus continuation. Validate the *entire* response before adopting any substantive operation—never execute a valid-looking prefix from a malformed, incomplete, or ambiguous output.
- **No fabricated dispositions:** Reasoned no-change is valid only when authored by the persona; failed or timed-out calls never receive a host-synthesized no-change. Operator cancellation, usage accounting, and receipt retention stay active even when response validation fails.
- **Separate milestones:** Proposal, accepted save, actual provider supply, observed execution, and useful outcome stay distinct in both storage and UI.

---

## 4. Numerical patching, evaluation, and activation

- **Exact literal patches:** Require exact current model package, owner, expected old coordinate values, valid indices, finite new values, and a rationale citing originating observations or an explicit exploratory hypothesis. Unchanged numeric values are logged as numerical no-ops—metadata-only hash changes never count as parameter learning.
- **Deterministic forward evaluation:** Records exact inputs, known/unknown masks, numerical function, and outputs. Invalid shapes or nonfinite arithmetic fail explicitly. Output diffs apply strictly to the compared appraisals, never global equivalence.
- **Inspection before activation:** Candidates stay inactive until separately adopted. Before activating, the persona must actually inspect the candidate and any comparative assessment it claims to rely on (mere metadata pointers do not count), while still permitting adoption on an explicit exploratory rationale that does not claim reliance on uninspected assessment bodies. Keep *named, read, selected,* and *fully supplied* evidence cleanly typed.
- **Atomic, operation-free activation & rollback:** Activation or ancestor rollback runs in an operation-free decision against the exact expected active binding—atomically switching identity-level model authority and invalidating cached evaluations across *every* participation of that persona. Fresh operations require a fresh decision under the new authority. Unknown activation outcomes block assumptions until reconciled; stale candidates are never silently rebased or merged; rollback preserves all intervening history, duties, and uncertain effects.

---

## 5. Appraisals and temporal order

- Reused appraisals keep their originating decision, evidence versions, scope, and explicit applicability judgment—new events never silently convert old appraisals into fresh measurements.
- Model parameter changes automatically invalidate old cached outputs; semantic reconsideration belongs to the persona.
- **Causal ordering:** A refreshed appraisal must be evaluated *before* the reasoning call that uses its outputs—an evaluation requested in a response can never claim to have informed that same response. Independent work under the existing valid character may proceed where it does not depend on the refresh.
- Baselines with unknown inputs stay labeled as unknown-input baselines, and UI charts must agree with the exact active model (or clearly label historical views).

---

## 6. Experience indexing, development continuity, and late feedback

- Index real attributable events once with stable source IDs—repeated notifications never multiply into duplicate experiences. Keep observed facts, received claims, persona interpretations, hypothetical comparisons, and imported examples distinct.
- Cross-work discovery is explicitly chosen by the persona and returns scoped pointers rather than silently importing old duties or dumping full archives.
- Identity-level development items survive task closure. Deferrals carry a concrete revisit condition or close honestly; matching events surface cleanly without inventing lessons or forcing edits.
- Late feedback links back to the original experience and follow-up—updating what is known *now* without rewriting earlier knowledge. Keep *adopted and under observation*, *supported*, *unassessed*, *regressed*, and *rolled back* distinct.

---

## 7. Resources, selective discovery, and supply

- Preserve exact selected bodies/ranges, source versions, required operative qualifications, warnings, and dependencies. A search cue is never executable authority or exact evidence; a note referencing a file never supplies that file's bytes.
- Keep the bulk tool/skill/history catalogue outside both provider payloads and model context. Known current interfaces run directly without mandatory rediscovery; discovery, reading, selection, exposure, invocation, and observation are distinct facts without forcing six sequential calls.
- Renames, splits, merges, and retirements preserve version lineage; current paths never rewrite historical receipts, and missing sources stay unavailable (hashes never recreate vanished bytes).
- Shared skills preserve source and adapted versions, cues, dependencies, and observed usage without confusing saving a skill with using or proving it.
- On real provider capacity refusal, offer a labeled recovery view with metadata and exact pointers so the persona selects excerpts—never silently truncating content, pretending metadata was full reading, or replaying finished commands.

---

## 8. Coherent execution and provenance

- Persist accepted state and external-effect intents atomically; dispatch only after acceptance, honoring explicit dependencies. No operation may consume an unobserved external result in the same decision.
- Coherently saved internal artifacts with already-established bytes and accepted IDs may feed explicitly dependent operations in the same response, without substituting for pending imports, host commands, or remote results.
- Keep **tool availability**, **actual execution**, and **verified correctness** distinct—running a tool does not prove correctness, and unverified exploratory outputs stay valid when clearly labeled unverified. Record working directory, tool/service identity, environment/account, and observed outputs; missing tools or directories fail explicitly rather than falling back silently.
- Background jobs track owner, source decision, inputs, submission/launch/terminal states, and partial or complete observations. Cancellation requests never prove termination, and stale PIDs after restart are never assumed to be owned live processes.

---

## 9. Retry, crash, and uncertainty recovery

- Exact repeated request IDs return their retained disposition; changed content under the same ID conflicts; missing receipts stay unavailable; local retries never duplicate accepted transitions.
- Separate *prepared*, *unattempted*, *observed failure*, *completed*, and *uncertain outside effect*. Reconcile uncertain post-dispatch effects against destination evidence before repeating—crashes never prove remote non-execution or zero cost.
- Retained complete responses adopt only while their original authority remains current; restarts never turn old responses, deferred actions, or expired IDs into fresh work.
- Known pre-dispatch/transport failures with no adopted decision or effect may permit a separately logged fresh inference attempt when continuation allows—never replaying tools or adopting truncated prefixes, and always reporting unknown remote charges honestly.

---

## 10. Messages, waits, and continuation races

- Messages bind exact sender, recipient, work, content, and referenced versions; acknowledgment and interpretation remain distinct from delivery.
- Registering a wait reconciles matching arrivals occurring after the decision's admission boundary atomically so in-flight replies are never stranded—while older unrelated messages never satisfy a fresh wait. Ordinary child replies keep their true origin without creating parent membership or duties.
- **Stop ≠ pause ≠ wait:** Matching arrivals can wake an eligible wait, but a message, model update, late tool result, or restart *never* silently resumes a stop or overrides a pause.

---

## 11. Review, warnings, and coherent release

- Reviews bind exact subject, inputs, criteria, reviewer identity, and adopted independence; changed inputs never inherit an earlier pass.
- Feedback delivery, reading, acknowledgment, disposition, and actual repair are separate facts. Primary-authored warnings keep their accepted scope—stopping a repair never clears an active warning, failed patches never revive unqualified guidance, and copied peer criticism is never an automatic host veto.
- Delivery binds one coherent artifact assembly to the current mandate—never shipping mixed versions under an old review, and keeping activity, delivery, user acceptance, outside validation, and full completion distinct.

---

## 12. Migration, retention, and `UR-052` boundaries

- Migration keeps original bytes, old schemas, active models, controls, duties, unresolved effects, and real provenance without fabricating past learning or reclassifying old fragments as numerical maturation.
- Erasure, retirement, and accidental loss report real outcomes without promising reclamation of arbitrary outside copies.
- Application quotas and safety approval gates stay removed under `UR-052` while preserving structural validity, exact records, user controls, and truthful reporting of external provider, host, or physical limits. Public docs never hold credentials or private traces.
