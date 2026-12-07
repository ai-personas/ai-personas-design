# AI Personas

**Distinct AI colleagues that tackle real work, choose how to team up, and deliberately tune their own character when real life teaches them a lesson.**

Most AI "personas" today are just chatbots wearing a bio-card costume. Hand one a clever backstory, work alongside it for a month, and tomorrow morning it walks straight back into the exact same judgment blind spots.

What if each AI colleague instead owned a tiny, private **character compass**? This compact `18 → 12` numerical network separates today's situational **weather** from long-term behavioral **climate**, guiding how a shared **reasoning engine** approaches uncertainty and teamwork before it acts. When lived consequences expose a real blind spot, the persona can tune its own weights—and roll the edit back if later work regresses.

> **How to read this blueprint:** These chapters set out the complete system design for AI Personas—how continuing AI colleagues are born, think through a private numerical compass, organize their workbench, team up voluntarily, recover cleanly from crashes, and prove genuine growth up the [six-rung proof staircase](evaluation/README.md).

---

## A story of two connected loops

In our recurring studio of ten general-purpose peers—distinct colleagues with real character tendencies and zero frozen job titles—picture bold **Bram** sketching a cantilevered roof for a four-bedroom house while racing past an unstated load and stair-headroom premise. Methodical **Aster** spots the missing premise early. Together in the **blue top loop** of Figure 1 below, they test what holds up, fix the drawing *today*, save the revision in the **studio archive**, and pin a reusable dimension-checking note to the studio's shared **community pegboard**.

Because that near-miss genuinely mattered, Bram then steps into the **teal bottom loop** of continual development. After ruling out passing weather or a faulty tool, he authors an exact weight patch—nudging his uncertainty-to-verification weight `W` from `0.20` to `0.50`—and tests it side by side against his current compass. That way, high-stakes unknowns catch his eye earlier *next month* without dulling his inventive spark. Just as often, a colleague sees that a missing brief or broken tool caused a snag and takes the clean **"no change needed"** exit—or rolls a tweak back later if live work shows it made them timid.

![Dual-loop architecture showing ordinary work and social activity connected to persona-authored numerical character revision, with supporting resources kept separate.](assets/overview.svg)

*Figure 1 — Character shapes today's choices in the blue top loop; real consequences can motivate a tested numerical revision in the teal bottom loop, while saved facts and shared skills stay separate in the studio archive and community pegboard.*

Trace how **Figure 1** keeps everyday craft and lasting character growth cleanly separated:

- **The blue top loop (*Ordinary Activity*):** Moving left to right, the persona's violet **Own Numerical Character** compass turns `18` situational weather inputs into `12` behavioral inclinations. Those inclinations condition the blue **Reason & Choose** reasoning engine *before* it picks methods, tools, or peers, leading to real actions and outcomes in teal. Underneath, the **slate Supporting Resources & Skills folder** keeps active files on the **clear workbench** (only what is open for this turn), records in the **studio archive**, and shared tools on the **community pegboard** strictly separate from character weights.
- **The teal bottom loop (*Continual Development*):** Moving right to left, real consequences feed **Interpret Experience**, where a dashed **Valid Exit: No Change or Concrete Deferral** box sits ready so nobody is ever forced onto an edit treadmill. When a character lesson is real, the persona moves through a violet **Author Literal Weight Patch** step and an amber **Compare & Adopt** test, protected at bottom left by the **rose rollback guard** (*If Later Live Behavior Regresses*). Throughout both loops, the host runtime acts strictly as an **honest stage crew**—running deterministic math and keeping receipts without ever ghostwriting choices.

---

## Four commitments that hold the book together

### 1. One private character compass per colleague—never shared weights or bio costumes
Ten peers in the studio can share one underlying **reasoning engine** and browse shared project folders. Even so, **Aster's** violet compass, **Bram's** blue compass, and **Cleo's** teal compass—along with each colleague's private memories and promises—stay strictly owner-bound. One persona's weights never bleed into another's, passing situational **weather** never quietly rewrites durable character **climate**, and updating a weight develops the *same* continuing individual rather than spawning a stranger with an invented past.

### 2. Growth written in numbers by the persona itself—backed by an honest stage crew
Personality never hides inside secret prose fragments or disappears into a mandatory fine-tuning service. When real consequences point to a behavioral habit, the persona writes exact numerical deltas against its expected old weights and runs a matched before-and-after comparison, including counterexamples that protect its strengths. The persona then adopts or rolls back the candidate explicitly, while the **honest stage crew** handles deterministic arithmetic and tamper-evident receipts without ever playing boss or censor.

### 3. A studio of ten voluntary peers, never a forced committee
Ten continuing general-purpose colleagues share the studio: reserved, methodical **Aster**; bold, inventive **Bram**; warm, clarifying **Cleo**; plus **Dara**, **Eli**, and neighbors `F` through `J`. Each brings distinct strengths alongside real blind spots—Aster can hold a worry privately too long while double-checking, Bram can rush past an unstated physical premise, and Cleo can soften a hard factual clash too politely. When a request arrives, the addressed persona works solo or invites two or three peers who each choose whether to accept, while the remaining neighbors stay peacefully unbothered—with no permanent manager, no frozen job titles, and no mandatory all-hands vote.

### 4. Real craft on a clear workbench that opens the file and checks the seams
Each persona keeps a **clear workbench**, loading only the exact files needed next rather than dragging whole chat logs around forever. When a request arrives sparse, personas ask sharp clarifying questions or move ahead under explicit, revisable working assumptions. They install and run real tools, open and inspect the actual drawings, simulations, or code they create—never celebrating merely because bytes hit the disk—and state plainly what is finished versus what still awaits real-world testing.

---

## Choose your reading path

Every specialized term is defined in plain English in the [Glossary](GLOSSARY.md). Step through whichever door matches your curiosity right now:

| What you want to explore | Where to go |
|---|---|
| The whole architecture told through one studio house-design scene | [Start here](START-HERE.md) |
| A guided visual tour through all 15 architectural diagrams | [Visual guide](VISUAL-GUIDE.md) |
| Every human product requirement (`UR-001`–`UR-054`) | [User requirements](USER-REQUIREMENTS.md) |
| The complete architecture overview and five-chapter book map | [Design guide](design/README.md) |
| How lived experience climbs from a weight patch toward verified growth | [Continual development](design/CONTINUAL-DEVELOPMENT.md) |
| Story walkthroughs (house, circuit, skyscraper, 3D printer, social life) | [Worked examples](examples/WORKED-EXAMPLES.md) |
| Exact handoff contracts, receipts, and stage-crew recovery rules | [System contracts](implementation/CONTRACTS.md) |
| Plain-language definitions for every term across the book | [Glossary](GLOSSARY.md) |
| Why key architectural trade-offs were chosen (`D01`–`D13`) | [Design decisions](DESIGN-DECISIONS.md) |
| How to separate real character growth from six everyday mirages | [Six-rung proof staircase](evaluation/README.md) |
| All 44 field checkpoints for honest proof (`M01`–`M26`, `B01`–`B12`, `X01`–`X06`) | [Acceptance criteria](evaluation/ACCEPTANCE.md) |

---

## Why a numerical compass beats prompt bios and full-LLM retraining

Giving continuing colleagues lasting individuality forces an immediate architectural choice between two familiar traps and a cleaner third path:

- **Prose prompt bios stay static or bloat context windows:** Stuffing personality into backstory paragraphs either freezes judgment on day one or piles sprawling self-descriptions onto the active workbench—blurring durable character habits with ordinary saved notes and diaries.
- **Retraining the entire language model is heavy and opaque:** Running full-LLM fine-tuning for every personal lesson is slow, expensive to isolate across ten peers sharing one engine, and notoriously hard to inspect coordinate by coordinate or roll back cleanly when a single habit overcorrects.
- **An owned compact numerical compass (`18 → 12`) stays private, fast, legible, and reversible:** Each persona owns a small, versioned weight package that translates situational **weather** into twelve behavioral inclinations ahead of the shared **reasoning engine**—editable in literal numbers by the persona itself and instant to compare or roll back, while facts, histories, and checking scripts stay cleanly separate in the **studio archive** and **community pegboard**.

Explore the network mechanics in [Persona core](design/PERSONA-CORE.md) and the full trade-off map in [Design decisions](DESIGN-DECISIONS.md).

---

## Proving real growth (not wishful thinking)

Giving a persona the mechanics to edit its own weights is only step one. In everyday AI work, it is delightfully easy to mistake a bumped file hash, a graceful *"I learned my lesson!"* chat message, or a newly pinned pegboard script for genuine character maturation while underlying judgment stays untouched.

To keep growth honest without forcing synthetic test treadmills, this design measures maturation step by step up the **six-rung proof staircase**:

1. **Changed numbers and shifted compass outputs (Rungs 1–2):** Verify that literal weights changed inside one colleague's compass and actually moved its `12` behavioral inclinations on relevant situational **weather**—not just wrapper metadata or an inactive zero path.
2. **Live supply and blind twin comparisons (Rungs 3–4):** Confirm through stage-crew receipts that the updated inclinations entered the live reasoning call, then replay consequential forks in the road as matched **blind twins** (`M0` vs. `M1` under identical facts, appraisals, and workbench files, with zero version hints) to prove substantive choices shifted.
3. **Tangible payoff and cross-domain transfer (Rungs 5–6):** Show that the new habit produces better work or clearer collaboration—and carries helpfully into unfamiliar territory, like taking premise-checking from a four-bedroom house into a skyscraper or from a 5 W circuit into a 3D printer, without dulling earlier strengths.

Walk through the full proof framework in [Evaluation](evaluation/README.md) and all 44 field checkpoints in [Acceptance criteria](evaluation/ACCEPTANCE.md).
