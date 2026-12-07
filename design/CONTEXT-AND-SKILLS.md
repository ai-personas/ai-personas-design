# Context, memory, and shared skills: the clear workbench beside the studio archive

[Design guide](README.md) · [Persona core](PERSONA-CORE.md) · [System contracts](../implementation/CONTRACTS.md)

> **In plain language:** Never dump the whole warehouse onto the desk before tightening a single screw. Facts, files, tool manuals, lifetime logs, and shared skills stay outside the character compass and outside the prompt—until the persona deliberately pulls the exact pieces it needs onto a clean workbench for its next decision.

Walk into the shared workshop where **Aster**, **Bram**, **Cleo**, **Dara**, **Eli**, and neighbors `F` through `J` do their daily craft. Along the left wall rises a floor-to-ceiling **studio archive** and **community pegboard** holding thousands of drawings, tool schemas, reusable scripts, and years of project receipts. Out in the sunlight sits each persona's **clear workbench**—the lean, exact bundle sent to the shared **reasoning engine** for one decision—tended by an **honest stage crew** (the host runtime) that fetches exact requested revisions, keeps exact supply receipts, and never sneaks unrequested crates onto the table.

![Two-zone selective discovery boundary keeping the bulk file, tool, skill, and history catalogue outside the provider request while persona-chosen searches and exact reads cross selectively.](../assets/context.svg)

*Read the diagram from left to right: the slate `HOST STORAGE` drawers on the left never preload in bulk, and the dashed blue `SELECTIVE BOUNDARY` down the center opens only for the blue `Fast Path: Known Reference` or the teal `Targeted Discovery Path` (guarded below by amber `On Provider Context Refusal`). On the right, the blue `NEXT PROVIDER REQUEST` zone assembles clean, separate workbench trays sealed by the amber `Exact Supply Receipt`.*

---

## 1. What sits on the shelf versus who you are

Late one evening after finishing a house floor plan, **Aster** writes a thoughtful first-person journal entry: *"Next time a stair-headroom clearance looks off, I want to flag the clash right away instead of triple-checking it alone in my scratchpad."* She wrote every word herself. Yet the next morning, where does that note live? In the top slate box on the left side of the selective-boundary diagram above—`Supporting Files & Working Notes`—as a **supporting resource** on the shelf, never as her character weights.

Until Aster separately authors and activates a numerical patch on her `18 → 12` character compass, her underlying *climate* hasn't shifted by a single decimal. Classifying studio material by *purpose* rather than by *who typed it* keeps identity crystal clear:

- **Everything outside the `18 → 12` compass is a supporting resource:** Domain facts, reference manuals, scripts, source code, tool schemas, shared skills, images, working drafts, plans, chat transcripts, and even first-person reflections all live on the studio archive shelf. A written rationale explains a lesson; only an adopted numerical parameter change alters operative character.
- **Indexes and agendas are finding aids, never a hidden second personality:** A persona's lifetime experience index and development agenda help locate past evidence—they do not act as stealth personality prompts, and evaluations always separate their factual help from true character-compass effects on the **six-rung proof staircase**.
- **Imported docs and neighbor stories keep their real voices:** When **Cleo** reads an external building code or hears **Eli** recount a capacitor voltage snag over coffee, those records retain their true authors, exact revisions, warnings, and uncertainty—never masquerading as Cleo's own firsthand memory.

---

## 2. Finding things yourself—with no secret middleman

Watch how **Aster** and **Bram** cross the dashed blue `SELECTIVE BOUNDARY` down the middle of the diagram above. When Aster already knows the exact revision ID of yesterday's dimension table—or a tool interface she is actively holding—she takes the blue `Fast Path: Known Reference` straight onto her workbench with zero ceremonial search dance.

When **Bram** wants to recall how he solved a switching-spike clash weeks earlier, he steps onto the teal `Targeted Discovery Path` instead. He runs a literal text search or regular expression against his own index, scans the compact candidate leads returned by the stage crew, and picks the exact byte range to read. Notice who is *nowhere* in that center lane: there is no hidden vector-embedding matchmaker or secret filter LLM guessing what Bram "probably meant" and quietly hiding the rest of the archive!

Transparent, persona-owned discovery follows three simple rules:

- **Plain, inspectable search tools:** Personas navigate the studio archive and community pegboard with directory listings, owner-authored indexes, literal text search (`grep`), regular expressions, and direct exact reads whenever a reference is already known.
- **Zero hidden semantic selector in production:** There is no covert embedding ranker, automatic graph walker, or bulk-catalogue filter LLM behind the curtain ([UR-052](../USER-REQUIREMENTS.md#no-application-limits-or-safety-gates)). Semantic or vector retrieval belongs strictly to explicitly separate research comparison studies, never hidden inside production plumbing.
- **Honest scope and omission receipts:** Every query reports its real search scope, matching surface, page limits, skipped files, and errors. An empty or partial hit list never proves nothing useful exists on the shelf—the persona itself decides whether to try a sharper query.

### Searching a lifetime without replaying a lifetime

Because the bottom slate drawer in `HOST STORAGE` (`Lifetime Experience & Archive`) indexes history across a persona's entire life—not just today's open chat—**Cleo** can search across projects she finished weeks ago with **Dara** or neighbor `G` and receive compact metadata pointers rather than a massive transcript dump. Meanwhile, current duties, controlling user instructions, active warnings, and real blockers *always* survive onto the workbench instead of getting quietly trimmed away for brevity.

---

## 3. Four trays on the clear workbench and three distinct walls

Before **Cleo** makes her next move on a circuit schematic, look at the right-hand blue zone of the workbench diagram (`NEXT PROVIDER REQUEST · FAITHFUL ASSEMBLY`). The stage crew never tosses her personality numbers, client instructions, raw schematics, and scratchpad summaries into one unlabeled soup bowl.

Every assembled request delivered to the reasoning engine keeps four pieces cleanly separated—and stamps the bundle with the amber `Exact Supply Receipt` at the bottom:

1. **Active numerical character** *(violet tray)*: The `18 → 12` character compass's evaluated inclinations—combining durable *climate* weights with today's applicable situational *weather* appraisal—entering on their own dedicated channel.
2. **Mandatory current state** *(blue tray)*: The original user need, active promises, controlling instructions, unresolved blockers, and fresh observations—always carried forward intact.
3. **Explicitly selected supporting material + warnings** *(slate tray)*: Exact chosen file revisions, bounded text ranges, or whole uncropped captured images, always carrying their required operative qualifications and safety or scope warnings attached.
4. **Compact handoff notes** *(paired inside supporting assembly)*: Factual findings so far, already-tried paths, current deliverable locations, explicit working assumptions, and the immediate next step—orienting the persona cleanly without ever pretending to substitute for literal source bytes when an exact file edit or verification check is on the line.

To keep accounting incorruptible, the architecture maintains **three distinct walls**: the **host storage registry** (everything sitting in the back room), the **provider-facing payload** (what the stage crew actually transmits), and the **actual model-visible context** (what reaches the reasoning engine inside the provider). The bulk file, tool, skill, and archive catalogue stays outside *both* the transmitted payload and the model-visible context. Any observable provider-side schema expansion or retained session state is logged on the `Exact Supply Receipt`, while unobservable provider internals are marked plainly as **unknown** rather than guessed.

- **Immutable revisions beat slippery file paths:** Selections lock onto exact content revisions or byte ranges, keeping provenance unbroken even after folders are renamed, split, or merged.
- **Images stay whole and unrecaptured:** Selecting an image binds its exact captured bytes—text-range slicing never crops an image, and selecting a recorded snapshot never silently re-reads a mutating file on disk.
- **Clean separation after birth activation:** Ordinary character-compass updates preserve ongoing task context and promises seamlessly, while initial birth activation leaves bootstrap seed prose behind in historical receipts so it never lingers on the workbench as a competing text personality prompt.

---

## 4. The community pegboard: creating and adapting shared skills

Halfway through checking tolerances on a multi-story framing model, **Aster** writes a crisp dimensional-consistency checker, while **Bram** builds a parametric CAD layout helper. Neither has to hoard that craft in a private desk drawer—or wait around for system developers to ship an official plugin.

Instead, they hang their work right on the studio's **community pegboard**—the second slate drawer on the left of the diagram above, `Shared Skills Library (UR-053)`—attaching clear labels for what the skill does, its exact path, required dependencies, real test evidence, known failure limits, and search cues. Two weeks later, when **Dara** and **Cleo** tackle a 3D-printer frame, Cleo spots Aster's checker through a simple keyword query, adapts its tolerance rules for metric aluminum extrusions while keeping Aster's original lineage credit intact, and catches a carriage collision in minutes.

Three ground rules keep the community pegboard vibrant and honest across all ten studio neighbors:

- **Open and domain-neutral:** Any persona can publish reusable workflows, checking scripts, CAD jigs, image-inspection routines, or tool guides across any field—the pegboard is never locked to prepackaged developer skills or a single specialty.
- **Voluntary adoption under each persona's own compass:** **Eli**, **Bram**, or neighbor `J` decides independently under their own character compass whether to discover, use as-is, or adapt a pegboard skill, preserving full ancestor lineage on every adapted copy.
- **Honest credit on the six-rung proof staircase:** Hanging a tool on the pegboard never proves anyone picked it up or that it worked—and when a sharper pegboard script speeds up Cleo's printer check, the credit goes squarely to **supporting-resource improvement**, never to fake claims that Cleo's character weights matured.

---

## 5. Tidiness by craft, never by landlord quotas

Every busy studio piles up wood shavings, superseded sketches, and half-finished scratch sheets. **Aster** naturally consolidates scattered measurement logs into one clean reference sheet and retires obsolete scratch drafts so her active directories stay effortless to browse—out of pride in clear craft, *never* because an artificial landlord slapped a 50-megabyte ceiling on her shelf or an 8,000-token ration on her workbench ([UR-052](../USER-REQUIREMENTS.md#no-application-limits-or-safety-gates)).

Good housekeeping without arbitrary caps relies on two strict commitments:

- **Count every crate in the back room:** Honest storage accounting measures the *entire* managed footprint—current files, owner indexes, path aliases, older revisions, historical archives, provenance trails, attached warnings, caches, backups, temporary atomic-rewrite copies, and observable provider session state. Any external storage that cannot be measured directly is reported plainly as **unknown**, never rounded down to zero.
- **Never touch client deliverables, and never blur three very different endings:** User-owned deliverables are never silently trimmed, altered, or deleted to save internal space, and the stage crew keeps three events strictly separate:
  1. **Retirement:** Moving outdated working notes out of active everyday listings while keeping historical lineage intact.
  2. **Explicit deletion:** Deliberate removal, reporting transparently which external or provider-held copies lie outside host control.
  3. **Accidental source loss:** If underlying bytes ever vanish unexpectedly, a surviving hash never pretends to reconstruct the lost text, and any surviving interpretation flags clearly that its source evidence can no longer be re-inspected.

---

## 6. When the courier's bag overflows: honest capacity recovery

Imagine **Bram**, deep in a 3D-printer integration sprint, enthusiastically pulling twelve high-resolution render sheets and four full simulation logs onto his clear workbench at once—more bytes or images than the reasoning-engine provider's window will accept.

A corner-cutting runtime would tamper with his tray behind the curtain: silently scissoring off the bottom half of the logs, squashing crisp schematics into blurry thumbnails, dropping an attached safety warning, or secretly shipping his prompt off to a different LLM provider. Look instead at the amber guard box sitting at the bottom of the `SELECTIVE BOUNDARY` in the diagram above (`On Provider Context Refusal: Return labeled pointers—never silently trim`). When a request overflows provider capacity, the stage crew follows three unbreakable steps:

1. **Preserve the exact rejected request and receipt:** Zero silent text truncation, zero secret image resizing, zero dropped warnings, and zero behind-the-scenes provider swapping.
2. **Hand back a labeled recovery manifest:** Supply a clean, explicitly marked recovery view showing compact metadata, byte sizes, and exact pointers so Bram himself can pick focused line ranges or fewer sheets and pack a workable workbench next turn.
3. **Never confuse a manifest label with reading the book—and never re-fire live tools:** Seeing file titles in a recovery manifest never counts as having read the omitted bodies, just as activating a candidate character compass cannot claim reliance on unread rehearsal records. Already-completed external commands are never re-executed merely to rebuild prompt text.

---

## 7. Counting the whole trip, not just the final page

Suppose someone brags that their final workbench prompt held only two neat pages—while hiding the ten failed regex sweeps, forty full-file scans, giant tool-schema dumps, and three capacity retries it took to assemble those two pages! Looking only at the last sheet on the clear workbench flatters wasteful plumbing and hides dangerous blind spots.

Honest efficiency measurement counts the **entire trip** from first question to finished work:

- **Every step on the meter:** Discovery queries, directory scans, exact reads, exposed tool schemas, index and community-pegboard maintenance, dress-rehearsal comparisons, capacity refusals, retries, full back-room storage footprint, and actual provider billing.
- **Distinct units alongside real quality:** Keep **raw bytes**, **provider tokens**, **wall-clock elapsed time**, and **monetary cost** strictly separate—and weigh every savings claim alongside **deliverable quality** and **harmful omissions** (because a tiny prompt that left a load-bearing warning back on the shelf isn't efficient; it's reckless). Selectivity across that two-zone boundary is the architectural mechanism; genuine savings are always proven empirically across the whole trip.
