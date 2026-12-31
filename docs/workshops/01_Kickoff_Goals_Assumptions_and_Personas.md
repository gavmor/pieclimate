# Workshop Phase 1: Kickoff — Goals & Anti-Goals, Assumptions, and Proto-Personas

> **Application Subject:** Automated Planetary Climate & Biome Workbench implementing *Worldbuilding Pasta — An Apple Pie from Scratch, Part VIb: Climate: Biomes and Climate Zones*  
> **Working Codename:** **PieClimate** *(working title — subject to product branding)*  
> **Facilitator:** Antigravity (Labs Practices Facilitator)  
> **Balanced Team Participants:** Product Manager (`PM`), Product Designer (`PD`), Worldbuilding & Climatology SME (`SME`), Principal Engineer / Technical Architect (`ARCH`)

---

## 1. Goals & Anti-Goals

### Practice Metadata (from [goals-anti-goals/index.md](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/goals-anti-goals/index.md))
- **Why:** Align the core team and stakeholders around shared goals early so the team knows where to focus effort and avoids unwanted surprises down the road.
- **When:** Kickoff (revisited at Inception).
- **Length:** 45–60 min *(timeboxed: 7 min silent brainstorm, 2 min self-edit, share-out & affinity clustering, 6 dots/person voting, stakeholder confirmation)*.
- **Participants:** Core balanced team (`PM`, `PD`, `SME`, `ARCH`).

### Affinity-Clustered Board & Dot-Vote Tally

Each of the 4 participants cast **6 dot votes** (2 per goal category; 0 on Anti-Goals). Top 2 circled winners per category are highlighted with **🏆**.

| Category | Clustered Goal | Supporting Team Stickies | Dot Votes (8 max) | Selected? |
| :--- | :--- | :--- | :---: | :---: |
| **Product Goals** | **PG-1: End-to-End Automated 7-Step Pipeline on True Spherical Geometry** — Compress the multi-weekend 5-tool manual slog (Paint.NET + GPlates + Clima-Sim + `.wdf` sheet + layer tracing) into a single <30-minute spherical workspace with native geodesic distance & polar/antimeridian wrapping, preserving all glass-box intermediate layers. | PM, PD, SME, ARCH | **4** (`PM`, `PD`, `SME`, `ARCH`) | **🏆 Top Goal #1** |
| **Product Goals** | **PG-2: Fast Non-Destructive Iteration with Authorial Overrides ("Bake & Tweak")** — Let creators tweak orbital/topographic inputs and manually nudge/override intermediate layers (ice caps, currents, ITCZ, highs, fronts, rain zones, Köppen borders) without losing downstream consistency or hand-crafted edits. | PM, PD, SME, ARCH | **4** (`PM`, `PD`, `SME`, `ARCH`) | **🏆 Top Goal #2** |
| **Product Goals** | **PG-3: Crash-Free Temperature Simulation (Replacing Clima-Sim)** — Built-in 2D Energy Balance Model with 4 albedo classes, 4 elevation tiers, 4.46 °C/km lapse rate, 360-day/orbital cycle, and automated ice-albedo equilibrium (`<0 °C` ice / `<10 °C` forest). | SME, ARCH | 0 *(subsumed into PG-1/PG-2)* | Supporting |
| **Product Goals** | **PG-4: Rich Downstream Cartographic & Worldbuilding Outputs** — Export clean 2:1 equirectangular maps (14/31 Köppen zones, currents, winds, upwelling, coral reefs `≥18 °C`, sea ice `<-2 °C`, biogeographic dividers) plus clickable "why is this zone here / lived-in impacts" explanations. | PM, PD, SME, ARCH | 0 *(deferred to R2/R3)* | Supporting |
| **Business Goals** | **BG-1: Become the Trusted, Community-Validated Reference Standard for Part VIb** — Earn organic adoption across r/worldbuilding, Cartographers' Guild, and Worldbuilding Pasta readers (target: **1,000 MAU completing ≥1 full Step 1–7 export within 6 months**), validated against Earth (1951–1980) and Teacup Ae. | PM, PD, SME | **4** (`PM`, `PD`, `SME` ×2) | **🏆 Top Goal #1** |
| **Business Goals** | **BG-2: Sustainable Local-First / Zero-Friction Distribution & Retention** — Run smoothly on consumer desktop/browser hardware with near-zero unit compute cost (`<$0.02/MAU`), seamless GPlates/GIS/image-editor interoperability, and **≥40% Week-4 retention** among custom-heightmap creators. | PM, PD, ARCH | **4** (`PM`, `PD`, `ARCH` ×2) | **🏆 Top Goal #2** |
| **Business Goals** | **BG-3: Optional Creator Sustainability & Ecosystem Extensibility** — Validate willingness to support pro features (high-res vector/GIS exports, 31-zone mode, multi-epoch paleoclimate, external GCM NetCDF ingestion) by Month 6 without gating core realism. | PM, PD, ARCH | 0 | Future |
| **Project Goals** | **JG-1: Benchmark & Validate Core Assumptions Against Earth, Teacup Ae & Real Users** — Run early user validation (8–10 Part VIb practitioners) and build an automated **Earth (1951–1980) + Teacup Ae** calibration test harness (including +15 °C west / −10 °C east coastal anomalies & spherical grid benchmarks) before polishing. | PM, PD, SME, ARCH | **5** (`PM`, `PD`, `SME`, `ARCH` ×2) | **🏆 Top Goal #1** |
| **Project Goals** | **JG-2: Ship a Modular Thin Vertical Slice (End-to-End Steps 1–7) in 6 Weeks** — Decoupled, headless deterministic simulation core + inspectable stage-by-stage UI taking a 2:1 equirectangular heightmap + orbital settings all the way to 14-zone Köppen output (allowing Step 2 temperature swaps later). | PM, PD, SME, ARCH | **3** (`PM`, `PD`, `SME`) | **🏆 Top Goal #2** |

### Anti-Goals *(Explicitly Out of Scope Today — No Votes Required)*

1. **AG-1: Full 3D Navier-Stokes General Circulation Model (GCM).** We are NOT rebuilding ROCKE-3D, PlaSim, or MITgcm, nor simulating multi-hour 3D fluid dynamics, daily weather, or multi-year ENSO/El Niño oscillations.
2. **AG-2: Exotic / Non-Earthlike Planetary Regimes (Part VIc Scope).** No tidally locked worlds, extreme obliquities (`>40–45°`), high eccentricities, slow/fast non-3-cell rotators, or runaway greenhouse/alien atmospheres in v1.
3. **AG-3: Tectonic Reconstruction or Terrain Sculpting.** We do NOT replace GPlates, Wilbur, World Machine, or Wonderdraft; users bring an existing equirectangular landmass/topography input.
4. **AG-4: Automated Flora/Fauna Ecology, Hydrology/River Basins, Holdridge Zones, or Civilization Simulation.** Part VIb explicitly separates prescriptive *climate zones* from descriptive *biomes*; we map Köppen zones, marine layers, and biogeographic dividers—not procedural species or empires.
5. **AG-5: Opaque One-Click "Black Box" Generation.** Never hide intermediate physical layers (currents, highs, winds, precipitation) or strip authorial veto power.
6. **AG-6: Cloud GPU Compute, Mandatory Accounts, Social Feeds, or Mobile UI.** Desktop/browser local-first single-creator focus only.

### Exit-Criterion Check
> **Practice Success Criterion:** *"Success is when the core team and stakeholders have a clear and shared understanding of the top product, business, project/consulting engagement, and anti-goals."*  
> **Facilitator Verification:** **PASS.** Unanimous 4/4 consensus emerged on both top Product Goals (spherical 7-step automation + non-destructive authorial overrides), clear convergence on Business Goals (community-verified standard + local-first retention/interoperability) and Project Goals (Earth/Teacup Ae + user validation harness + 6-week modular thin slice), and tight Anti-Goal boundaries preventing GCM/tectonic scope creep.

---

## 2. Assumptions (2x2 Risk vs. Knowledge Matrix)

### Practice Metadata (from [assumptions/index.md](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/assumptions/index.md))
- **Why:** Expose implicit beliefs not yet backed by evidence so Discovery research and Lean Experiments target the riskiest unknowns first.
- **When:** Kickoff, prior to user research and architecture commitment.
- **Length:** 30–60 min *(silent generation of 32 total stickies across 4 roles → 50% pile discard → 16 survivors → de-duplicated to 10 distinct assumptions → strict vertical risk stack-rank → horizontal knowledge spread)*.

### De-Duplicated & Stack-Ranked Assumptions Catalog

*Vertical rank is strictly unique (1 = Highest Risk if wrong, 10 = Lowest Risk among survivors), per Step 6 of the facilitation script.*

| Risk Rank | ID | Assumption Statement | Source Role(s) | Risk Score (1–10) | Knowledge Level (1=Know Little, 10=Know A Lot) | 2x2 Quadrant |
| :---: | :---: | :--- | :--- | :---: | :---: | :--- |
| **1** | **A-1** | A fast, consumer-hardware **2D spherical Energy Balance Model (EBM)** with automated ice-albedo convergence can replace Clima-Sim with equal or better accuracy (`<3–5 °C` MAE on Earth 1951–1980) and clean calibration with Step 3's `+15 °C / −10 °C` coastal ocean-current thermal anomalies. | ARCH, SME, PM | 9.8 | 2.0 (Know Little) | **🔥 TOP-RIGHT (Priority #1)** |
| **2** | **A-2** | Part VIb's heuristic **ocean gyres, subtropical highs, continental winter highs, and slanted mid-latitude fronts** (Steps 3 & 5) can be formalized algorithmically for arbitrary fictional coastlines (archipelagos, narrow straits, inland seas, polar continents) without degenerate loops or broken Mediterranean/west-coast climates. | SME, ARCH | 9.2 | 1.8 (Know Little) | **🔥 TOP-RIGHT (Priority #2)** |
| **3** | **A-3** | Worldbuilders will **trust and adopt an automated heuristic/EBM pipeline** (rather than dismissing it as "less real" than a GCM or "less fun" than hand-painting) *provided* intermediate physical layers are transparent and manually editable. | PM, PD | 8.6 | 2.5 (Know Little) | **🔥 TOP-RIGHT (Priority #3)** |
| **4** | **A-4** | A **non-destructive layered override model** (manual edits to currents, ITCZ, highs, rain zones, and borders) can survive upstream orbital/topographic re-runs cleanly without creating physically incoherent Frankenstein maps or wiping user edits. | PD, ARCH | 8.0 | 3.2 (Know Little) | **🔥 TOP-RIGHT (Priority #4)** |
| **5** | **A-5** | The **6 additive Step 6 precipitation mechanisms** (warm currents, ITCZ ±15°, fronts, orographic ≥1 km, lee cyclogenesis ≥2 km, polar front 30°/40°) on a spherical mesh will compose into recognizable 14-zone Köppen maps (including 20° west-coast deserts and continuous `Af→Am→Aw→B` gradients) without excessive manual clean-up. | SME, ARCH, PM | 7.4 | 3.8 (Know Little–Some) | **🔥 TOP-RIGHT (Priority #5)** |
| **6** | **A-6** | Target users already possess (or can easily export) a **2:1 equirectangular heightmap with usable elevation/relief fidelity** (`0–1 / 1–2 / 2–4 / >4 km`), rather than only flat hand-drawn coastline sketches that stall onboarding at Step 0. | PM, PD, SME | 6.8 | 5.5 (Know Some) | **Top-Left / Borderline (Verify Early)** |
| **7** | **A-7** | **Progressive disclosure** can serve both deep hard-worldbuilders (inspecting anticyclones & lee cyclogenesis) and fast TTRPG/fiction mapmakers (15-minute preset-driven climate maps) in a single UX without alienating either persona. | PD | 6.0 | 2.8 (Know Little) | **🔥 TOP-RIGHT (UX Risk)** |
| **8** | **A-8** | The pain of **Clima-Sim crashes, 1,296-cell redrawing, `lastmap.bmp` gymnastics, and GPlates spherical measuring** is intense enough to switch users away from their existing Paint.NET/Photoshop manual habit. | PM | 5.4 | 6.5 (Know Some–Lot) | **Top-Left (Monitor)** |
| **9** | **A-9** | **Visual explainability** (toggleable isotherms, 2,000 km fetch rings, rainshadow overlays, click-to-inspect climate provenance) drives user confidence and community credibility more than chasing minor numerical accuracy gains. | PD, SME | 4.6 | 6.8 (Know Some–Lot) | **Bottom-Left (Low-Med)** |
| **10** | **A-10** | **14 reduced Köppen zones** cover ≥85% of users' v1 needs, with full 31-zone classification and biogeographic region dividers serving cleanly as opt-in extensions rather than day-1 blockers. | SME, PD, PM | 3.5 | 8.2 (Know A Lot) | **Bottom-Left (De-prioritize)** |

### 2x2 Assumptions Matrix (Visual Plot)

```mermaid
quadrantChart
    title Assumptions 2x2 Matrix — Risk vs. Knowledge
    x-axis "Know A Lot" --> "Know Little"
    y-axis "Lower Risk" --> "Higher Risk"
    quadrant-1 "ACT FIRST: Riskiest Unknowns"
    quadrant-2 "MONITOR: High Risk, Known"
    quadrant-3 "DEFER: Low Risk, Known"
    quadrant-4 "WATCH: Low Risk, Unknown"
    "A-1 Native EBM + Current Calib": [0.82, 0.96]
    "A-2 Procedural Gyres & Fronts": [0.86, 0.90]
    "A-3 Trust in Glass-Box Auto": [0.76, 0.84]
    "A-4 Override-Safe Re-Runs": [0.69, 0.78]
    "A-5 6-Layer Precip Composition": [0.63, 0.72]
    "A-6 Input DEM Fidelity": [0.46, 0.66]
    "A-7 Dual-Persona Progressive UX": [0.73, 0.58]
    "A-8 Switching Pull vs Paint.NET": [0.34, 0.52]
    "A-9 Explainability Drives Trust": [0.30, 0.42]
    "A-10 14-Zone Default Suffices": [0.18, 0.28]
```

### Immediate Action Owners for Top-Right Quadrant Assumptions
- **A-1 & A-2 (`ARCH` + `SME`):** Run a headless Python/Rust algorithmic spike on Earth (1951–1980) and Teacup Ae heightmaps before committing to full UI build.
- **A-3, A-4, A-6 & A-7 (`PD` + `PM`):** Validate via **Lean Experiments** (Earth/Teacup Ae interactive comparison + 8–10 practitioner interviews + real user heightmap audit).
- **A-5 (`SME` + `ARCH`):** Quantify Step 6/7 Köppen pixel-agreement against Earth 1951–1980 baseline and record which edge cases require guided overrides.

### Exit-Criterion Check
> **Practice Success Criterion:** *"Success happens when you have a fully arranged 2x2 grid that maps out the riskiest assumptions that must be addressed with research."*  
> **Facilitator Verification:** **PASS.** All 10 consolidated assumptions are strictly vertically stack-ranked with zero ties, mapped onto the 2x2, and 6 top-right unknowns (`A-1`–`A-5`, `A-7`) plus borderline `A-6` have explicit validation owners.

---

## 3. Proto-Personas (Human & Machina)

### Practice Metadata (from [personas/index.md](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/personas/index.md))
- **Why:** Create shared provisional alignment around target users—and key legacy systems via **Machina Personas**—before discovery research and journey mapping.
- **When:** Kickoff (prior to user interviews and Journey Mapping).
- **Length:** 45–60 min *(silent 4-quadrant creation across 4 roles → share-out → quadrant dot-voting → taped consolidated Primary Persona + Secondary Persona + 2 Machina Personas)*.

### Consolidated Primary Proto-Persona: **Maren Chen** ("The Hard-Realism Worldbuilder")
*(Assembled by combining the top-voted quadrants from PM's Maya Chen, Designer's Devon K., SME's Maren, and Architect's Devon.)*

| **Top-Left: Sketch, Setting & Thought** | **Top-Right: Behaviors** |
| :--- | :--- |
| **Name:** Maren Chen (28)<br>**Setting:** Late Saturday night at a dual-monitor home desk—GPlates 3D globe spinning on the left monitor, Paint.NET with 24 layers + Part VIb browser tab + Clima-Sim sitting on the right.<br>**Action:** Restarting Step 2 for the third time after Clima-Sim crashed when her cursor slipped outside the viewport while hand-clicking 2,000–4,000 m mountain cells—right after realizing she needs to change obliquity from 15° to 25° so her northern continent isn't all tundra.<br>**Emotion:** Intellectually energized by planetary realism; deeply fatigued by brittle multi-app busywork.<br>**Quote:** *"I spent three months building plausible plate tectonics in GPlates. I want to tweak axial tilt or nudge a mountain range without losing another entire Saturday to 1,296 grid clicks and `lastmap.bmp` gymnastics."* | • Works sequentially through *An Apple Pie from Scratch* (Parts I–VIb) for a flagship speculative-evolution or hard-sci-fi conworld.<br>• Juggles **GPlates** (tectonics + 3D globe great-circle distance measuring), **Paint.NET/GIMP/Photoshop** (20+ raster layers), **Clima-Sim demo** (or **Ostimeus's `.wdf` Google Sheet hack**), and Worldbuilding Pasta's **"Irradiance Fast Rot"** spreadsheet.<br>• Iterates orbital elements (obliquity, eccentricity, argument of obliquity, semimajor axis) or tries a **180° retrograde map flip** when continents turn out too uniform.<br>• Preserves intermediate **ocean currents, prevailing winds, and coastal upwelling** layers for downstream sailing trade routes, fisheries, rivers, and biogeographic regions.<br>• **Likes:** Transparent physical causality, Earth-calibrated plausibility, final artistic veto over messy boundaries.<br>• **Dislikes:** Black-box noise generators, unreadable FORTRAN/Linux GCMs (ROCKE-3D/PlaSim), Windows-only crashing tools, high-latitude equirectangular distortion. |
| **Bottom-Left: Demographics & Context** | **Bottom-Right: Needs & Goals** |
| • **Age / Day Job:** 28, QA engineer / technical writer / indie gameplay developer.<br>• **Hobby Time:** 6–10 focused hours/week on evenings & weekends.<br>• **Domain Literacy:** Strong self-taught grasp of Hadley/Ferrel cells, Coriolis, albedo, orographic rainshadows, and Köppen codes (`Af`, `Bwk`, `Csb`, `Dfb`), but **not** a FORTRAN atmospheric physicist.<br>• **Community:** Active on `r/worldbuilding`, `r/mapmaking`, Cartographers' Guild, and Worldbuilding Pasta comment threads.<br>• **Hardware:** Everyday consumer laptop/desktop (Windows, macOS, or Linux). | • **Goal:** Produce a peer-defensible 14-zone (and optionally 31-zone) Köppen climate map + marine/upwelling/wind/current layers grounded in her exact topography and orbit.<br>• **Core Pains:**<br>  1. **Severe iteration penalty:** Any orbital or mountain tweak invalidates Steps 2–7.<br>  2. **Tool fragmentation & data loss:** 720×420 resizing, unsaved Clima-Sim sessions, single `lastmap.bmp` overwrite, alt-tabbing to GPlates to measure 2,000 km fetch.<br>  3. **Confidence gap in Steps 5–6:** Second-guessing manual subtropical highs, slanted fronts, and lee cyclogenesis.<br>• **Hope:** A fast, glass-box "Part VIb Workbench" that automates spherical math and thermal/advection mechanics while keeping every intermediate layer inspectable, editable, and cleanly exportable. |

---

### Secondary Proto-Persona: **Elena Vance** ("The Story-First Cartographer")
*(Selected from Product Designer's secondary persona to test Assumption `A-7` on progressive disclosure.)*

| **Top-Left: Sketch, Setting & Thought** | **Top-Right: Behaviors** |
| :--- | :--- |
| **Name:** Elena Vance (32)<br>**Setting:** Sunday afternoon at the kitchen table with a laptop, preparing a homebrew TTRPG / fantasy novel world map before next week's Session 0.<br>**Action:** Skimming Part VIb's 10,000-word tutorial, overwhelmed by anticyclones and `Dwd`/`Csc` subcodes, tempted to eyeball a desert behind her mountains and hope her geology-major player doesn't call it out.<br>**Emotion:** Creative and eager to paint; intimidated by scientific setup.<br>**Quote:** *"I just want to drop in my continent map, get a believable climate layout I can tweak for my plot, and click any city to know what the weather, crops, and winters feel like."* | • Uses **Wonderdraft**, **Inkarnate**, **Azgaar**, or **Photoshop/Procreate**; rarely installs niche scientific desktop tools.<br>• Relies on summaries/YouTube (Artifexian, Part VIb's *In Summary* & *Impacts of Climate*).<br>• Often has narrative constraints ("I need a Mediterranean sea for merchant republics") and happily tweaks mountain relief or climate presets to get there.<br>• **Likes:** Presets (Earthlike / Icehouse / Hothouse), plain-English biome descriptions, quick PNG reference exports.<br>• **Dislikes:** Unexplained meteorological jargon, mandatory 7-stage setup before seeing a result. |
| **Bottom-Left: Demographics & Context** | **Bottom-Right: Needs & Goals** |
| • **Age / Role:** 32, UX copywriter, indie fantasy author & TTRPG Game Master.<br>• **Time Budget:** 2–4 hour weekend prep windows across multiple campaigns/settings per year.<br>• **Domain Literacy:** Basic intuition for latitude bands and rainshadows; unfamiliar with ITCZ, Coriolis reversals, or Köppen sub-letters. | • **Goal:** Turn a continent sketch/heightmap into a believable, visually readable 14-zone climate reference map in <15 minutes.<br>• **Needs:** Guided heightmap import, instant preset climate generation, light border brush overrides, and clickable *"What's it like to live here?"* cards (ecology, staple crops, travel hazards from Part VIb's *Impacts of Climate*). |

---

### Machina Personas *(External Systems We Must Integrate With or Replace)*

#### Machina Persona 1: **GPlates** ("Dr. Terra-Sphere — The Gruff Geophysicist")
| **Top-Left: Personification** | **Top-Right: Needs & Responsibilities** |
| :--- | :--- |
| **Archetype:** Uncompromising open-source academic geophysicist baffled why sci-fi authors keep asking it to act as a spherical tape measure.<br>**Voice:** *"Stop eyeballing 2,000 km on a flat map! Put it on my 3D globe."* | • **Inputs:** Georeferenced 2:1 equirectangular rasters (`−180..+180`, `−90..+90`) or tectonic `.gpml` + `.rot` models.<br>• **Role in Part VIb:** (1) Upstream topography/coastline source ("Rectangular" export); (2) Side-by-side 3D globe ruler for great-circle moisture/steppe distances; (3) Downstream 3D verification viewer for finished climate maps. |
| **Bottom-Left: About** | **Bottom-Right: Quirks** |
| • **Type:** Cross-platform C++/Qt desktop plate-tectonic GIS.<br>• **Formats:** `.gpml`/`.gpmlz`, `.rot`, `.shp`, `.geojson`, equirectangular PNG/JPG/GeoTIFF/NetCDF.<br>• **Projections:** 3D Orthographic Globe, **Rectangular** (Equirectangular), Mollweide, Robinson. | • Calls Equirectangular **"Rectangular"**, confusing newcomers.<br>• Zero climate modeling and no live sync—forces export/re-import cycles just to measure distances.<br>• Moving/renaming an imported raster breaks its cached `.gpml` wrapper.<br>• Seam artifacts at `±180°` antimeridian and `±90°` poles; defaults all great-circle distances to Earth radius (`6,371 km`). |

#### Machina Persona 2: **Clima-Sim** ("The Fragile 1990s Lab Instrument")
| **Top-Left: Personification** | **Top-Right: Needs & Responsibilities** |
| :--- | :--- |
| **Archetype:** Dusty beige-box university physics terminal—indispensable at rapid energy-balance temperature math, terrifyingly temperamental if you bump the desk.<br>**Voice:** *"Do not drag your cursor past my map border. Also, I have overwritten `lastmap.bmp` again."* | • **Inputs:** 4 land albedo types (*Permanent Ice, Dense Forest, Grass, Desert* + default *Water*); 4 elevation tiers (`0–1`, `1–2`, `2–4`, `>4 km`); `720×420` `.bmp`/`.jpg` overlay; orbital & forcing presets (or `.wdf` files via Ostimeus's formatter).<br>• **Outputs:** Monthly & mean annual surface temperatures (`4.46 °C/km` lapse rate), `lastmap.bmp` isotherms, right-click local annual temperature curves for ice-albedo checks. |
| **Bottom-Left: About** | **Bottom-Right: Quirks** |
| • **Type:** Legacy Windows desktop 2D Energy Balance Model (free demo edition).<br>• **Grid:** Max **1,296 equal-area cells** (stretched toward poles; coarse enough that New Zealand gets 1 cell and Hawaii vanishes).<br>• **Files:** `.wdf` presets, `720×420` BMP/JPG overlays, overwritten `lastmap.bmp`. | • **Crash-on-drag** when mouse leaves canvas while painting.<br>• **Cannot save terrain in free version** (forces manual redrawing or `.wdf` spreadsheet hacks).<br>• **360-day year** (Jan 1 = winter solstice; **180° offset** from argument of obliquity); semimajor axis doesn't change year length; day length doesn't alter circulation.<br>• **Physics gaps:** No precipitation; weak 50–70° ocean current transport (`+15 °C` too cold west / `−10 °C` too warm east); blocky mountain cold zones; overestimates `>4 km` plateaus.<br>• **Export gremlins:** Adds **1 extra bottom pixel row**, leaves isotherm edge gaps, non-2:1 aspect ratio. |

### User Research Validation Plan *(Step 9 of Proto-Personas Script)*
1. **Recruit 8–10 participants** via `r/worldbuilding`, `r/mapmaking`, Cartographers' Guild, and Worldbuilding Pasta communities (6 matching **Maren Chen**, 3–4 matching **Elena Vance**).
2. **Collect real input artifacts:** Ask participants to share the actual topography/heightmap files they start with (to validate Assumption `A-6`).
3. **Run 30-minute contextual interviews:** Walk through their last climate-mapping attempt to validate pain points, manual override habits (`A-3`, `A-4`), and jargon drop-off points (`A-7`).

### Exit-Criterion Check
> **Practice Success Criterion:** *"Success is when you've created a consolidated proto-persona and everyone in the room feels like it represents the target audience as best as possible... with a plan to validate via user research."*  
> **Facilitator Verification:** **PASS.** Consolidated Primary Persona (**Maren Chen**), Secondary Persona (**Elena Vance**), two Machina Personas (**GPlates** & **Clima-Sim**), and an actionable recruitment & validation plan are complete.
