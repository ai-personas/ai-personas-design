# Requirement reconciliation and coverage map

[User requirements](../USER-REQUIREMENTS.md) · [Design guide](../design/README.md) · [Implementation traceability](../implementation/REQUIREMENTS.md)

This page maps all **46 active human requirements** (`UR-001`–`UR-054`, excluding 8 retired IDs) to their authoritative design chapters and acceptance evidence. Coverage in documentation checks blueprint coherence—it never proves live runtime conformance.

![Four-pillar diagram linking human requirements to design chapters, implementation checks, and live evidence without shortcut claims.](../assets/sources.svg)

*Product intent stays continuous across design updates; older prompt-fragment passes never credit the numerical-character architecture.*

---

## Six resolved conflicts from earlier versions

| Earlier interpretation | Current reconciled rule | Reason |
|---|---|---|
| Operative character lives in prompt fragments | Operative character lives in each persona's own numerical model; files stay supporting assets | Later human clarification requires character in owned numerical parameters |
| Mandatory fine-tuning / LoRA service for maturation | Direct persona-authored literal parameter edits validated and evaluated by the host | Direct-edit clarification superseded the earlier assistant training recipe |
| Initialize the model once, then only reuse it | Full continual-development loop: experience → hypothesis → patch → comparison → adoption → follow-up | A permanently static starting model cannot deliver lifelong maturation |
| Central manager dispatches fixed specialist roles | General-purpose personas voluntarily invite peers and negotiate temporary coordination | User rejected fixed professions and permanent central managers |
| Age, edit counts, or message volume prove growth | Evidence traces literal weight edits → forward diff → supply → behavior → useful outcomes | Core goal is better future work and social life, not activity counters |
| Append clarifications beside contradictory manuals | One reconciled design across all active files; immutable Git commits preserve history | `UR-002` and `UR-054` require one coherent, readable published reference |

---

## Coverage map of all 46 active human requirements

*(Evidence column points to [Acceptance catalogue](../evaluation/ACCEPTANCE.md) criteria—not completed pass results.)*

| Human ID | Requirement | Authoritative home | Implementation / acceptance refs |
|---|---|---|---|
| **UR-001** | Design before implementation | [Design guide](../design/README.md) | OSS-01; NED-04; X06; B12 |
| **UR-002** | One coherent design | [Design guide](../design/README.md) | OSS-01; NED-04; X06; B12 |
| **UR-003** | General-purpose, human-like personas | [Design guide](../design/README.md) | OSS-01; NED-04; X06; B12 |
| **UR-004** | Start with an attributed persona profile | [Persona core](../design/PERSONA-CORE.md) | PER-01–PER-05; M05; B01–B04; B10 |
| **UR-005** | Create the persona's own initial model | [Persona core](../design/PERSONA-CORE.md) | PER-01–PER-05; M05; B01–B04; B10 |
| **UR-006** | Carry character in owned numerical parameters | [Persona core](../design/PERSONA-CORE.md) | PER-01–PER-05; M05; B01–B04; B10 |
| **UR-007** | Explain the complete operating persona | [Persona core](../design/PERSONA-CORE.md) | PER-01–PER-05; M05; B01–B04; B10 |
| **UR-008** | Preserve individuality throughout development | [Persona core](../design/PERSONA-CORE.md) | PER-01–PER-05; M05; B01–B04; B10 |
| **UR-009** | Separate character from memory and knowledge | [Persona core](../design/PERSONA-CORE.md) | PER-01–PER-05; M05; B01–B04; B10 |
| **UR-010** | Develop through ordinary persona-authored numerical revision | [Continual development](../design/CONTINUAL-DEVELOPMENT.md) | MEM-05; PER-03; GOV-04; M02; M08; M21; B03; B04; B09 |
| **UR-011** | Keep supporting assets separately identifiable | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | MEM-01–MEM-04; ACT-01; GOV-02; UX-02; M08; M11; M16; M23; B09; B12 |
| **UR-012** | Retain useful resources for later work | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | MEM-01–MEM-04; ACT-01; GOV-02; UX-02; M08; M11; M16; M23; B09; B12 |
| **UR-013** | Give retained material a location and discovery cues | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | MEM-01–MEM-04; ACT-01; GOV-02; UX-02; M08; M11; M16; M23; B09; B12 |
| **UR-014** | Compose the relevant kinds of context | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | MEM-01–MEM-04; ACT-01; GOV-02; UX-02; M08; M11; M16; M23; B09; B12 |
| **UR-015** | Integrate work and self-maintenance in every interaction | [System contracts](../implementation/CONTRACTS.md) | MEM-01; MEM-04; SYS-01–SYS-04; M03; M08; M15; M17 |
| **UR-016** | Support the full range of maintenance | [System contracts](../implementation/CONTRACTS.md) | MEM-01; MEM-04; SYS-01–SYS-04; M03; M08; M15; M17 |
| **UR-018** | Let this interaction prepare the next | [System contracts](../implementation/CONTRACTS.md) | MEM-01; MEM-04; SYS-01–SYS-04; M03; M08; M15; M17 |
| **UR-019** | Use simple files and searchable references | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | MEM-01–MEM-04; ACT-01; GOV-02; UX-02; M08; M11; M16; M23; B09; B12 |
| **UR-020** | Discover every resource type selectively | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | MEM-01–MEM-04; ACT-01; GOV-02; UX-02; M08; M11; M16; M23; B09; B12 |
| **UR-021** | Select before loading the next context | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | MEM-01–MEM-04; ACT-01; GOV-02; UX-02; M08; M11; M16; M23; B09; B12 |
| **UR-022** | Avoid unnecessary context and cost | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | MEM-01–MEM-04; ACT-01; GOV-02; UX-02; M08; M11; M16; M23; B09; B12 |
| **UR-023** | Keep current organization and context compact | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | MEM-01–MEM-04; ACT-01; GOV-02; UX-02; M08; M11; M16; M23; B09; B12 |
| **UR-024** | Keep discovery useful as the persona changes | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | MEM-01–MEM-04; ACT-01; GOV-02; UX-02; M08; M11; M16; M23; B09; B12 |
| **UR-025** | Let all kinds of experience inform development | [Continual development](../design/CONTINUAL-DEVELOPMENT.md) | MEM-05; PER-03; GOV-04; M02; M08; M21; B03; B04; B09 |
| **UR-026** | Maturation affects the whole persona | [Continual development](../design/CONTINUAL-DEVELOPMENT.md) | MEM-05; PER-03; GOV-04; M02; M08; M21; B03; B04; B09 |
| **UR-027** | Demonstrate better later behavior and work | [Continual development](../design/CONTINUAL-DEVELOPMENT.md) | MEM-05; PER-03; GOV-04; M02; M08; M21; B03; B04; B09 |
| **UR-028** | Examine useful, selective transfer | [Continual development](../design/CONTINUAL-DEVELOPMENT.md) | MEM-05; PER-03; GOV-04; M02; M08; M21; B03; B04; B09 |
| **UR-029** | Compare three unique personas over time | [Worked examples](WORKED-EXAMPLES.md) | MEM-05; NED-04; EVD-05; B09; B11; B12 |
| **UR-030** | Include house and circuit work | [Worked examples](WORKED-EXAMPLES.md) | MEM-05; NED-04; EVD-05; B09; B11; B12 |
| **UR-031** | Show house-to-skyscraper transfer | [Worked examples](WORKED-EXAMPLES.md) | MEM-05; NED-04; EVD-05; B09; B11; B12 |
| **UR-032** | Make the interaction walkthrough concrete | [Worked examples](WORKED-EXAMPLES.md) | MEM-05; NED-04; EVD-05; B09; B11; B12 |
| **UR-033** | Show help, lack of help, and missed help | [Worked examples](WORKED-EXAMPLES.md) | MEM-05; NED-04; EVD-05; B09; B11; B12 |
| **UR-034** | Use examples to repair design gaps | [Worked examples](WORKED-EXAMPLES.md) | MEM-05; NED-04; EVD-05; B09; B11; B12 |
| **UR-035** | Deliver a robust, reliable blueprint | [Design guide](../design/README.md) | OSS-01; NED-04; X06; B12 |
| **UR-043** | Show circuit-to-3D-printer transfer | [Worked examples](WORKED-EXAMPLES.md) | MEM-05; NED-04; EVD-05; B09; B11; B12 |
| **UR-044** | Examine sustained purposeful work | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | NED-01–NED-04; GOV-01–GOV-04; EVD-01–EVD-05; M19–M26; B05; B11; B12 |
| **UR-045** | Explain when to continue or stop | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | NED-01–NED-04; GOV-01–GOV-04; EVD-01–EVD-05; M19–M26; B05; B11; B12 |
| **UR-046** | Clarify sparse requests and still make progress | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | NED-01–NED-04; GOV-01–GOV-04; EVD-01–EVD-05; M19–M26; B05; B11; B12 |
| **UR-047** | Let reflection and dialogue shape sufficiency | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | NED-01–NED-04; GOV-01–GOV-04; EVD-01–EVD-05; M19–M26; B05; B11; B12 |
| **UR-048** | Examine an ongoing society of personas | [Collaboration](../design/COLLABORATION.md) | COL-01–COL-06; SOC-01–SOC-03; M06; M18; M19; B02; B08; X01–X03 |
| **UR-049** | Develop quality through reasoned judgment | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | NED-01–NED-04; GOV-01–GOV-04; EVD-01–EVD-05; M19–M26; B05; B11; B12 |
| **UR-050** | Let personas choose how to work and collaborate | [Collaboration](../design/COLLABORATION.md) | COL-01–COL-06; SOC-01–SOC-03; M06; M18; M19; B02; B08; X01–X03 |
| **UR-051** | Use direct model-provider interfaces | [System contracts](../implementation/CONTRACTS.md) | MEM-01; MEM-04; SYS-01–SYS-04; M03; M08; M15; M17 |
| **UR-052** | Do not impose application limits or safety gates | [Work & boundaries](../design/WORK-AND-BOUNDARIES.md) | NED-01–NED-04; GOV-01–GOV-04; EVD-01–EVD-05; M19–M26; B05; B11; B12 |
| **UR-053** | Let personas create, share, choose, and adapt any kind of skill | [Context & skills](../design/CONTEXT-AND-SKILLS.md) | MEM-01–MEM-04; ACT-01; GOV-02; UX-02; M08; M11; M16; M23; B09; B12 |
| **UR-054** | Publish an understandable, illustrated design | [Design guide](../design/README.md) | OSS-01; NED-04; X06; B12 |

---

## Retired IDs and limits of this map

`UR-017` and `UR-036`–`UR-042` remain retired and unrecycled; their original context sits in the [pinned predecessor](https://github.com/ai-personas/ai-personas-design/blob/60fc268eea909ea2cfc4e91cf180c0020bde6ef1/USER-REQUIREMENTS.md) and its [historical ledger](https://github.com/ai-personas/ai-personas-design/blob/60fc268eea909ea2cfc4e91cf180c0020bde6ef1/evaluation/HISTORICAL-RESULTS.md).

Mapping every identifier checks that the blueprint leaves no requirement orphaned; live runtime evidence and remaining open claims live in [Implementation status](../implementation/STATUS.md).
