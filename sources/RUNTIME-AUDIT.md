# Runtime audit: editing mechanics exist; organic maturation stays unproven

[Sources](README.md) · [Status](../implementation/STATUS.md) · [Continual development](../design/CONTINUAL-DEVELOPMENT.md)

> **Inspected baseline:** `ai-personas/ai-personas-runtime`, branch `feat/editable-persona-models`, commit `1aabb15c56b8a1f3c0403bdb28feeedb57c5bd7e` (`main` was `5871c654495f07698984ed45f9c0f121ffc9b083` at inspection).

![Schematic contrasting temporary situational appraisal updates on the same weights against literal parameter revisions.](../assets/numerical.svg)

*Updating an appraisal recomputes the same model; adopting a literal weight patch changes numerical character—and neither alone proves better live behavior.*

---

## Inspected source mechanisms vs. remaining gaps

| Inspected file | What the code implements | What still needs design completion or evidence |
|---|---|---|
| [editable-persona-models.md](https://github.com/ai-personas/ai-personas-runtime/blob/1aabb15c56b8a1f3c0403bdb28feeedb57c5bd7e/docs/editable-persona-models.md) | Separate small character network conditioning a general LLM; literal edits replace the older fine-tuning recipe. | Live evidence of useful developmental behavior. |
| [src/persona_model.rs](https://github.com/ai-personas/ai-personas-runtime/blob/1aabb15c56b8a1f3c0403bdb28feeedb57c5bd7e/src/persona_model.rs) | Sparse literal parameters, 18 `(value, known)` inputs, 12 outputs, forward math, exact-base patches, and package digests. | Package digests include metadata; numerical identity and functional diffs must be tracked separately. |
| [src/neural/protocol.rs](https://github.com/ai-personas/ai-personas-runtime/blob/1aabb15c56b8a1f3c0403bdb28feeedb57c5bd7e/src/neural/protocol.rs) | Ordinary decisions explicitly include work, maintenance, model state, context, and continuation. | A maintenance field alone does not establish numerical updates or later benefit. |
| [src/neural/operations.rs](https://github.com/ai-personas/ai-personas-runtime/blob/1aabb15c56b8a1f3c0403bdb28feeedb57c5bd7e/src/neural/operations.rs) | Candidate creation, comparison checks, operation-free activation, ancestor rollback, and identity-wide cache invalidation. | Completed assessments are not automatically favorable; valid edits are not proof of improvement. |
| [src/neural/context.rs](https://github.com/ai-personas/ai-personas-runtime/blob/1aabb15c56b8a1f3c0403bdb28feeedb57c5bd7e/src/neural/context.rs) | Baseline and retained contextual inclinations supplied to provider context with provenance. | Reused appraisals require explicit applicability checks; supply does not prove behavioral influence. |
| [src/neural/runner.rs](https://github.com/ai-personas/ai-personas-runtime/blob/1aabb15c56b8a1f3c0403bdb28feeedb57c5bd7e/src/neural/runner.rs) | Paired tool-free provider calls comparing current vs. candidate inclinations on matched hypothetical inputs. | Live task follow-through, persistence, regression, and transfer need separate evidence. |
| [src/neural/tools.rs](https://github.com/ai-personas/ai-personas-runtime/blob/1aabb15c56b8a1f3c0403bdb28feeedb57c5bd7e/src/neural/tools.rs) | Discoverable typed tools for model operations and supporting resources. | Identity-level experience indexing and durable development agendas need connected implementation. |

*(In the inspected source, history search was scoped to the current work while shared assets used a separate path, and contextual appraisals could persist across many turns; the revised design adds explicit lifetime discovery and applicability judgments.)*

---

## Published runtime validation reports

- **[Initial validation report (9 Nov 2026)](https://github.com/ai-personas/ai-personas-runtime/blob/1aabb15c56b8a1f3c0403bdb28feeedb57c5bd7e/docs/live-validation-2026-11-09.md):** Logged 143 accepted main-task decisions with **zero** post-initialization weight edits or comparative assessments. A separate explicitly instructed test exercised one detail-bias edit, comparison, activation, and rollback—confirming mechanics, not organic maturation.
- **[Manufacturing report (10 Nov 2026 11:39:35 UTC)](https://github.com/ai-personas/ai-personas-runtime/blob/1aabb15c56b8a1f3c0403bdb28feeedb57c5bd7e/docs/manufacturing-validation-2026-11-09.md):** All five main-run models remained at **epoch 1** with zero organic parameter revisions, alongside incomplete engineering deliverables and autonomy/efficiency limits.

---

## What the revised design adds (and inspection limits)

To bridge those gaps while preserving direct persona-authored edits, this design specifies **identity-level experience discovery, persona-owned development hypotheses with revisit triggers, separate numerical fingerprints, bound character-use receipts, explicit appraisal applicability, and post-adoption outcome tracking**. These close the structural gaps in the blueprint without guaranteeing an LLM will always author effective weights—null results and regressions must stay honestly visible.

*(Scope limit: only the linked source paths and report checkpoints were audited. Private databases, local binaries, and live provider sessions were not accessed, and no code was compiled or run here.)*
