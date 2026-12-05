# Context, memory, and shared skills

[Design guide](README.md) · [Persona core](PERSONA-CORE.md) · [System contracts](../implementation/CONTRACTS.md)

> **In plain language:** Keep facts, files, tools, and skills outside the character model, keep the bulk catalogue out of the LLM prompt, and let the persona pull in only the exact material needed for its next decision.

![Two-zone selective discovery boundary keeping the bulk file, tool, skill, and history catalogue outside the provider request while persona-chosen searches and exact reads cross selectively.](../assets/context.svg)

*Storage is always larger than a single prompt. Search returns candidate leads; explicit selection supplies exact bodies; character parameters enter on their own separate channel.*

---

## 1. Classify material by purpose, not by author

Everything outside numerical character parameters is a **supporting resource**—including facts, domain guides, scripts, code, tool schemas, skills, images, working notes, plans, message histories, and written reflections.

- **Authorship does not create character:** Even first-person notes written by the persona stay supporting resources. A written rationale for a lesson is supporting explanation; the operative character change is the separately adopted numerical revision.
- **Indexes are not a second personality store:** The identity-level experience index and development agenda help the persona find evidence—they are not hidden personality prompts. Distinguish their factual influence from numerical weight effects.
- **Keep origin honest:** Imported documents and peer accounts retain their true authors, versions, qualifications, and uncertainty; they never become invented firsthand experience.

---

## 2. Persona-owned selective discovery

The persona navigates its resources with simple, transparent primitives:

- **Directory listing** and owner-authored indexes
- **Literal text search** (grep) and **regular expressions**
- **Exact reads** for known references (no ceremonial rediscovery needed when an exact reference is already known)

There is **no hidden semantic selector, automatic graph traversal, or bulk-catalogue filter LLM**. Semantic/vector retrieval belongs only to explicitly separate research comparisons, never as hidden production machinery.

Every search reports its actual scope, matching surface, pagination, omissions, and errors. An empty or partial search never proves no useful resource exists; the persona decides whether to reformulate its query.

### Lifetime history without lifetime prompt replay

Personas can search their attributable history across specific tasks or across their entire lifetime—not just the current thread. Search returns compact metadata and exact pointers rather than dumping raw archives into the prompt. Current obligations, controlling instructions, active warnings, and real blockers always survive selection rather than being dropped for brevity.

---

## 3. Faithful assembly of the next request

Each provider request combines four clearly separated pieces:

1. **Evaluated numerical character** (current model outputs and applicable appraisal)
2. **Mandatory current state** (original need, obligations, controls, unresolved blockers, new observations)
3. **Explicitly selected supporting material** (exact revisions, bounded text ranges, or whole captured images, with all required operative qualifications intact)
4. **Compact handoff notes** (factual findings, tried paths, current artifact locations, assumptions, next step—never substituting for literal source bytes needed for an edit or check)

Keep three boundaries distinct: **host storage registry**, **provider-facing payload**, and **actual model-visible context**. The bulk tool, skill, and archive catalogue stays outside *both* the provider payload and model context. Record observable provider schema expansions or retained session context, and mark unobservable provider internals honestly as unknown.

- **Exact versions over mutable paths:** Selections bind exact revisions or byte ranges, preserving lineage across renames, splits, and merges.
- **Whole images stay exact:** Selecting an image binds its exact captured bytes; text excerpts never mean image crops, and selecting an image does not silently recapture a changing file.
- **Clean boundaries after activation:** Ordinary model updates preserve ongoing context and duties; initial activation keeps bootstrap seed prose out of ordinary work as a competing character prompt.

---

## 4. Creating, sharing, and adapting skills

When a persona builds a reusable method—an analysis workflow, checking script, CAD helper, image-selection routine, or tool guide—it can publish that skill in a common discoverable location with its purpose, path, dependencies, evidence, limitations, and search cues (`UR-053`).

- **Open, domain-neutral library:** Never limited to developer-supplied skills or a single domain.
- **Voluntary adoption & adaptation:** Other personas choose whether to discover, use, or adapt the skill under their own character, preserving source lineage on adapted versions.
- **Separate evidence:** Publishing a file does not prove anyone used it or that it helped, and improved task performance from a better skill is credited to resource improvement rather than numerical character maturation.

---

## 5. Compactness without quotas

Good organization keeps active working files and prompts lean through persona-chosen consolidation, reorganization, and retirement—**without** hard application caps on corpus size, prompt tokens, history, or storage (`UR-052`).

- **Measure the full footprint:** Total managed storage includes current files, indexes, aliases, older revisions, archives, provenance, warnings, caches, backups, temporary rewrite copies, and observable provider context. Unmeasured external storage is reported as unknown, never zero.
- **Protect deliverables and truth:** Never silently delete or alter user-owned deliverables to shrink internal storage. Keep **retirement**, **explicit deletion**, and **accidental source loss** distinct: a hash never reconstructs missing bytes, a surviving interpretation notes unavailable underlying evidence rather than pretending reverification, and erasure reports honestly what external copies cannot be controlled.

---

## 6. Provider capacity failure and honest recovery

If a provider rejects a request for context length or image limits:

1. Retain the exact rejected request and receipt—never silently truncate selections, resize images, drop required warnings, or swap providers.
2. Supply a fresh, clearly labeled recovery view with metadata and exact pointers so the persona can inspect useful excerpts and assemble a workable context.
3. Metadata never counts as reading omitted bodies (nor may a model activation claim reliance on uninspected assessment bodies), and already-completed external commands are never rerun merely to rebuild context.

---

## 7. Measuring efficiency honestly

Never judge efficiency from the final prompt alone. Measure the entire activity: discovery queries, scans, reads, schema exposure, maintenance, comparisons, failures, retries, storage, and actual provider usage. Keep bytes, tokens, elapsed time, and monetary cost distinct alongside work quality and harmful omissions—selectivity is a mechanism; real savings require empirical evidence.
