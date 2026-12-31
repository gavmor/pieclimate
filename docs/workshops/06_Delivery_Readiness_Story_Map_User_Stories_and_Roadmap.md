# Workshop Phase 6: Delivery Readiness — Story Map, User Story Backlog & Outcome-Oriented Roadmap

> **Preceding Artifacts:** [03_Domain_Modeling_Ubiquitous_Language_Event_Storming_Boris_SNAP.md](./03_Domain_Modeling_Ubiquitous_Language_Event_Storming_Boris_SNAP.md) · [05_Business_Validation_Lean_Canvas_and_Lean_Experiments.md](./05_Business_Validation_Lean_Canvas_and_Lean_Experiments.md)  
> **Balanced Team Participants:** `PM`, `PD`, `SME`, `ARCH` | **Facilitator:** Antigravity

---

## 1. Story Mapping

### Practice Metadata (from [story-mapping/index.md](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/story-mapping/index.md))
- **Why:** Translate Discovery & Framing outcomes into a narrative backbone of user tasks and horizontal, equal-value release slices ready for IPM and iterative delivery.
- **Length:** 60 min *(Product Brief → silent happy-path task generation → backbone sequencing → secondary/blue-sky variations → horizontal release slicing & release goals)*.

### Step 1: Product Brief *(The Big Story)*
Hard-realism worldbuilders like **Maren Chen** spend 18–35 frustrating hours across five fragile tools (`GPlates`, `Paint.NET`, crash-prone `Clima-Sim`, spreadsheets) to execute *Worldbuilding Pasta's Part VIb* climate procedure—and dread tweaking axial tilt or mountains because any edit forces a full restart. **PieClimate** is a browser-first, equal-area spherical workbench that ingests a 2:1 equirectangular heightmap, runs an Earth-calibrated 7-step climate DAG in seconds, exposes every intermediate layer with click-to-read **Provenance Receipts**, and supports non-destructive **Override Delta Layers**. By compressing a multi-weekend slog into a <30-minute iterative sandbox—with both `Full Studio` depth for Maren and `Guided Express` clarity for **Elena Vance**—it delivers scientifically defensible, artistically owned climate atlases with zero Clima-Sim crashes or FORTRAN.

### Steps 2–11: Narrative Backbone & 3 Horizontal Release Slices

| Backbone Epic | 1. Ingest & Calibrate World | 2. Configure Orbit & State | 3. Solve & Inspect Pipeline (Steps 1–6) | 4. Understand & Classify Zones (Step 7) | 5. Apply Authorial Overrides ("Bake & Tweak") | 6. Export & Reuse Atlas |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Happy-Path User Tasks** | • Launch Benchmark Starter<br>• Upload & Calibrate 2:1 Heightmap<br>• Auto-Save / Reopen Project | • Tune Orbital, Insolation & Spin Params<br>• Verify Ice-Albedo & Guardrails<br>• Compare Scenario Snapshots | • View Step 2–4 Temps & Climate Bands<br>• Toggle Step 3/5/6 Glass-Box Layers<br>• Navigate 3D Globe & Measure km | • Review 14-Zone Köppen & Marine Zones<br>• Inspect Causal Receipts & Lore<br>• Extend to 31 Zones / Biogeography | • Paint Non-Destructive Overrides<br>• Sculpt Vector Currents / Highs<br>• Resolve Stale Overrides on Re-Run | • Export Layered 2:1 PNG Pack<br>• Export GIS / Vector / Pro Packs<br>• Share & Archive `.world.json` |
| **🎯 Release 1: MVP / Walking Skeleton (6 Weeks)**<br>*Goal: End-to-end heightmap → Earth-calibrated 14 Köppen Zones in <30 min with zero Clima-Sim toil.* | • 1-click **Earth (1951–1980)** & **Teacup Ae** starters<br>• Drag-drop 2:1 grayscale PNG + **Elevation-Tier Calibrator** (sea level + `0–1/1–2/2–4/>4 km` preview + quick fix-up brush)<br>• Local IndexedDB auto-save + `.world.json` save/load | • Orbital & Climate-State Dock (Obliquity, Eccentricity, Arg. of Obliquity visual dial, Insolation, LGM/Modern/Cretaceous presets, **1-click Retrograde Flip**)<br>• Auto ice-albedo convergence pill + `~40°` Snowball & Out-of-Regime warnings | • Headless Rust→WASM **L4 preview (`≤300 ms`) / L6 bake (`≤3–5 s`)** DAG: Spherical EBM + Stommel/Munk Gyres + Seasonal Winds/Upwelling + 6-Pass Geodesic Precip<br>• **7-Step Pipeline Rail** + *July/Jan/Annual* pill<br>• Synced **3D Globe ↔ Infinite-Wrap 2D Canvas** + native Geodesic Ruler | • Automated **14 Reduced Köppen Zones** + slope-thinned geodesic steppe rims + Marine Sea Ice (`<-2 °C`) & Coral (`≥18 °C`)<br>• **Provenance Receipt** click popover + plain-English **Biome Field Cards**<br>• `Guided Express` ↔ `Full Studio` switch | • Seamless-wrap **Step 6 Precip Brush** & **Step 7 Köppen Polish Brush** on separate **Override Delta Layer**<br>• **Reset-to-Physics Eraser**<br>• Non-blocking **Stale Override** inline banner & hatched highlight on orbital re-run | • Lossless matched-res **2:1 PNG Layer Pack ZIP** (14-Zone Köppen, Step 4 Bands, Ocean Currents, Summer/Winter Winds & Upwelling, Marine Zones, Isotherms, Legend) |
| **🚀 Release 2: Full Authorial Studio & Interop (Mos 2–4)**<br>*Goal: Deepen creative control, eliminate flat-coastline onboarding cliffs & hit ≥40% W4 retention.* | • Hypsometric color-swatch mapper (Wonderdraft/Inkarnate PNGs) + Flat-coastline **Quick-Mountain Ridge Painter**<br>• GeoTIFF DEM import | • **Scenario Snapshots Drawer** (pin 4 orbital runs, habitability % bars, swipe-compare curtain)<br>• Ice-albedo before/after diff scrubber | • Clima-Sim `.wdf` import/export adapter<br>• Moisture-reach (`1k/2k/3k km`) & rainshadow-ridge debug halos<br>• Tunable pass distance/relief sliders (non-Earth radius scaling) | • Opt-in **31 Full Köppen Zones** toggle with `Ds`/`Dw` plausibility linter<br>• Auto-seeded editable **Biogeographic Regions** barrier overlay<br>• Pin & name custom cities with Earth-analog tags | • **Step 3 Ocean Current Warm/Cold Flip & Strait Override**<br>• **Step 5 Draggable ITCZ, Subtropical High & Front Splines**<br>• Selective per-region *Keep / Re-bake* controls | • **SVG vector overlays** (crisp currents, winds, fronts, contours) + layered **PSD/XCF** export<br>• Shareable read-only scenario URLs |
| **🔭 Release 3: Extended Climatology & Pro Ecosystem (Mos 5+)**<br>*Goal: Validate Cartographer Pro sustainability & bridge downstream worldbuilding/GCM ecosystems.* | • Built-in lightweight **Continent & Mountain Sketcher** (mapless Elena)<br>• Multi-epoch paleoclimate project series | • Custom CO₂ / atmospheric forcing curves<br>• Plain-English **"Climate Goal Nudge" Advisor** | • External **GCM NetCDF Adapter** (PlaSim / ExoPlaSim / ROCKE-3D)<br>• **12-Month Animated Seasonal Pulse** (ITCZ monsoon reversal & gyre flowlines) | • Macro re-seed loop (Step 7 → Step 1 albedo re-run)<br>• Exportable **World Climate Almanac** (Markdown/PDF gazetteer) & custom biome naming | • Custom palette & regional rule override profiles | • **Cartographer Pro** 4K/8K GeoTIFF/GeoJSON packs, cloud snapshot sync, animated GIF/MP4 showcase & Part VII hydrology handoff |

### Exit-Criterion Check (Story Mapping)
> **Practice Success Criterion:** *"You're done when the team feels like they have an accurate representation of what will be built and a backlog of user stories."*  
> **Facilitator Verification:** **PASS.** Product brief, 6-epic narrative backbone, and 3 clearly scoped release slices are agreed across PM, Design, SME, and Engineering.

---

## 2. Release 1 (MVP) User Story Backlog — Ready for IPM

### Practice Metadata (from [user-stories/index.md](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/user-stories/index.md) & [writing-agile-user-stories.md](https://github.com/gavmor/labs-practices-skill/blob/main/references/guides/writing-agile-user-stories.md))
- **Quality Standard Enforced:** **INVEST** (*Independent, Negotiable, Valuable, Estimatable, Small, Testable*) — every user story names an authentic Proto-Persona (**Maren Chen** or **Elena Vance**) or a concrete backend processor actor (per *Writing Agile User Stories for Event-Based Systems*), states value *outside* the app in `SO THAT`, and includes testable Gherkin `GIVEN / WHEN / THEN` Acceptance Criteria + concise Out-of-Scope notes.

---

### A. Core End-to-End Human User Stories (Release 1 MVP)

#### `US-01` — Load Earth (1951–1980) & Teacup Ae Benchmark Starters *(2 pts)*
- **AS** Maren Chen,
- **I WANT** to load a pre-calibrated Earth (1951–1980) or Teacup Ae starter world in one click and view its 14 Köppen zones on synced 2D and 3D views,
- **SO THAT** I can judge the engine's scientific realism against familiar planets before investing time preparing my own setting's map.
- **Acceptance Criteria:**
  - **GIVEN** Maren lands on the welcome screen, **WHEN** she clicks *"Load Earth (1951–1980)"* or *"Load Teacup Ae"*, **THEN** the spherical pipeline finishes in `≤3 s` and displays the 14 reduced Köppen zones plus Marine Sea Ice (`<-2 °C`) and Coral Reefs (`≥18 °C`) on a 2:1 equirectangular map.
  - **GIVEN** Earth (1951–1980) is active with default settings, **WHEN** Maren inspects canonical regions (Amazon, Sahara, Southern California/Mediterranean, Gobi, NW Europe, SE China, Siberia), **THEN** all 12 golden regions match expected Köppen classes.
  - **GIVEN** either starter is loaded, **WHEN** she toggles to the **3D Globe**, **THEN** polar caps and the `±180°` antimeridian wrap seamlessly with zero visible seam.
- **Out of Scope:** Editing starter heightmaps; 31-zone sub-codes (R2).

#### `US-02` — Upload & Visually Calibrate a Custom 2:1 Heightmap *(3 pts)*
- **AS** Elena Vance (and Maren Chen),
- **I WANT** to drag-and-drop my existing 2:1 equirectangular PNG/JPEG map and visually dial sea level and Part VIb's 4 elevation tiers (`0–1`, `1–2`, `2–4`, `>4 km`),
- **SO THAT** I can turn my own continents into a climate map in under 5 minutes without resizing `720×420` BMPs or clicking 1,296 Clima-Sim cells.
- **Acceptance Criteria:**
  - **GIVEN** Elena drops an 8-bit or 16-bit equirectangular PNG/JPEG onto the import zone, **WHEN** the **Elevation-Tier Calibrator** opens, **THEN** she can adjust a live *Sea Level* slider and 3 mountain handles (`1 km`, `2 km`, `4 km`) with instant high-contrast preview and a quick 4-tier fix-up brush.
  - **GIVEN** she uploads a non-2:1 image or a flat 2-color coastline mask (zero elevation variance), **WHEN** validation runs, **THEN** a non-blocking banner explains how missing relief affects lapse rate/rainshadows and lets her proceed safely with flat `0–1 km` land rather than crashing.
  - **GIVEN** she clicks *"Generate Climate"*, **WHEN** sampling onto the equal-area spherical mesh completes, **THEN** multi-scale smoothing suppresses 8-bit stair-step noise and separates *Absolute Elevation* from *Local Relief*, rendering her 14-zone map in `≤3 s`.
- **UI Notes:** Express 3-step top bar (`1. Map → 2. Planet Vibe → 3. Climate & Export`); persistent top-right `Switch to Full Studio (7 Steps)` toggle.
- **Out of Scope:** Wonderdraft color-swatch auto-mapper & GeoTIFF import (R2); built-in continent drawing from scratch (R3).

#### `US-03` — Live Orbital, Insolation & Retrograde Spin Sandbox (Step 2 & Step 4 Gate) *(5 pts)*
- **AS** Maren Chen,
- **I WANT** to adjust obliquity, eccentricity, argument of obliquity, insolation (semimajor axis), greenhouse preset, and retrograde spin direction—with automatic ice-albedo equilibrium and live Step 4 Climate Band previews,
- **SO THAT** I can dial in my planet's habitability in seconds instead of facing a 10-hour sunk-cost restart.
- **Acceptance Criteria:**
  - **GIVEN** an active World Project, **WHEN** Maren adjusts Obliquity (`0–45°`), Eccentricity (`0–0.2`), Argument of Obliquity (`0–360°` visual dial — auto-translated via `180°` offset on the 360-day year with zero manual math), Insolation (`AU`), Greenhouse Preset (`LGM −5 °C`, `Modern 15 °C`, `Cretaceous +9.5 °C`), or clicks *Flip Planet Spin* (reversible `180°`/Coriolis flip), **THEN** Step 4 Climate Bands (`A ≥18 °C`, `C ≥0 °C & ≥10 °C` hot/cool at `22 °C`, `D ≥10 °C` split at `±2 mo`, `ET 0–10 °C`, `EF <0 °C`) and Marine Zones (`Coral ≥18 °C`, `Sea Ice <-2 °C`) preview in `≤500 ms` (L4), followed by a full L6 Step 7 re-bake in `≤3–5 s`.
  - **GIVEN** the Step 2 EBM runs (`4.46 °C/km` lapse rate across 4 albedo classes), **WHEN** convergence finishes, **THEN** all land `<0 °C` peak summer has Permanent Ice, no `>0 °C` land has Permanent Ice, no `<10 °C` cell has Dense Forest, and an inline badge reports *"Converged in N passes"*.
  - **GIVEN** ice advances equatorward of `~40°` latitude OR inputs exceed Earthlike guardrails (`obliquity >35–40°` or `eccentricity >0.2`), **WHEN** the run finishes, **THEN** a non-blocking **Snowball Threshold** or **Out-of-Regime** warning explains which Part VIb assumptions degrade.
- **Out of Scope:** Saved Scenario Snapshots & swipe-compare curtain (R2); exotic tidally locked/non-3-cell planets (Anti-Goal).

#### `US-04` — Coupled Ocean Currents, Seasonal Winds, Fronts & Ekman Upwelling Layers *(5 pts)*
- **AS** Maren Chen,
- **I WANT** physically coupled ocean currents, calibrated coastal/plateau temperature corrections, seasonal ITCZ, subtropical & winter continental highs, prevailing winds, fronts, and Ekman upwelling rendered as toggleable glass-box layers,
- **SO THAT** my precipitation drivers stay physically consistent and I can map authentic sailing routes and coastal fisheries for my world.
- **Acceptance Criteria:**
  - **GIVEN** converged Step 2 temperatures and coastlines, **WHEN** Steps 3 & 5 execute in `Full Studio` mode, **THEN** Maren can toggle *July / January* views of: (1) Warm/Cold ocean currents (with minor bays/inland seas inheriting adjacent ocean sign, `>4 km` plateaus capped `<10 °C`, and Earth-residual-calibrated `50–70°` coastal thermal anomalies), (2) Smoothed seasonal ITCZ, (3) Oceanic subtropical highs (`~25°` winter / `~35°` summer off cold gyre legs) and winter continental highs (`5–10 °C` cooler than sea), (4) CW NH / CCW SH anticyclones, Coriolis-reversing cross-equator trade winds, mountain-corralled flows, and slanted mid-lat fronts, and (5) Seasonal **Ekman Coastal Upwelling** (land left of wind in NH / right in SH, tagged for *summer fisheries*, *fog*, and *winter coral inhibition*).
  - **GIVEN** Maren focuses on any step on the 7-Step Pipeline Rail, **WHEN** that layer activates, **THEN** non-primary overlays auto-dim to `≤35%` opacity so arrows and relief stay readable.
- **Out of Scope:** Draggable ITCZ/high-center handles & current warm/cold flipping (R2, scoped per `EXP-1`); animated monsoon particles (R3).

#### `US-05` — 6-Pass Spherical Geodesic Precipitation & Causal Provenance Receipt *(5 pts)*
- **AS** Maren Chen,
- **I WANT** both seasonal precipitation maps computed natively on the sphere via Part VIb's 6 additive passes—and to click any cell to inspect its **Provenance Receipt**,
- **SO THAT** I never alt-tab to GPlates's ruler tool again and can explain *why* any desert, monsoon, or rainshadow exists to my readers or players.
- **Acceptance Criteria:**
  - **GIVEN** seasonal adjusted temperatures, winds, currents, fronts, and local relief, **WHEN** Step 6 runs in parallel for Peak Summer and Peak Winter, **THEN** land cells are classified into `Dry / Wet / Very Wet` via 6 toggleable geodesic passes: (1) Warm Currents onshore (`≤2,000 km`, stopped at ITCZ/front/`≥1,000 m` relief), (2) ITCZ `±15°` (carved around highs), (3) Mid-Lat Fronts, (4) Orographic (`≥1,000 m` upwind relief, `≤3,000 km` from sea), (5) Lee Cyclogenesis (`≥2,000 m` relief & ocean `≤200 km` downwind), and (6) Polar Front (`40°` sum / `30°` win; `Wet` only: `2k` downwind / `1k` upwind / `1.5k` crosswind).
  - **GIVEN** any land or sea cell on 2D or 3D view, **WHEN** Maren clicks it, **THEN** a **Provenance Receipt** opens in `<200 ms` showing: lat/lon & elevation tier, 12-month temp sparkline + coastal current delta, exact active `PrecipSourceMask` passes & geodesic fetch km (or blocking ridge height), matched Köppen rule, and active override indicator.
- **Out of Scope:** Custom km scaling sliders for non-Earth radii (R2); quantitative mm/day Holdridge conversion (R3).

#### `US-06` — Automated 14-Zone Köppen Classification, Geodesic Steppe Rims & Part VIb Touch-Up Toggles *(3 pts)*
- **AS** Maren Chen,
- **I WANT** my planet automatically classified into Part VIb's 14 reduced Köppen zones with slope-aware spherical steppe borders and toggleable continuity refinements,
- **SO THAT** I immediately get a clean, distortion-free climate map without manual boolean layer intersection.
- **Acceptance Criteria:**
  - **GIVEN** Step 4 Climate Bands and Step 6 Seasonal Precipitation, **WHEN** Step 7 executes, **THEN**: (1) `ET` & `EF` remain untouched; (2) Dry-both-seasons land becomes `Bw` bordered on all non-arid *land* edges (never forced on coasts) by geodesic `Bs` steppe (`100–300 km` tropics, `2×` mid/high lat, thinned on steep slopes, filling tiny arid pockets) split Hot (`Bwh`/`Bsh` in A/C) vs. Cold (`Bwk`/`Bsk` in D); (3) Band D retains Humid Continental / Subarctic; Band C maps dry-summer → Mediterranean, wet-summer `≥22 °C` → Humid Subtropical, `<22 °C` → Oceanic; (4) Band A resolves `Af`/`Am`/`Aw` with continuous `Af→Am→Aw→B` transitions.
  - **GIVEN** Maren inspects Step 7 settings, **WHEN** she toggles Part VIb's two explicit refinements (*ITCZ Pass-Through Equatorial Wetting* and *`~20°` West-Coast Desert Extension*), **THEN** the map updates cleanly in `<500 ms`.
- **Out of Scope:** Opt-in 31-Zone Köppen extension & Biogeographic Regions (R2).

#### `US-07` — Plain-Language Biome Field Cards & Express Mode Presets *(2 pts)*
- **AS** Elena Vance (in `Guided Express` mode),
- **I WANT** to click any climate region to read what weather, wildlife, crops, and travel hazards feel like there—and try quick Icehouse/Earthlike/Hothouse presets or Spin Flip,
- **SO THAT** I can populate believable fantasy cultures and kingdoms for next week's campaign without decoding meteorology jargon.
- **Acceptance Criteria:**
  - **GIVEN** Elena is in `Guided Express` mode, **WHEN** she views her 14-zone map, **THEN** zones display plain-English names (*Mediterranean*, *Oceanic Forest*, *Cold Steppe*) and hide Step 3–6 diagnostic controls until she clicks *"Full Studio"*.
  - **GIVEN** she clicks any land region, **WHEN** the **Biome Field Card** drawer opens, **THEN** it shows seasonal feel, Earth examples, and concise *Conditions, Ecology & Society* takeaways grounded in Part VIb (explicitly noting that *Climate Zones* inform—rather than dictate—descriptive *Biomes*).
  - **GIVEN** she selects a preset (*Icehouse / Earthlike / Hothouse*) or clicks *Flip Spin*, **THEN** the map refreshes in seconds while keeping her camera centered on the same region.
- **Out of Scope:** Custom city pins & PDF World Almanac export (R2/R3); AI lore generation (Anti-Goal).

#### `US-08` — Non-Destructive Override Brushes & Stale Override Banner *(5 pts)*
- **AS** Maren Chen,
- **I WANT** my hand-painted Step 6 precipitation and Step 7 Köppen polish edits stored on a separate **Override Delta Layer** that preserves my work and warns me gracefully if I later change orbital parameters,
- **SO THAT** I can apply personal artistry to tricky regions without fearing that a later orbital tweak will silently wipe or corrupt my edits.
- **Acceptance Criteria:**
  - **GIVEN** Maren uses the Step 6 *Precipitation Brush* or Step 7 *Köppen Polish Brush* across the `±180°` antimeridian or polar edges, **WHEN** she releases the stroke, **THEN** it wraps seamlessly on the sphere, persists as an `OverrideDelta`, and updates downstream layers in `<1 s`.
  - **GIVEN** active overrides exist, **WHEN** Maren changes *Obliquity* (`15° → 25°`) or clicks *Flip Spin*, **THEN** her overrides are **never silently deleted**; impacted regions show a subtle toggleable hatched highlight and a non-blocking top banner (*"N override regions affected by orbital change — Keep | Re-bake to Physics"*).
  - **GIVEN** she selects the **Reset-to-Physics Eraser**, **WHEN** she paints over any overridden cell, **THEN** it immediately reverts to freshly computed physics (`Ctrl+Z` undo supported).
- **Out of Scope:** Step 3 current flipping & Step 5 draggable ITCZ/high splines (R2).

#### `US-09` — Continuous Local Auto-Save & Multi-Layer Cartography Pack Export *(3 pts)*
- **AS** Maren Chen (and Elena Vance),
- **I WANT** my World Project to auto-save continuously in my browser and export a ZIP of pixel-aligned 2:1 equirectangular PNG layers plus a portable `.world.json` file,
- **SO THAT** I never lose work to a crash and can drop clean climate, current, and wind underlays straight into Paint.NET, Wonderdraft, Photoshop, or GPlates.
- **Acceptance Criteria:**
  - **GIVEN** any uploaded heightmap, parameter tweak, or override edit, **WHEN** the user refreshes or reopens the browser tab, **THEN** the exact World Project restores automatically from IndexedDB with zero data loss.
  - **GIVEN** the user clicks *Export Atlas Pack* and selects desired layers, **WHEN** export completes, **THEN** a ZIP downloads containing matched-resolution, seam-free 2:1 PNGs (inverting any Retrograde Spin transform): *14-Zone Köppen + Legend*, *Step 4 Bands*, *Ocean Currents*, *Summer & Winter Prevailing Winds + Upwelling*, *Marine Sea Ice & Coral*, *Isotherms*, plus a deterministic `.world.json` project file that reproduces the exact map on any OS.
- **Out of Scope:** Layered `.psd`/`.svg` vector overlays (R2); 4K/8K GeoTIFF Pro tier & cloud sync (R3).

---

### B. Event-Based System / Technical Stories *(Following [writing-agile-user-stories.md](https://github.com/gavmor/labs-practices-skill/blob/main/references/guides/writing-agile-user-stories.md))*

#### `ENG-01` — Dual-Resolution Reactive DAG Scheduling with Cooperative Cancellation *(3 pts)*
- **AS** the **DAG Orchestrator** (`WorkspaceContext`),
- **I WANT** to hash only invalidated DAG subgraphs, abort superseded Web Worker jobs via `AbortSignal`, and run an instant `Level 4` preview followed by a debounced `Level 6` bake,
- **SO THAT** the UI delivers `≤300 ms` interactive orbital scrubbing and `≤500 ms` Stage 6–7 override re-bakes without freezing the main thread or rendering out-of-order race states.
- **Acceptance Criteria:**
  - **GIVEN** a cached `Level 6` run in `ArtifactStore`, **WHEN** `Stage6PrecipOverrideApplied` modifies only Summer Hydrology, **THEN** cached `StageArtifact` hashes for Stages 1–5 and Winter Stage 6 are reused and `ui.stage.updated` emits in `≤500 ms`.
  - **GIVEN** an in-flight `Level 6` thermal bake (`runId = 41`), **WHEN** `OrbitalParamsConfigured` (`runId = 42`) arrives, **THEN** `AbortSignal` cancels `runId = 41`, late `runId < 42` events are discarded, `Level 4` (`~2,562` cells) completes in `≤300 ms`, and `Level 6` (`~40,962` cells) queues after a `150 ms` debounce.

#### `ENG-02` — Spherical Stommel/Munk Barotropic Streamfunction Gyre & Coastal Anomaly Solver *(5 pts)*
- **AS** the **Ocean Circulation Solver** (`OceanContext`),
- **I WANT** to segment open-ocean basins, solve $\beta \frac{\partial \psi}{\partial \lambda} + r \nabla^2 \psi = \nabla \times \tau$ with Dirichlet $\psi = 0$ on coastlines and `<-2 °C` summer sea ice, and apply Earth-residual-calibrated coastal thermal anomalies,
- **SO THAT** Step 3 produces physically coherent gyres and coastal temperatures across arbitrary alien continents without brittle coastline tracing.
- **Acceptance Criteria:**
  - **GIVEN** Earth 1951–1980 `terrain.baked` and `thermal.converged` artifacts on `Level 6`, **WHEN** `dag.stage.requested[OCEAN]` executes, **THEN** isolated inland seas (`<2%` ocean area) are excluded, NH gyres circulate CW and SH CCW, coastal anomalies close EBM residuals at `~60°` (`+10..15 °C` west / `-6..10 °C` east), and `ocean.solved` emits in `≤1.5 s` WASM.
  - **GIVEN** a fractured archipelago or equatorial strait fixture, **WHEN** the sparse linear solver runs, **THEN** lateral viscosity regularization prevents `NaN`/singular matrices and outputs continuous current streamlines.

#### `ENG-03` — Headless Earth (1951–1980) & Teacup Ae Numerical Regression CI Harness *(3 pts)*
- **AS** the **Thermal Simulation Processor** CI verification pipeline,
- **I WANT** to execute Stages 1–7 headlessly against Earth (1951–1980), Teacup Ae (`15°` & `25°` tilt), and extreme stress fixtures on every PR,
- **SO THAT** physics regressions, calibration drift, or non-deterministic hashes can never ship to users.
- **Acceptance Criteria:**
  - **GIVEN** Earth 1951–1980 DEM and ERA5/CRU golden climatology in CI, **WHEN** `cargo test --release --test earth_benchmark` runs, **THEN** CI passes only if ice-albedo converges in `≤15` iterations (`ΔT <0.1 °C`), post-ocean land MAE `≤3.5 °C`, Köppen-14 agreement `≥75–80%`, `12/12` Golden Earth Assertions pass, and consecutive runs produce bit-identical `artifactHash` values.
  - **GIVEN** Teacup Ae (`15°` vs. `25°`) and an extreme `0.85 AU / 45°` stress fixture, **WHEN** the suite runs, **THEN** Teacup Ae shows expected northern tundra retraction with zero warnings, while the stress fixture cleanly emits `thermal.converged.with_warning` (zero panics/`NaN`).

**Total Release 1 MVP Backlog Size:** **44 Fibonacci Points** across 12 independently deliverable vertical slices (~6 weeks for a balanced team pair-programming at ~7–8 pts/week!).

### Exit-Criterion Check (User Story Writing)
> **Practice Success Criteria:** Whole team understands user value, engineers can tell when done, stories are small/independent/testable (INVEST), and focus on *what* rather than implementation trivia.  
> **Facilitator Verification:** **PASS.** All 12 Release 1 stories follow strict INVEST + Gherkin format, trace directly to Proto-Personas & Boris SNAP sheets, and sum cleanly to our 6-week vertical-slice budget.

---

## 3. Outcome-Oriented Roadmap

### Practice Metadata (from [outcome-oriented-roadmap/index.md](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/outcome-oriented-roadmap/index.md))
- **Why:** Align day-to-day delivery around **measurable changes in user & business behavior (Outcomes)** rather than rigid feature lists and fixed dates.
- **Length:** 2+ hours *(Outputs vs. Outcomes → Vision/Strategy → Outcome brainstorming → Outcome Cards → Value vs. Effort 2x2 → Sequenced NOW / NEAR TERM / FUTURE Roadmap)*.

### Product Vision & Strategy
- **Vision:** Make physically grounded planetary climatology fast, transparent, and artistically liberating for every worldbuilder.
- **Strategy:** Win hard-realism worldbuilders (`Maren Chen`) first with an Earth-calibrated, local-first WASM Part VIb workbench (`<$0.02/MAU`), bridge story-first cartographers (`Elena Vance`) via `Guided Express` + Biome Field Cards, and sustain long-term growth via opt-in `Cartographer Pro` GIS/multi-epoch tooling.

### Prioritizing Outcomes (Value vs. Effort 2x2)

```mermaid
quadrantChart
    title Outcome-Oriented Roadmap 2x2 — Value vs. Effort
    x-axis "More Effort / Harder" --> "Less Effort / Easier"
    y-axis "Lower Value" --> "Higher Value"
    quadrant-1 "NOW: High Value, Lower Effort"
    quadrant-2 "NOW (DE-RISK FIRST): High Value, Higher Effort"
    quadrant-3 "FUTURE / DEFER"
    quadrant-4 "NEAR TERM QUICK WINS"
    "OUT-1 Scientific Realism Trust": [0.28, 0.96]
    "OUT-2 <30m Heightmap-to-Export": [0.35, 0.94]
    "OUT-3 Fearless Orbital Iteration": [0.62, 0.88]
    "OUT-4 Zero-Cliff Non-DEM Onboarding": [0.65, 0.80]
    "OUT-5 Durable Authorial Retention": [0.38, 0.86]
    "OUT-6 Organic 1k MAU @ <$0.02": [0.76, 0.82]
    "OUT-7 Pro GIS Sustainability": [0.58, 0.62]
```

### Sequenced Outcome Cards (NOW → NEAR TERM → FUTURE)

| Horizon | ID | Measurable Outcome *(Behavior Change)* | Target Success Metrics | Confidence / Effort | Candidate Outputs (Flexible) | Key Risks / Dependencies |
| :---: | :---: | :--- | :--- | :---: | :--- | :--- |
| **NOW**<br>*(Wks 1–6)* | **OUT-1** | **Part VIb practitioners trust automated spherical climate outputs enough to adopt them as their starting baseline over Clima-Sim.** | • `12/12` Earth 1951–1980 Golden Assertions + land MAE `≤3.5 °C` + `≥75–80%` Köppen-14 match in CI<br>• `≥75%` of blind alpha reviewers rate Earth/Ae `≥4/5` with `<15m` cleanup | **Med / High** | `EXP-T1`, `EXP-1`, `EXP-T2`, Rust→WASM EBM + Stommel/Munk Gyres + 6-Pass Geodesic Precip + Provenance Receipts | `RSK-1` (EBM calibration), `RSK-2` (gyre topologies), `RSK-4` (uncanny valley) |
| **NOW**<br>*(Wks 1–6)* | **OUT-2** | **Worldbuilders take an existing heightmap to a complete, exported 14-zone climate atlas in one short session.** | • Median time-to-export **`<15 min`** (`Express`) / **`<30 min`** (`Studio`)<br>• `≥75%` calibrate 4 elevation tiers cleanly; `≥35–40%` of uploaders download PNG Atlas Pack<br>• `≥60%` inspect `≥1` Provenance Receipt or Biome Field Card | **High / High** | Earth/Ae starters, Elevation-Tier Calibrator, 14-Zone Köppen + Marine Zones, `Express ↔ Studio` shell, PNG Atlas Pack ZIP | `RSK-6` (messy PNGs), `RSK-7` (jargon split) |
| **NOW**<br>*(Wks 1–6)* | **OUT-3** | **Creators actively iterate on orbital tilt, eccentricity, and spin direction instead of accepting their first climate roll.** | • Median **`≥3` planetary parameter iterations** per World Project before first export<br>• P95 Step 4 preview `≤300–500 ms`; Step 7 full bake `≤3–5 s` | **High / Med** | Dual-res reactive DAG, Orbital & Climate-State Dock, 1-click Retrograde Flip, Step 4 Bands preview | `RSK-9` (WASM memory/perf budget) |
| **NEAR TERM**<br>*(Mos 2–4)* | **OUT-4** | **Story-first cartographers arriving without clean DEMs successfully complete their first climate map instead of bouncing at Step 0.** | • Step 0 bounce rate for non-DEM/flat-coastline visitors drops **`<25%`**<br>• `≥30%` of active exporters use `Guided Express` or Quick-Mountain Painter | **High / Med** | Hypsometric color-swatch mapper, Quick-Mountain Ridge Painter, GeoTIFF import | Validated by `EXP-2` heightmap audit |
| **NEAR TERM**<br>*(Mos 2–4)* | **OUT-5** | **Creators return across multiple sessions to refine climates artistically and export intermediate physical layers for downstream worldbuilding.** | • **`≥40%` Week-4 retention** among custom-map creators<br>• `≥65%` apply `≥1` Override Delta (`<20%` land area = polish, not physics repair) with `<10%` drop-off on Stale Override prompts<br>• `≥60%` export `≥2` intermediate layers (currents, winds, upwelling, biogeography) | **Med / High** | Full Step 3/5 vector spline overrides, Scenario Snapshots swipe-compare, 31-Zone toggle (`Ds`/`Dw` linter), Biogeographic Regions, SVG/PSD export, `.wdf` adapter | `RSK-3` (override staleness UX) |
| **NEAR TERM**<br>*(Mos 3–6)* | **OUT-6** | **Organic community word-of-mouth scales active adoption with near-zero marginal infrastructure cost.** | • **`1,000 MAU`** completing full Step 1→7 exports by Month 6<br>• Marginal compute/hosting **`<$0.02/MAU/mo`**<br>• `≥1` organic reference link from major worldbuilding educator | **Med / Low** | Open Earth/Ae validation showcase, shareable `.world.json` links, optional subtle attribution badge | Requires `OUT-1` scientific credibility first |
| **FUTURE**<br>*(Mos 6+)* | **OUT-7** | **Power-user cartographers and indie studios upgrade to `Cartographer Pro` and external GCM/Part VII integrations, making the tool self-sustaining.** | • **`≥5%` free-to-Pro conversion** (`≥250` paid supporters / `>$1k MRR`)<br>• `≥25%` of advanced users utilize external NetCDF GCM imports or multi-epoch packs; `≥4.5/5` free-core community sentiment | **Low / Med** | `Cartographer Pro` 4K/8K GeoTIFF/GeoJSON packs, NetCDF GCM adapter, 12-month animated pulse, Multi-epoch paleoclimate & Part VIc groundwork | Validated via `EXP-3` fake-door WTP test |

### Post-Session Review Cadence *(Step 9 of `outcome-oriented-roadmap/index.md`)*
Review monthly with the balanced team using **Roman Voting** (`Thumbs Up` = Outcome achieved · `Middle` = In progress · `Thumbs Down` = Not started / re-evaluate relevance) against live telemetry and re-slice outputs whenever Lean Experiment learnings shift confidence.

### Exit-Criterion Check (Outcome-Oriented Roadmap)
> **Practice Success Criterion:** *"At the end of this exercise, you will have a roadmap of product organized sequentially in Now, Near Term, and Future Term outcomes."*  
> **Facilitator Verification:** **PASS.** 7 measurable behavior-change outcomes are prioritized on Value vs. Effort and sequenced cleanly across NOW, NEAR TERM, and FUTURE horizons with clear metrics and review cadence.
