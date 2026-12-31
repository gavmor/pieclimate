# Workshop Phase 3: Solution Framing — Brainstorming, Grooming, Prioritization & Risks

> **Preceding Artifacts:** [02_Problem_Discovery_Journey_Map_and_Prioritization.md](./02_Problem_Discovery_Journey_Map_and_Prioritization.md)  
> **Target Problems Addressed:** `PROB-1` through `PROB-5` (`HMW-1` through `HMW-5`)  
> **Balanced Team Participants:** `PM`, `PD`, `SME`, `ARCH` | **Facilitator:** Antigravity

---

## 1. Solution Brainstorming & Solution Grooming

### Practice Metadata
- **Solution Brainstorming** ([solution-brainstorming/index.md](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/solution-brainstorming/index.md)): 90–120 min — round-robin ideation across all 5 HMW sheets so PM, Design, SME, and Engineering all co-create solutions (~54 raw ideas generated).
- **Solution Grooming** ([solution-grooming/index.md](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/solution-grooming/index.md)): 1–4 hours — silent wall clustering, de-duplication, label refinement, and transfer to **11 Groomed Solution Epics** for prioritization.

### Groomed Solution Clusters (Transferred to Large Stickies)

| Epic ID | Groomed Solution Cluster (Large Sticky Label) | HMWs Served | Consolidated Ideas From Team | Immovable Requirements / Guardrails |
| :---: | :--- | :---: | :--- | :--- |
| **SOL-1** | **Smart Heightmap Importer, Elevation-vs-Relief Calibrator & Earth/Ae Starters** | HMW-1, HMW-4 | Drag-and-drop 2:1 PNG/GeoTIFF/color-coded maps; sea-level & 4-tier elevation slider (`0–1`, `1–2`, `2–4`, `>4 km`); multi-scale local relief extraction (`≥1 km`, `≥2 km`); 1-click **Earth (1951–1980)** & **Teacup Ae** starter presets. | Must handle messy non-DEM user PNGs gracefully; zero empty-state dead ends. |
| **SOL-2** | **Unified Equal-Area Spherical Mesh Core & Geodesic Engine** | HMW-4 | Equal-area icosahedral (Goldberg) or HEALPix spherical mesh (dual-res: ~2.5k preview / ~41k bake); exact great-circle distances (`200/1k/1.5k/2k/3k km`), zero pole singularities, native `±180°` wrapping; built-in geodesic ruler & elevation cross-section. | Eliminates GPlates ruler round-trips and high-latitude distortion structurally. |
| **SOL-3** | **Native 2D Spherical EBM + Auto-Converging Ice-Albedo Loop** | HMW-1, HMW-3 | Rust→WASM implicit Crank–Nicolson 2D seasonal EBM in Web Worker; 4 albedo classes, `-4.46 °C/km` lapse rate, `>4 km <10 °C` plateau cap; automatic `<0 °C` ice / `<10 °C` forest fixed-point convergence with Snowball-Earth (`~40°`) warning; Icehouse/Modern/Hothouse presets & automatic `180°` perihelion math. | Browser-first (`<$0.02/MAU`); Earth 1951–1980 calibration gate (`<3.5 °C` land MAE). |
| **SOL-4** | **Physics-Grounded Ocean Gyres & Calibrated Coastal Thermal Anomalies** | HMW-2 | Wind-driven 2D spherical barotropic streamfunction (Stommel/Munk PDE) over actual ocean + `<-2 °C` sea-ice mask; basin/inland-sea classification (inheriting adjacent current sign); Earth-residual-calibrated warm west / cold east coastal thermal kernel (`50–70°`). | Must pass 6-world topological stress test (Earth, Ae, supercontinent, archipelago, polar continent, inland sea). |
| **SOL-5** | **Seasonal ITCZ, Highs, Winds, Fronts & Ekman Upwelling Synthesizer** | HMW-2 | Smooth thermal equator → seasonal ITCZ; anchor oceanic subtropical highs (`25°` winter / `35°` summer) on cold gyres + winter continental highs (`5–10 °C` colder than sea); CW NH / CCW SH anticyclones, Coriolis-reversing cross-equator trades, mountain corralling, slanted mid-lat fronts, and seasonal upwelling (fisheries vs. coral inhibition). | Must expose clean seasonal July/January switch and glass-box vector overlays. |
| **SOL-6** | **6-Pass Spherical Geodesic Moisture Advection Engine** | HMW-2, HMW-4 | Separate inspectable passes into `Dry / Wet / Very Wet`: (1) Warm Currents onshore (`2k km`, `1 km` relief), (2) ITCZ `±15°`, (3) Mid-lat Fronts, (4) Orographic (`≥1 km`, `≤3k km`), (5) Lee Cyclogenesis (`≥2 km`, coast `≤200 km`), (6) Polar Front (`40°`/`30°`; `2k/1k/1.5k km`) with per-cell source bitmasks. | Hard compute cap `<3–5s` full bake; zero silent black-box rainfall magic. |
| **SOL-7** | **Automated Köppen-14 (+ Opt-In 31), Marine Zones, Steppe Buffers & Biogeography** | HMW-2, HMW-4 | Deterministic Step 4 Climate Bands + Step 7 14-zone Köppen rules; geodesic slope-thinned steppe rims (`100–300 km` tropics, `2×` high-lat); marine coral (`≥18 °C` winter) & sea ice (`<-2 °C`); toggleable Step 7 continuity/west-coast rules; opt-in 31-zone (`Ds`/`Dw` sanity flags) & starter Biogeographic Region dividers. | Default to 14 reduced zones; clearly distinguish prescriptive *climate zones* from descriptive *biomes*. |
| **SOL-8** | **Reactive Incremental DAG, Live Step 4 Orbital Sandbox & Snapshot Diff** | HMW-3 | Content-addressed stage DAG (`Terrain → EBM → Currents → Bands → Winds → Precip → Köppen`); dual-res slider drag (`~150ms` preview → full bake); 1-click **Retrograde 180° Spin Flip**; side-by-side Scenario Snapshot comparator (e.g., *Ae 15°* vs. *25°*) with biome % breakdown; auto-save JSON project file. | Zero silent data loss from Day 1; honest Earthlike orbital guardrails. |
| **SOL-9** | **Synchronized 3D Globe ↔ 2D Equirectangular Viewport & Two-Speed UI** | HMW-4, HMW-5 | Lockstep WebGL 3D Globe & infinitely wrapping 2:1 Equirectangular view; progressive disclosure (**Guided Express Mode** for Elena ↔ **Full 7-Step Studio Mode** for Maren) with calm season-synced layer stack. | Desktop web first (Windows/macOS/Linux); no mobile UI distractions. |
| **SOL-10** | **Glass-Box Provenance Inspector, Impacts Lore Cards & Multi-Layer Cartography Export** | HMW-2, HMW-5 | O(1) click-to-inspect causal trace (12-month temp curve, current delta, wind origin, Step 6 rain bitmask, Köppen rule) + plain-English Part VIb *Conditions, Ecology & Society* lore card; clean 2:1 PNG/GeoTIFF/SVG export pack (Köppen, currents, winds, upwelling, marine zones, isotherms) ready for GPlates/Wonderdraft/Photoshop. | Every intermediate layer needed for sailing routes & Part VII+ worldbuilding must be exportable. |
| **SOL-11** | **Non-Destructive "Bake & Tweak" Override Layer (Brushes & Draggable Handles)** | HMW-5 | Separate semantic **Override Delta Layer** (raster moisture/Köppen/ice paint patches + draggable high-pressure/ITCZ/current spline handles + *"Reset to physics"* eraser); persists cleanly across upstream parameter edits with amber staleness alerts ("Keep / Review / Re-bake"). | MVP ships raster mask deltas + draggable point handles (`Complexity 6`); full spherical Bézier current splines (`Complexity 8`) in Release 2. |
| **SOL-12** | **External Thermal Adapter (Clima-Sim `.wdf` & GCM NetCDF Import/Export)** | HMW-1 | Read/write Clima-Sim `.wdf` presets and ingest external GCM NetCDF temperature grids (PlaSim / ExoPlaSim / ROCKE-3D) cleanly at Stage 3/4. | Post-MVP ecosystem bridge (`Complexity 3` for `.wdf`, `6` for NetCDF). |

*(Out-of-scope blue-sky ideas parked in Icebox: WebGPU 2-layer primitive-equation fluid solver [`Complexity 10`], built-in continent/mountain terrain sculptor [`Value 6`, violates AG-3], animated monsoon flowlines [`Value 7`, Release 3 polish].)*

---

## 2. Solution Prioritization (2x2 Value vs. Engineering Complexity)

### Practice Metadata (from [solution-prioritization/index.md](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/solution-prioritization/index.md))
- **Why:** Identify high-value, manageable-complexity solutions to explore and build first rather than getting overwhelmed.
- **Facilitation Rule Enforced (Step 2 Callout):** *"Let everyone (PM, design, engineering) weigh-in on **user value** but **only let engineering identify relative complexity**."*
- **Axes (verbatim from script):**
  - **X-Axis:** Higher Complexity (Left = `10`) → Lower Complexity (Right = `1`)
  - **Y-Axis:** Lower User Value (Bottom = `1`) → Higher User Value (Top = `10`)

### Scored Solution Prioritization Table

| ID | Groomed Solution Epic | Avg Team User Value (Y, 1–10) | **Engineering-Only** Complexity (1–10) | X-Plot (`11 - Complexity`, Right = Easier) | Priority Tier |
| :-: | :--- | :-: | :-: | :-: | :--- |
| **SOL-10** | Glass-Box Provenance Inspector, Impacts Lore & Multi-Layer Exports | **9.3** | **3** | **8** | **🚀 Quick Win (MVP Slice 1)** |
| **SOL-1** | Smart Heightmap Importer, Relief Calibrator & Earth/Ae Starters | **9.8** | **4** | **7** | **🚀 Quick Win (MVP Slice 1)** |
| **SOL-7** | Automated Köppen-14 (+31), Marine Zones & Geodesic Steppe Buffers | **9.0** | **4** | **7** | **🚀 Quick Win (MVP Slice 1)** |
| **SOL-8** | Reactive Incremental DAG, Live Step 4 Orbital Sandbox & Snapshots | **9.0** | **5** | **6** | **🚀 Core MVP (Slice 1–2)** |
| **SOL-2** | Equal-Area Spherical Mesh Core & Geodesic Engine | **9.3** | **6** | **5** | **⚙️ Core Strategic Bet (MVP)** |
| **SOL-6** | 6-Pass Spherical Geodesic Moisture Advection Engine | **9.8** | **6** | **5** | **⚙️ Core Strategic Bet (MVP)** |
| **SOL-5** | Seasonal ITCZ, Highs, Winds, Fronts & Ekman Upwelling | **9.0** | **6** | **5** | **⚙️ Core Strategic Bet (MVP)** |
| **SOL-9** | Synced 3D Globe ↔ 2D Equirectangular Viewport & Two-Speed UI | **9.0** | **6** | **5** | **⚙️ Core MVP (2D First, 3D Slice 2)** |
| **SOL-3** | Native 2D Spherical EBM + Auto-Converging Ice-Albedo Loop | **9.8** | **7** | **4** | **🔬 High-Value Complex Bet (Spike First)** |
| **SOL-4** | Stommel/Munk Ocean Gyres & Calibrated Coastal Thermal Anomalies | **9.0** | **7** | **4** | **🔬 High-Value Complex Bet (Spike First)** |
| **SOL-11** | Non-Destructive "Bake & Tweak" Overrides *(MVP Masks=6 / Full Splines=8)* | **9.8** | **8** *(6 MVP)* | **3** *(5 MVP)* | **🔬 Phased: Masks in R1, Splines in R2** |
| **SOL-12** | External Thermal Adapter (Clima-Sim `.wdf` / GCM NetCDF) | **6.5** | **5** | **6** | **📦 Release 2 / Ecosystem Bridge** |

### 2x2 Solution Prioritization Matrix (Visual Plot)

```mermaid
quadrantChart
    title Solution Prioritization 2x2 — User Value vs. Engineering Complexity
    x-axis "Higher Complexity" --> "Lower Complexity"
    y-axis "Lower User Value" --> "Higher User Value"
    quadrant-1 "DO FIRST: High Value, Lower Complexity"
    quadrant-2 "STRATEGIC BETS: High Value, High Complexity"
    quadrant-3 "AVOID / DEFER: Low Value, High Complexity"
    quadrant-4 "NICE-TO-HAVE: Lower Value, Lower Complexity"
    "SOL-10 Inspector/Lore/Exports": [0.78, 0.91]
    "SOL-1 Importer + Earth/Ae": [0.68, 0.96]
    "SOL-7 Koppen-14/Marine/Steppe": [0.65, 0.88]
    "SOL-8 Reactive DAG & Orbit UI": [0.58, 0.88]
    "SOL-2 Spherical Mesh Core": [0.47, 0.91]
    "SOL-6 6-Pass Moisture Advection": [0.44, 0.96]
    "SOL-5 Winds/ITCZ/Highs/Upwell": [0.48, 0.86]
    "SOL-9 3D+2D Viewport & 2-Speed": [0.46, 0.85]
    "SOL-3 2D Spherical EBM": [0.32, 0.96]
    "SOL-4 Stommel/Munk Gyres": [0.30, 0.87]
    "SOL-11 Bake & Tweak Overrides": [0.22, 0.95]
    "SOL-12 .wdf / NetCDF Bridge": [0.56, 0.52]
```

> **Facilitator Synthesis Decision (Guided by `guide-to-product-discovery`):** Notice that `SOL-3` (Spherical EBM) and `SOL-4` (Stommel/Munk Ocean Gyres) sit in the **High Value, High Complexity** upper-left quadrant — exactly what the Product Discovery Guide warns about: *"Other times, you might choose to tackle a complex technical element early because it appears to be necessary for delivering value, but is also risky. In this case, consider building a proof of concept."* Therefore, we **spike `SOL-3` + `SOL-4` headlessly against Earth (1951–1980) & Teacup Ae first**, while building our thin vertical slice around the top-right quick wins (`SOL-1`, `SOL-7`, `SOL-8`, `SOL-10`) and slicing `SOL-11` cleanly (raster masks + point handles first, full spherical splines second)!

### Exit-Criterion Check (Solution Brainstorming, Grooming & Prioritization)
> **Practice Success Criteria:** Ideas directly tied to top problems/HMWs (`PASS`), clustered & labeled (`PASS`), and prioritized on Value vs. Engineering-Only Complexity into a manageable MVP focus (`PASS`).

---

## 3. Risks & Mitigations

### Practice Metadata (from [risks-and-mitigations/index.md](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/risks-and-mitigations/index.md))
- **Why:** Create psychological safety to surface product, UX, domain, and technical fears early and turn top high-risk items into concrete, assignable mitigation actions.
- **When:** Framing & Technical Discovery.
- **Length:** 30–60 min *(silent risk brainstorm → top 5 per role → paired plotting on Easy/Hard to Mitigate vs. Low/High Risk 2x2 → top 2 mitigations per pair → categorized readout)*.

### 2x2 Risks Matrix (Easy ↔ Hard to Mitigate vs. Low ↔ High Risk)

```mermaid
quadrantChart
    title Risks & Mitigations 2x2 — Mitigation Difficulty vs. Risk Severity
    x-axis "Easy to Mitigate" --> "Hard to Mitigate"
    y-axis "Low Risk" --> "High Risk"
    quadrant-1 "CRITICAL WATCH: High Risk, Hard to Mitigate"
    quadrant-2 "ACT IMMEDIATELY: High Risk, Easier to Mitigate"
    quadrant-3 "LOW PRIORITY: Low Risk, Easy"
    quadrant-4 "MONITOR: Lower Risk, Hard"
    "RSK-1 EBM Calibration & Bias Drift": [0.72, 0.94]
    "RSK-2 Gyre Topology Edge Cases": [0.82, 0.92]
    "RSK-3 Override DAG Merge Conflicts": [0.68, 0.85]
    "RSK-4 Realism Uncanny Valley": [0.65, 0.88]
    "RSK-5 Physics Rabbit Hole Creep": [0.46, 0.86]
    "RSK-6 Messy Heightmap Onboarding": [0.42, 0.84]
    "RSK-7 Dual-Persona Jargon Split": [0.38, 0.74]
    "RSK-8 DEM Noise / Relief Misfire": [0.38, 0.70]
    "RSK-9 WASM Perf Budget Blowout": [0.36, 0.68]
    "RSK-10 Out-of-Scope Exotic Regimes": [0.25, 0.66]
    "RSK-11 Single-Map Churn Ceiling": [0.70, 0.58]
```

### Categorized Priority Risks & Concrete Actionable Mitigations

| Category | ID | Risk | Severity / Diff | Concrete, Actionable Mitigation Plan | Owner |
| :--- | :---: | :--- | :---: | :--- | :---: |
| **Scientific / Algorithmic** | **RSK-1** | **EBM Numerical Instability & Step 3 Coastal Bias Mismatch:** Implicit EBM oscillates/snowballs, or its Earth error profile differs from Clima-Sim's, causing `+15 °C / −10 °C` corrections to double-count or misplace Bands A–E. | **9.3 / 7.0** | Build headless **Earth (1951–1980) + Teacup Ae Calibration Harness** in Sprint 0. Use unconditionally stable implicit Crank–Nicolson stepping + smooth sigmoid ice-albedo blending (`-2..+2 °C`). Diff our EBM against ERA5/1951–1980 observations and fit Step 3 coastal anomalies strictly to *our solver's* residuals (`<3.5 °C` land MAE CI gate). | `ARCH` + `SME` |
| **Scientific / Algorithmic** | **RSK-2** | **Ocean Gyre & High-Pressure Failure on Alien Continental Topologies:** Supercontinents, dense archipelagos, narrow straits, or polar seas break heuristic currents/highs. | **9.0 / 8.0** | Replace fragile coastline tracing with a **2D spherical Stommel/Munk barotropic streamfunction PDE** solved over the ocean + `<-2 °C` sea-ice mask (Dirichlet `ψ=0`), paired with a **6-world topological stress-test suite** (Earth, Teacup Ae, Pangaea, archipelago, polar continent, inland sea) and basin/inland-sea inheritance rules + Step 3/5 override safety valves. | `ARCH` + `SME` |
| **Product / Credibility** | **RSK-4** | **Realism "Uncanny Valley" Backlash:** Community veterans reject outputs if Earth signatures (Mediterranean, Sahara, Gobi rainshadow, Amazon, PNW Cfb, SE US Cfa) or Step 7 continuity (`Af→Am→Aw→B`, `20°` west coast deserts) look off. | **8.7 / 6.5** | Enforce **12 Golden Earth Assertions** in CI on every PR + run a Week 3 **blind side-by-side critique** of automated vs. hand-drawn Teacup Ae with 6–8 Part VIb practitioners (target: `≥75%` "plausible baseline" approval). Expose click-to-explain provenance on every cell. | `PM` + `SME` |
| **Product / Delivery** | **RSK-5** | **Physics-Engine Rabbit Hole (Scope Creep):** Team drifts into building Navier-Stokes/GCM fluid dynamics or Part VIc exotic worlds, blowing past 6-week slice. | **8.6 / 4.6** | Enforce a **2-week Walking Skeleton gate** (full Steps 1–7 in `<3s` on coarse mesh). Ban speculative solver complexity unless directly justified by a failing Golden Earth Assertion. Add explicit Earthlike-regime guardrails (`obliquity ≤ 40°`, `eccentricity ≤ 0.2`) in UI. | `PM` + `ARCH` |
| **UX / Architecture** | **RSK-3** | **"Bake & Tweak" Override Conflict & Trust Loss:** Upstream orbital/terrain edits either silently wipe manual overrides or produce physically absurd Frankenstein maps. | **8.5 / 6.8** | Persist manual edits as an explicit, stage-tagged **Semantic Override Delta Layer** separated from computed physics. On upstream changes, preserve overrides by default, display an amber **"Overrides affected — Review / Keep / Re-bake"** banner with hatched visual highlights, and supply an **"Erase to physics"** brush. | `PD` + `ARCH` |
| **UX / Onboarding** | **RSK-6** | **Messy Heightmap Onboarding Cliff & Elevation-vs-Relief Confusion:** Users upload painted fantasy maps or noisy 8-bit PNGs rather than clean DEMs, triggering broken elevation/relief barriers. | **8.4 / 4.2** | Audit 8–10 real community maps in Sprint 1. Build a forgiving **Import Calibrator** (auto sea-level detection, grayscale OR click-to-assign color swatches into 4 elevation tiers, multi-scale Gaussian smoothing to separate gradual `4 km` plateaus from sharp `1–2 km` ridges, quick fix-up brush) + 1-click **Earth** & **Teacup Ae** demos. | `PD` + `ARCH` |

### Exit-Criterion Check (Risks & Mitigations)
> **Practice Success Criterion:** *"Success is when you have a shared understanding of the biggest risks and have a set of action items to get started with."*  
> **Facilitator Verification:** **PASS.** All four disciplines contributed balanced technical, domain, UX, and business risks; the top 6 high-risk items have concrete, testable, owner-assigned mitigations ready for Sprint 0.
