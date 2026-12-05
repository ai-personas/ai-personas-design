# Implementation guide

[Home](../README.md) · [Design guide](../design/README.md) · [System contracts](CONTRACTS.md) · [Status](STATUS.md)

This folder specifies **what a conforming runtime must make possible and observable**—without prescribing a programming language, database engine, or application code.

![Pipeline showing bound numerical character, work state, and selected support flowing through reasoning into five explicit responsibilities and atomic validation.](../assets/decision-cycle.svg)

*Recording an intention is not executing it, and a valid state transition never guarantees wise judgment—the host makes every handoff inspectable while leaving choices with the persona.*

---

## Logical components and boundaries

These components can share a single process or database; logical separation means their **responsibilities and records** stay distinct:

| Component | Must do | Must NOT do |
|---|---|---|
| **Identity & model store** | Bind each persona to its exact active numerical package and version lineage. | Substitute a peer's weights or reset identity across tasks. |
| **Character evaluator** | Run deterministic forward math, preserve unknown masks, and report exact outputs. | Fit, optimize, or silently tweak parameters. |
| **Reasoning interface** | Call providers directly with evaluated character, required state, and selected context. | Make generic choices first and restyle the reply afterward. |
| **Work & interaction store** | Record needs, messages, invitations, acceptances, commitments, and outcomes. | Infer consent or assign professions. |
| **Experience & development store** | Index lifetime experiences, hypotheses, candidates, comparisons, and follow-up outcomes. | Author lessons for the persona or equate edits with maturity. |
| **Resource & skill store** | Provide exact versioning, lexical/regex discovery, sharing, and qualified supply. | Dump the full tool/skill catalogue into the choosing LLM. |
| **Execution & recovery** | Validate whole responses, persist intent before dispatch, observe, and reconcile uncertainty. | Run partial prefixes or blindly replay uncertain outside effects. |
| **Continuation scheduler** | Offer fair scheduling across eligible active work, waits, and controls. | Impose a task workflow, forced edit cadence, or hardcoded quality score. |
| **User interface** | Expose active models, weight diffs, real outcomes, costs, and user controls clearly. | Confuse activity, epoch counters, or smooth prose with maturation. |

---

## Connect the whole chain

A weight-editing endpoint alone does not deliver continual development. A conforming implementation connects the entire loop: **real experience → persona hypothesis → literal numerical patch → observed comparison → atomic activation → bound future supply → observed behavioral consequences**—with simple lexical discovery, direct numerical editing, and zero compulsory fine-tuning services.

## Keep small work light

The runtime must let a simple request finish in one crisp response (with valid no-change maintenance and direct use of known tools—no team, worksheet, or review ceremony) while scaling smoothly to multi-persona projects, ongoing services, and long-term development.

## Migrate honestly—never fabricate past learning

![Migration boundary preserving legacy origins, history, open duties, and stops while blocking fabricated retroactive learning.](../assets/migration.svg)

- **Existing numerical personas:** Retain active packages, exact history, and open obligations. Derived development indexes and numerical fingerprints reflect only retained facts; unknown historical fields stay explicitly unknown. Never bump maturity counters or backfill past assessments.
- **Legacy fragment-based personas:** Transition explicitly with true attribution. Old prompt fragments remain archived origin evidence or supporting history—never a hidden second operative character. Conversion establishes a new numerical baseline, not demonstrated lifetime growth.
- **In-flight state:** Old pending decisions keep their original schema and authority; in-flight effects, stops, pauses, warnings, and ownership gaps survive migration unchanged.

See [System contracts](CONTRACTS.md) for exact handoff rules, [Deployment decisions](DEPLOYMENT-DECISIONS.md) for configuration choices, and [Status](STATUS.md) for current runtime evidence.
