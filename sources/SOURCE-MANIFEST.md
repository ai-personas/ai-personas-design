# Source manifest and lineage

[Sources](README.md) · [Design decisions](../DESIGN-DECISIONS.md) · [Historical results](../evaluation/HISTORICAL-RESULTS.md)

This manifest pins every major predecessor revision, original supplied source, and runtime baseline so older versions stay inspectable without creating competing active manuals.

![Migration boundary preserving historical origins and records while moving to the current owned numerical-character architecture.](../assets/migration.svg)

*Prompt-defined character and the earlier assistant fine-tuning proposal are historical; owned numerical character with direct persona-authored edits is the active target.*

---

## Pinned design predecessors

| Milestone | Exact commit | Preserved contents |
|---|---|---|
| **Pre-reconciliation fragment design** | `60fc268eea909ea2cfc4e91cf180c0020bde6ef1` | [Tree](https://github.com/ai-personas/ai-personas-design/tree/60fc268eea909ea2cfc4e91cf180c0020bde6ef1) · [Requirements](https://github.com/ai-personas/ai-personas-design/blob/60fc268eea909ea2cfc4e91cf180c0020bde6ef1/USER-REQUIREMENTS.md) · [Decisions](https://github.com/ai-personas/ai-personas-design/blob/60fc268eea909ea2cfc4e91cf180c0020bde6ef1/DESIGN-DECISIONS.md) · [Changelog](https://github.com/ai-personas/ai-personas-design/blob/60fc268eea909ea2cfc4e91cf180c0020bde6ef1/CHANGELOG.md) · [Manifest](https://github.com/ai-personas/ai-personas-design/blob/60fc268eea909ea2cfc4e91cf180c0020bde6ef1/sources/SOURCE-MANIFEST.md) · [Research](https://github.com/ai-personas/ai-personas-design/blob/60fc268eea909ea2cfc4e91cf180c0020bde6ef1/sources/PERSONA-FILES-RESEARCH.md) · [History](https://github.com/ai-personas/ai-personas-design/blob/60fc268eea909ea2cfc4e91cf180c0020bde6ef1/evaluation/HISTORICAL-RESULTS.md) · [Artwork](https://github.com/ai-personas/ai-personas-design/tree/60fc268eea909ea2cfc4e91cf180c0020bde6ef1/assets) |
| **7 Oct 2026 consolidation** | `202dd753dd1816dc9a6121f267a0d4fe7d060fad` | Earlier file-first consolidation stage |
| **Pre-consolidation archive** | `f4549bd594e6a0cf5205ac031ed422ab269def8d` | Full pre-consolidation docs and graph/selector artwork |

---

## Original supplied sources (pinned at `0c96694303e344ef976150a4d544f3ca57f77d33`)

| Original attachment | Pinned repository copy |
|---|---|
| `deep-research-report(2).md` | [S1 research](https://github.com/ai-personas/ai-personas-design/blob/0c96694303e344ef976150a4d544f3ca57f77d33/sources/S1-prior-research-report.md) |
| `AI-PERSONAS-EMERGENT-DESIGN(1)(2).md` | [S2 emergence](https://github.com/ai-personas/ai-personas-design/blob/0c96694303e344ef976150a4d544f3ca57f77d33/sources/S2-emergent-design.md) |
| `AI-PERSONAS-RUST-FINAL-SPEC(1)(2).md` | [S3 v1.1](https://github.com/ai-personas/ai-personas-design/blob/0c96694303e344ef976150a4d544f3ca57f77d33/sources/S3-specification-v1.1.md) |
| `AI-PERSONAS-RUST-SPEC-v1.2(1)(2).md` | [S4 v1.2](https://github.com/ai-personas/ai-personas-design/blob/0c96694303e344ef976150a4d544f3ca57f77d33/sources/S4-specification-v1.2.md) |
| `STRESS-TEST-REPORT(1)(2).md` | [S5 stress report](https://github.com/ai-personas/ai-personas-design/blob/0c96694303e344ef976150a4d544f3ca57f77d33/sources/S5-stress-test-report.md) |

Byte-integrity claims belong strictly to the [original manifest](https://github.com/ai-personas/ai-personas-design/blob/0c96694303e344ef976150a4d544f3ca57f77d33/sources/SOURCE-MANIFEST.md) and never transfer to rewritten chapters or new SVGs.

---

## Clarifications & inspected runtime baseline

- **Integrated human clarifications:** Each persona owns its numerical character model, chooses a changing subset of collaborators, and develops through work and social experience via direct literal parameter edits (superseding operative prompt fragments and mandatory fine-tuning services). Synthesis material from `AI_Personas_Continual_Maturation_Design.md` (rev 1.0) was refined as engineering design decisions rather than mislabeled user testimony; private session links and transcripts are excluded.
- **Runtime snapshot:** Inspected `feat/editable-persona-models` at `1aabb15c56b8a1f3c0403bdb28feeedb57c5bd7e` (`main` at `5871c654495f07698984ed45f9c0f121ffc9b083`); see [Runtime audit](RUNTIME-AUDIT.md).
- **Publication boundary:** No license is chosen for the owner, no application code or private live traces are added, and current SVG presentation checks confirm diagram clarity only.
