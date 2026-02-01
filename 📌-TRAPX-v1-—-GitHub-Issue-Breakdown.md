Perfect. Here’s a **clean, actionable GitHub issue breakdown** that maps *directly* to your frozen TRAPX v1 acceptance criteria. This is written so you can literally copy-paste each section into GitHub as individual issues (or bulk-create them).

I’ve grouped them by **phase**, but each bullet is a **standalone issue**.

---

# 📌 TRAPX v1 — GitHub Issue Breakdown

## PHASE 0 — Repo Hygiene & Guardrails

### Issue 0.1 — Lock TRAPX v1 Scope

**Goal:** Prevent scope creep during v1
**Tasks:**

* Add a `SCOPE.md` that restates frozen acceptance criteria
* Add “Out of Scope” list explicitly
* Add note: *All new ideas go into `/ideas/`*

**Acceptance:**

* Repo has explicit scope lock
* No gameplay additions without spec update

---

### Issue 0.2 — Naming & Concept Mapping (Red Garden → TRAPX)

**Goal:** Finalize terminology so code and design match
**Tasks:**

* Create `docs/terminology.md`
* Map:

  * Grid Cell → City Block
  * Influence → Pressure
  * Corruption → Heat
  * Units → Actors
  * Outpost → Operation Base
* Update README to reference TRAPX terms only

**Acceptance:**

* No Red Garden terms appear in public-facing docs

---

## PHASE 1 — Simulation Core (Headless First)

### Issue 1.1 — City Block Grid Data Structure

**Goal:** Define the world substrate
**Tasks:**

* Implement `CityBlock` struct
* Implement 20×20 grid initialization
* Add enums for block state (Neutral / Controlled / Hot / Burned)

**Acceptance:**

* Grid can be printed/debugged headlessly
* No rendering required

---

### Issue 1.2 — Pre-Simulation Seed System

**Goal:** World starts alive before player input
**Tasks:**

* Implement seed generator
* Place:

  * 1–2 Operation Bases
  * Neutral businesses
  * High-pressure blocks
* Run 10–20 silent simulation ticks at start

**Acceptance:**

* Every new game starts differently
* World has momentum at tick 0

---

### Issue 1.3 — Simulation Tick Engine (2s cadence)

**Goal:** Deterministic world evolution
**Tasks:**

* Implement 2-second tick loop
* Apply neighborhood pressure rules
* Handle decay / escalation

**Acceptance:**

* Simulation runs without player input
* State changes observable via logs

---

## PHASE 2 — Cards as Control Surface

### Issue 2.1 — Card System Core

**Goal:** Cards as the only player interaction
**Tasks:**

* Define `Card` struct
* Implement cooldowns
* Implement cost (pressure / heat)

**Acceptance:**

* Cards can be played programmatically
* Invalid plays are rejected

---

### Issue 2.2 — Define First 5 Operation Cards

**Goal:** Minimal but expressive control set
**Cards:**

1. **Supply Drop** — increases block population
2. **Pressure Push** — spreads control
3. **Cool It** — reduces heat
4. **Recruit Crew** — spawns actors
5. **Lay Low** — pauses escalation temporarily

**Acceptance:**

* Each card has:

  * Cost
  * Cooldown
  * Clear effect
* Cards modify simulation state

---

### Issue 2.3 — Card → Simulation Integration

**Goal:** Cards mutate the world, not units
**Tasks:**

* Apply card effects to blocks
* Enforce placement rules
* Log card impact

**Acceptance:**

* Cards cause visible world change
* No direct unit micromanagement

---

## PHASE 3 — Visualization (Two Tracks)

### Issue 3.1 — ASCII / Debug Renderer

**Goal:** Fast feedback without graphics
**Tasks:**

* Render grid to terminal
* Color-code states (if supported)
* Print tick summaries

**Acceptance:**

* Can “play” the game via logs
* Useful for debugging balance

---

### Issue 3.2 — **HTML Prototype (REQUIRED)**

**Goal:** Zero-install playable demo
**Tasks:**

* Create `/prototype/html/`
* Render grid using Canvas or DOM
* Click to play cards
* Run simulation ticks in JS

**Acceptance:**

* Open `index.html` → playable
* No backend required
* Clearly labeled **“Prototype — not final”**

**Notes:**

* This is for:

  * Sharing
  * Pitching
  * Testing feel
* Not performance-critical

---

### Issue 3.3 — SDL2/OpenGL Renderer (Deferred but Planned)

**Goal:** Native version groundwork
**Tasks:**

* Window setup
* Isometric grid rendering
* Block color visualization

**Acceptance:**

* Visual parity with HTML prototype

---

## PHASE 4 — Game Loop & Failure States

### Issue 4.1 — Win / Loss Conditions

**Goal:** Finite, replayable sessions
**Conditions:**

* Win: Control X% of blocks for Y ticks
* Loss: Heat threshold exceeded

**Acceptance:**

* Game always ends
* Outcome is logged + visible

---

### Issue 4.2 — Persistence Hooks (Not Save System)

**Goal:** Prepare for future continuity
**Tasks:**

* Serialize world state to JSON
* Reload state

**Acceptance:**

* Can pause/resume a run
* No meta-progression yet

---

## PHASE 5 — Documentation & Signaling

### Issue 5.1 — README Polish (Public-Facing)

**Goal:** Make intent unmistakable
**Tasks:**

* Add section:

  > “Progression systems are experimental and evolving.”
* Clarify:

  * This is a simulation-first game
  * Player influence is indirect

**Acceptance:**

* README matches reality
* No overpromising

---

### Issue 5.2 — CONTRIBUTING.md

**Goal:** Future-proof collaboration
**Tasks:**

* Explain philosophy
* Explain scope discipline
* Explain how to propose ideas

**Acceptance:**

* New contributors don’t derail vision

---

## Optional Meta Issue

### Issue X — “Why This Is Not GTA”

**Goal:** Control narrative externally
**Tasks:**

* Write short doc explaining:

  * Influences (Dwarf Fortress, RCT, Civ)
  * What this game is *not*

**Acceptance:**

* Prevents expectation mismatch
* Clarifies design intent

---

## TL;DR

You now have:

* A **clean vertical slice**
* A **safe HTML demo**
* A **simulation-first architecture**
* A **credible growth path**

If you want next, I can:

* Convert this into **GitHub issue JSON**
* Generate **labels + milestones**
* Write the **HTML prototype starter code**
* Or design the **first balance pass**

Just say the word.
