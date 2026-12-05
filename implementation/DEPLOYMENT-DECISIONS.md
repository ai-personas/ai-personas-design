# Deployment decisions and explicit tradeoffs

[Implementation guide](README.md) · [System contracts](CONTRACTS.md) · [Status](STATUS.md)

The design fixes product intent and observable contracts; each deployment still makes concrete infrastructure choices. Recording those choices keeps behavior transparent without adding permission gates or promising unproven performance.

![Migration boundary illustrating explicit configuration, preserved legacy state, and honest evidence scope.](../assets/migration.svg)

*Changing a representation is not proof of learning, and switching a reasoning provider is not a numerical character update.*

---

## Ten choices every deployment must make explicit

| Area | What the deployment records |
|---|---|
| **1. Character model interface** | Exact feature meanings, unknown-input convention, parameter encoding, topology, and output projection. |
| **2. Reasoning provider** | Direct provider, model ID, exposed sampling/effort settings, account binding, and limits of reported identity. |
| **3. Persistence & recovery** | Versioning, atomic commits, durable outbox, integrity checks, and crash recovery (any suitable database). |
| **4. Execution environment** | Host/service capabilities, tool installation, image handling, background jobs, and real stop/cancel controls. |
| **5. Context assembly** | Selective lexical/regex discovery, exact supply, required qualifications, and provider-capacity recovery. |
| **6. Development continuity** | Identity-level experience indexing, agenda visibility, revisit conditions, and outcome linkage. |
| **7. Assessment setup** | Matched comparison conditions, behavioral evidence, provider config, and limits (no maturity scalar). |
| **8. UI & observability** | How users inspect active models, weight diffs, actual use, costs, outcomes, and unfinished duties. |
| **9. Migration** | Preserved legacy/numerical state, explicit conversion steps, unknown historical fields, and pending effects. |
| **10. Public governance** | Owner-chosen license, contribution rules, and publication boundaries (no invented endorsements). |

---

## Baseline numerical model vs. contract extensions

- **Reference baseline:** The inspected runtime uses a small owned network with **18 `(value, known)` contextual inputs** and **12 inclination outputs**, evaluated deterministically through direct and hidden connections ([Runtime audit](../sources/RUNTIME-AUDIT.md)).
- **Shared hardware, strict ownership:** Multiple personas can share hardware and a provider API while keeping ownership, active bindings, and invocations isolated. Memory or scheduling limits stay visible failures—never an excuse to swap in another persona's weights.
- **Explicit contract changes:** Expanding features or network size requires a versioned contract change with clear migration and fresh evaluation; a bigger network never guarantees better character expression on its own.

---

## Direct editing, cost, and open empirical questions

- **Direct literal edits (no hidden optimizer):** Personas author literal parameter patches and inspect exact forward diagnostics. There is no mandatory gradient optimizer, fine-tuning pipeline, or hidden semantic teacher authoring lessons on the persona's behalf. Any future shift to fine-tuned LLMs would require an explicit design revision.
- **Full cost visibility without quotas:** Measure initialization, maintenance, comparisons, failures, retries, discovery, tools, and storage—no application ceilings (`UR-052`). A small character network does not guarantee cheap runs because reasoning LLM calls can still dominate cost.
- **What stays open for live evidence:** Expressiveness of the numerical channel, reliability of self-authored parameter edits, cross-context transfer, preserved individuality, regression handling, and whole-task economics all require empirical evidence rather than design assertion. Deployments must report their actual supported scope honestly without disabling required features and claiming full completion.
