# Workshop Phase 4: Domain Modeling — Ubiquitous Language, Event Storming, and Boris & SNAP

> **Preceding Artifacts:** [04_Solution_Framing_Brainstorming_Grooming_Prioritization_and_Risks.md](./04_Solution_Framing_Brainstorming_Grooming_Prioritization_and_Risks.md)  
> **Balanced Team Participants:** `PM`, `PD`, `SME`, `ARCH` | **Facilitator:** Antigravity

---

## 1. Ubiquitous Language Glossary

### Practice Metadata (from [ubiquitous-language/index.md](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/ubiquitous-language/index.md))
- **Why:** Eliminate hidden technical debt caused by drift between climatology/worldbuilding domain vocabulary, UI labels, and codebase identifiers.
- **When:** Framing / Technical Discovery, prior to delivery so the codebase speaks domain language from Day 1.
- **Length:** 60 min *(10 min silent term capture → 30 min definitions → share-out, clustering & synonym convergence)*.

### Canonical Team Glossary (24 Converged Terms)

#### A. Classification & Ecology Terms *(Strict Naming Guardrail)*
| Canonical Term | Code / UI Identifier | Converged Shared Definition & Anti-Confusion Rule |
| :--- | :--- | :--- |
| **Climate Zone (Köppen Zone)** | `KoppenZone` (`Koppen14` / `Koppen31`) | **Prescriptive**, rule-defined region determined strictly by seasonal temperature and precipitation thresholds (default: Part VIb's **14 Reduced Zones**; opt-in: **31 Full Zones**). **NEVER name this `biome` in APIs, schemas, or UI!** |
| **Biome Field Card** | `BiomeFieldCard` | **Descriptive** reference guide summarizing lived-in *Conditions, Ecology, and Society* (flora, staple crops, travel hazards from Part VIb) associated with a Climate Zone—explicitly reminding users that real biomes also depend on soil, hydrology, and evolution. |
| **Biogeographic Region** | `BiogeographicRegion` | Contiguous evolutionary dispersal realm bounded by physical/climatic barriers (oceans, deserts, mountain chains, or the tropical–temperate boundary) where related species fill ecological niches. |
| **Climate Band** | `ClimateBand` | **Temperature-only** Step 4 land classification (`Tropical A ≥18 °C winter`, `Temperate C ≥0 °C winter & ≥10 °C summer` [Hot/Cool at `22 °C`], `Continental D <0 °C winter & ≥10 °C summer` [Humid Cont vs. Subarctic at `±2 mo ≥10 °C`], `Tundra ET 0–10 °C summer`, `Ice Cap EF <0 °C summer`) used as the fast orbital iteration checkpoint. |
| **Marine Thermal Zone** | `MarineThermalZone` | Step 4 oceanic classification: **Coral Reefs** (`≥18 °C` winter shallow water, inhibited by winter upwelling), **Permanent Sea Ice** (`<-2 °C` summer; blocks surface currents), and **Seasonal Sea Ice** (`<-2 °C` winter). |
| **Steppe Transition Rim** | `SteppeRim` | Mandatory semi-arid buffer (`Bsh`/`Bsk`) between deserts (`Bwh`/`Bwk`) and non-arid land climates (not required at coasts): `100–300 km` wide in tropics, `2×` wider at higher latitudes, thinning dynamically on steep slopes, filling small arid pockets. |

#### B. Planetary, Terrain & Thermal Terms
| Canonical Term | Code / UI Identifier | Converged Shared Definition & Anti-Confusion Rule |
| :--- | :--- | :--- |
| **Absolute Elevation** | `elevationMeters` / `ElevationTier` | Height above sea level (`m`). Governs lapse-rate cooling (`4.46 °C/km`), Part VIb's 4 tiers (`0–1`, `1–2`, `2–4`, `>4 km`), and `>4 km` dry/cold plateaus (`<10 °C`). *Distinct from Local Relief.* |
| **Local Relief** | `localReliefMeters` | Height of a ridge/range **above surrounding terrain** along wind paths. Governs orographic rain (`≥1,000 m`), rainshadows and lee cyclogenesis (`≥2,000 m`), windward rain peak (`1–1.5 km`), and steppe-rim thinning. |
| **Argument of Obliquity** | `argOfObliquityDeg` | Orbital orientation of axial tilt relative to periapsis (Worldbuilding Pasta convention). Distinct from **Perihelion Date** (which is **`180°` offset** in an idealized 360-day year with northern winter solstice on Jan 1). |
| **Ice-Albedo Equilibrium** | `IceAlbedoEquilibrium` | Converged Step 2 thermal state where every land cell `<0 °C` summer has Permanent Ice albedo, no `>0 °C` cell has Permanent Ice, and no `<10 °C` cell has Dense Forest. Crossing `~40°` latitude triggers a **Snowball Threshold Warning**. |
| **Earthlike Regime Guardrail** | `RegimeGuardrail` | Validated parameter envelope for Part VIb's 3-cell model (Earthlike rotation rate, obliquity `≤40°`, eccentricity `≤0.2`). Exceeding raises a non-blocking **Out-of-Regime Warning**. |
| **Retrograde Spin Transform** | `SpinDirection` (`PROGRADE` / `RETROGRADE`) | Exact symmetry transform for westward-spinning planets: invert Coriolis sign (equivalently flip map horizontally/`180°` through Steps 1–7 and invert on export). |

#### C. Ocean, Atmosphere & Precipitation Terms
| Canonical Term | Code / UI Identifier | Converged Shared Definition & Anti-Confusion Rule |
| :--- | :--- | :--- |
| **Streamfunction Basin & Ocean Gyre** | `OceanBasin` / `PsiField` | Connected open-ocean domain (filtering out isolated inland seas & minor bays, which *inherit* adjacent current sign) over which the Stommel/Munk wind-driven streamfunction ($\psi$) yields CW NH / CCW SH gyres, warm western boundary currents (`40–50°` detachment), eastern warm/cold splits, and `80°` polar easterlies. |
| **Thermal Equator vs. ITCZ** | `ThermalEquator` / `ItczSpline` | **Thermal Equator** is the raw longitude-by-longitude seasonal temperature maximum (jagged over mountains). **ITCZ** is the smoothed seasonal trade-wind convergence band driving monsoon reversals and `±15°` convective rainfall. |
| **Subtropical High vs. Winter Continental High** | `PressureHigh` (`OCEANIC` / `CONTINENTAL`) | **Subtropical High:** Semi-permanent high offshore of cold equatorward gyre legs (`~25°` winter / `~35°` summer). **Winter Continental High:** Seasonal high over large landmasses (merged across cold gaps) `5–10 °C` cooler than oceans at the same latitude, shifted toward cold plateaus. Spiraled outflow forms CW NH / CCW SH **Anticyclones**. |
| **Mid-Latitude Front vs. Polar Front** | `MidLatFront` / `PolarFrontZone` | **Mid-Latitude Front:** Slanted convergence boundary between neighboring anticyclones (upgrades `wet → very wet`). **Polar Front:** Mobile wavy high-latitude storm zone (`40°` summer / `30°` winter) spreading `wet` only (`2k` downwind / `1k` upwind / `1.5k` crosswind). |
| **Ekman Coastal Upwelling** | `UpwellingZone` | Offshore-deflected surface water where winds blow parallel to shore with **land to the left in NH / right in SH**, drawing cold nutrient-rich deep water up (summer fisheries boost, fog, winter coral inhibition). |
| **Orographic Lift vs. Lee Cyclogenesis** | `PrecipSourceMask` bits | **Orographic Lift:** Moist air ascending `≥1,000 m` relief rains upwind (`≤3,000 km` from sea) and creates a dry lee rainshadow. **Lee Cyclogenesis:** Winds crossing `≥2,000 m` relief with an ocean `≤200 km` downwind induce a lee cyclone pulling oceanic moisture onto lee slopes. |
| **Additive Precipitation Tier & Geodesic Fetch** | `PrecipTier` (`DRY`/`WET`/`VERY_WET`) & `FetchDistanceKm` | 3-tier seasonal moisture state built across Step 6's 6 ordered passes using true great-circle **Geodesic Fetch** along wind vectors and tracked per cell via `PrecipSourceMask`. |

#### D. Architecture, Workspace & UX Terms
| Canonical Term | Code / UI Identifier | Converged Shared Definition & Anti-Confusion Rule |
| :--- | :--- | :--- |
| **Spherical Mesh & Cell** | `SphericalMesh` / `CellId` | Equal-area icosahedral (Goldberg) or HEALPix sphere partition (Level 4 `~2.5k` preview / Level 6 `~41k` bake) with zero pole distortion and native `±180°` wrapping. |
| **World Project vs. Scenario Snapshot** | `WorldProject` / `ScenarioSnapshot` | **World Project** holds calibrated base Topography + metadata. **Scenario Snapshot** is a lightweight named orbital + Override Stack branch inside a Project for A/B comparison (e.g., *Ae 15°* vs. *25°*). |
| **Authorial Override (Override Delta) vs. Stale Override** | `OverrideDelta` / `StaleOverride` | Non-destructive stage-tagged user edit (mask patch or draggable control point/spline) stored separately from computed physics and erasable via **Reset-to-Physics**. Marked **Stale** (quarantined with hatched highlight & non-blocking banner, never silently deleted) if an upstream change violates its `validityPredicate`. |
| **Causal Receipt (Climate Provenance Record)** | `CellProvenance` | O(1) per-cell audit combining seasonal temperatures, current delta, wind bearing, geodesic fetch, `PrecipSourceMask`, Köppen rule match, and active overrides. |
| **Workspace Mode (`Guided Express` vs. `Full Studio`)** | `WorkspaceMode` | Progressive-disclosure shell over the exact same 7-step DAG: **Guided Express** (Elena's 3-step preset + Field Card flow) vs. **Full Studio** (Maren's 7-step glass-box Layer Stack + Override tools + 31-zone toggle). |

### Exit-Criterion Check
> **Practice Success Criterion:** *"Success happens when you've identified a starting list of common terms and given a definition to each. Congratulations—you've created a Ubiquitous Language glossary!"*  
> **Facilitator Verification:** **PASS.** 24 domain, climatological, UX, and engineering terms converged across all 4 disciplines with explicit anti-drift rules.

---

## 2. Event Storming

### Practice Metadata (from [event-storming/index.md](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/event-storming/index.md))
- **Why:** Map the full automated Part VIb workflow in past-tense domain events, surface parallel seasonal lanes, iterative convergence loops, external systems, and red trouble spots, and discover clean Bounded Contexts.
- **Length:** 1–2 hours *(storm orange domain events → enforce left-to-right timeline → mark red trouble spots, external systems, parallel lanes & UI touchpoints → draw Bounded Contexts)*.

### Domain Event Flow, Parallel Lanes & Bounded Contexts

```mermaid
flowchart LR
    EXT_IN["External: GPlates / Wilbur / Paint.NET\n(2:1 PNG / GeoTIFF)"]
    EXT_TH["External: Clima-Sim .wdf /\nGCM NetCDF (Phase 2)"]
    EXT_OUT["External: GPlates / QGIS /\nWonderdraft / Paint.NET"]

    subgraph BC1["1. TopologyContext (PlanetTerrain)"]
        E1["HeightmapUploaded /\nStarterWorldLoaded"] --> E2["TopographyCalibrated &\nSphericalMeshSampled"]
        E2 --> E3["ElevationAndLocalReliefDerived"]
        TS4["🔥 TS-4: 8-bit DEM noise /\nFlat coastline upload"]
        TS4 -.-> E3
    end

    subgraph BC2["2. ThermalContext (ThermalSimulation)"]
        E4["InitialAlbedoSketched (Step 1)"] --> E5["OrbitalParamsConfigured &\nPerihelionOffsetCalculated"]
        E5 --> E6["EbmTemperatureSimulated (Step 2)"]
        E6 -->|"↻ Ice/Forest Mismatch"| E4
        E6 --> E7["IceAlbedoEquilibriumConverged\n(★ PIVOTAL)"]
        TS1["🔥 TS-1: Oscillation /\nSnowball >40 deg / Bias drift"]
        TS1 -.-> E6
    end

    subgraph BC3["3. OceanContext (OceanCirculation)"]
        E8["OceanBasinsAndInlandSeasClassified"] --> E9["BarotropicGyresSolved (Step 3)"]
        E9 --> E10["CoastalAndPlateauTempsAdjusted"]
        E9 --> E10M["MarineThermalZonesMasked\n(Coral >=18C, Sea Ice <-2C)"]
        TS2["🔥 TS-2: Narrow straits /\nAlien basin topologies"]
        TS2 -.-> E9
    end

    subgraph BC4["4. AtmosphereContext (SeasonalAtmosphere)"]
        E11["ClimateBandsClassified (Step 4)\n(★ PIVOTAL GATE)"]
        E11 -->|"|| Summer Track"| E12N["Jul: ITCZ, Highs, Winds,\nFronts & Upwelling Solved"]
        E11 -->|"|| Winter Track"| E12S["Jan2: ITCZ, Highs, Winds,\nFronts & Upwelling Solved"]
        TS5["🔥 TS-5: Fuzzy continental highs /\nMobile Ferrel fronts"]
        TS5 -.-> E12N
    end

    subgraph BC5["5. HydrologyContext (SeasonalPrecipitation)"]
        E13N["Jul: 6-Pass Geodesic\nPrecip Advected (Step 6)"]
        E13S["Jan2: 6-Pass Geodesic\nPrecip Advected (Step 6)"]
        TS6["🔥 TS-6: ITCZ eating 20 deg\nW-coast deserts / Visual soup"]
        TS6 -.-> E13N
    end

    subgraph BC6["6. ClimateContext (ClimateClassification)"]
        E14["Koppen14ZonesClassified &\nSteppeRimsGenerated (Step 7)\n(★ PIVOTAL)"]
        E14 --> E15["Step7ContinuityAnd31OptInApplied"]
        E15 --> E16["CellProvenanceAndLoreServed &\nBiogeographicBarriersSuggested"]
    end

    subgraph BC7["7. WorkspaceContext (WorldProject / DAG)"]
        E17["AuthorialOverrideApplied"] --> E18["AffectedDagSubgraphRebaked"]
        E18 --> E19["ScenarioSnapshotCompared"]
        E19 --> E20["CartographyAtlasExported\n(★ PIVOTAL)"]
        TS3["🔥 TS-3: Stale override conflict\non upstream orbital/terrain edit"]
        TS3 -.-> E18
    end

    EXT_IN --> E1
    E3 --> E4
    EXT_TH -.->|"Adapter Seam"| E7
    E7 --> E8
    E10 --> E11
    E10M --> E14
    E12N --> E13N
    E12S --> E13S
    E13N --> E14
    E13S --> E14
    E16 --> E17
    E11 -.->|"↻ Step 4 Orbit Pivot"| E5
    E20 --> EXT_OUT
```

### Exit-Criterion Check (Event Storming)
> **Practice Success Criteria:** Identified bounded contexts and aligned domains (`PASS` — 7 crisp contexts), mapped 1:1 to business subdomains (`PASS`), and manifested each as a service/module candidate in target architecture (`PASS`).

---

## 3. Boris Choreography & 6-Category SNAP Sheets

### Practice Metadata (from [boris/index.md](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/boris/index.md))
- **Why:** Model relationships, sync vs. async messaging ("lean events, rich APIs"), queues, external systems, and UI surfaces across our 7 Bounded Contexts, and document APIs, Data, Pub/Sub, External Systems/UI, Stories, and Risks via SNAP.
- **Length:** 90 min.

### Boris Target Architecture Diagram *(Local-First Browser Main Thread + Rust/WASM Web Worker Pool)*

*Legend: Solid arrow `──►` = **Synchronous** API/Buffer Lookup | Dashed arrow `-.->` = **Asynchronous** Lean Event (`{ projectId, runId, stage, artifactHash, meshLevel }`) via Worker Bus*

```mermaid
flowchart TB
    UI["UI Shell: Synced 3D Globe & 2D Wrap Canvas\n(Guided Express ↔ Full Studio + Override Tools)"]
    BUS(("Async DAG Event Bus &\nWeb Worker Pool Queue\n[dag.stage.requested]"))
    STORE[("Content-Addressed ArtifactStore\n(SharedArrayBuffer + IndexedDB)")]

    WS["7. WorkspaceContext\n(DAG Scheduler, Override Ledger,\nSnapshots, Exporters)"]
    TOP["1. TopologyContext\n(SphericalMesh, DEM, Relief)"]
    THM["2. ThermalContext\n(2D EBM, Ice-Albedo, .wdf/NetCDF)"]
    OCN["3. OceanContext\n(Stommel/Munk Gyres, Marine)"]
    ATM["4. AtmosphereContext\n(ITCZ, Highs, Winds, Upwelling)"]
    HYD["5. HydrologyContext\n(6-Pass Geodesic Advection)"]
    CLM["6. ClimateContext\n(Bands, Koppen-14/31, Provenance)"]

    UI -->|"Sync: submitParams / paintOverride /\nqueryProvenance / exportBundle"| WS
    WS -.->|"Async: ui.stage.updated /\nui.override.conflict / thermal.warned"| UI
    UI -->|"Sync: pull GPU textures & vectors"| STORE

    WS -.->|"Async: dag.stage.requested\n(Level 4 preview -> Level 6 bake)"| BUS
    BUS -.-> TOP & THM & OCN & ATM & HYD & CLM

    TOP -.->|"Async: terrain.baked"| WS
    THM -.->|"Async: thermal.converged / warned"| WS
    OCN -.->|"Async: ocean.solved"| WS
    ATM -.->|"Async: winds.solved (Jul || Jan2)"| WS
    HYD -.->|"Async: precip.advected (Jul || Jan2)"| WS
    CLM -.->|"Async: climate.classified"| WS

    TOP & THM & OCN & ATM & HYD & CLM <-->|"Sync: read/write immutable\nStageArtifact typed arrays"| STORE
```

#### Unhappy Path Choreography Rules
1. **Rapid Slider Scrub (Superseding):** Updating obliquity/insolation increments `runId`; `WorkspaceContext` sends cooperative `AbortSignal` to in-flight workers and drops stale `runId` messages cleanly (`<500 ms` Level-4 preview, `<3–5 s` Level-6 bake).
2. **EBM Warning / Snowball Collapse:** `ThermalContext` emits `thermal.converged.with_warning` (`SNOWBALL_THRESHOLD | SLOW_CONVERGENCE`) while still publishing the computed field so UI renders the state with an actionable warning pill (never a blank screen).
3. **Stale Override Conflict:** When an upstream hash shifts (e.g., new coastline or `15°→25°` tilt), `WorkspaceContext` validates downstream `OverrideDelta.validityPredicate` synchronously, quarantines invalid deltas (never silent deletion), and emits `ui.override.conflict` for non-blocking inline resolution (*Keep / Review / Re-bake*).

---

### Complete 6-Category SNAP Sheets (All 7 Bounded Contexts)

#### SNAP 1: `TopologyContext` *(Planetary Topology & Spherical Mesh)*
| SNAP Category | Details |
| :--- | :--- |
| **APIs** | `ingestDem(file, scaleCfg) → artifactHash`, `loadStarterWorld(earth \| teacupAe)`, `getMesh(level)`, `getElevationAndRelief(hash)`, `measureGeodesicKm(cellA, cellB)`, `toggleRetrogradeSpin(hash)` |
| **Data** | Equal-area icosahedral/HEALPix adjacency tables (L4 `~2.5k` / L6 `~41k` cells); per-cell `Float32Array` elevation (`m`), multi-scale local relief (`m`), slope gradient, coastline tangent/normal, land/sea bitmask. |
| **Pub/Sub** | **Sub:** `dag.stage.requested[TOPOLOGY]` · **Pub:** `terrain.baked`, `terrain.validation_warned` (flat coastline / 8-bit stair-step noise). |
| **External Systems / UI** | **External:** GPlates ("Rectangular" PNG/GeoTIFF), Wilbur, World Machine, Azgaar, Paint.NET. **UI:** Starter World Picker, Heightmap & Elevation-Tier Calibrator (sea-level slider, 4-band color/grayscale mapper, quick fix-up brush), Geodesic Ruler. |
| **Stories** | Load Earth/Teacup Ae starter; drop 2:1 PNG/GeoTIFF & calibrate 4 elevation tiers; auto-extract `1 / 2 / 4 km` relief barriers; measure spherical km; flip retrograde spin. |
| **Risks** | Messy stylized fantasy PNGs lacking real DEM elevation (`RSK-6`); noisy 8-bit heightmaps creating spurious `1 km` rainshadow cliffs (`RSK-8`); `±180°` / `±90°` resampling seams. |

#### SNAP 2: `ThermalContext` *(Orbital & Energy Balance Simulation)*
| SNAP Category | Details |
| :--- | :--- |
| **APIs** | `runEbm(terrainHash, orbitalCfg, overrides)`, `importExternalThermal(wdf \| netcdf)`, `getMonthlyTemps(hash, month)`, `getAnnualTempCurve(hash, cellId)` |
| **Data** | `OrbitalConfig` (obliquity, eccentricity, `argOfObliquityDeg`, semimajor axis AU, greenhouse preset: *1951–1980 / LGM −5 °C / Cretaceous +9.5 °C*), `12×` monthly sea-level & actual surface temp arrays (`4.46 °C/km` lapse rate), converged 4-class albedo & ice mask. |
| **Pub/Sub** | **Sub:** `dag.stage.requested[THERMAL]` · **Pub:** `thermal.converged`, `thermal.converged.with_warning` (`SNOWBALL_THRESHOLD`, `OUT_OF_REGIME`, `SLOW_CONVERGENCE`). |
| **External Systems / UI** | **External:** Clima-Sim `.wdf` import/export (Phase 2), GCM NetCDF adapter (PlaSim/ExoPlaSim/ROCKE-3D, Phase 2). **UI:** Orbital & Climate-State Control Dock (visual perihelion dial—zero 360-day math), Albedo-Ice Convergence Badge & Diff Scrubber, 12-Month Curve Sparkline. |
| **Stories** | Configure orbital params with Earthlike guardrails; auto-converge `<0 °C` ice & `<10 °C` forest albedo; detect true peak summer/winter + `±2 mo` on eccentric orbits; import `.wdf`/NetCDF. |
| **Risks** | Ice-albedo oscillation or snowball bifurcation (`RSK-1`); Earth 1951–1980 calibration drift (`>3.5 °C` MAE); out-of-regime exotic orbital settings (`RSK-10`). |

#### SNAP 3: `OceanContext` *(Oceanic Gyres, Currents & Coastal Thermal Transport)*
| SNAP Category | Details |
| :--- | :--- |
| **APIs** | `solveOcean(terrainHash, thermalHash, overrides)`, `getCurrentField(hash)`, `getAdjustedMonthlyTemps(hash)`, `getMarineZones(hash)` |
| **Data** | Connected `OceanBasin` IDs (filtering minor bays/inland seas to inherit adjacent ocean sign), Stommel/Munk barotropic streamfunction `Float32Array` ($\psi$), current velocity & thermal class (`WARM \| COLD \| NEUTRAL`), Earth-residual-calibrated coastal thermal delta field, `>4 km` plateau `<10 °C` cap, Coral Reef (`≥18 °C`) & Permanent/Seasonal Sea Ice (`<-2 °C`) masks. |
| **Pub/Sub** | **Sub:** `dag.stage.requested[OCEAN]` · **Pub:** `ocean.solved`, `ocean.basin_warning`. |
| **External Systems / UI** | **UI:** Current Streamlines overlay, Current Warm/Cold Flip & Spline Override handles (R2), Marine Thermal Zones overlay (Coral & Sea Ice). |
| **Stories** | Solve wind-driven gyres over arbitrary ocean + sea-ice masks; apply calibrated coastal & high-plateau thermal adjustments; derive coral & sea-ice layers; override strait/current sign. |
| **Risks** | Alien continental topologies (archipelagos, narrow straits, polar landbridges) breaking gyre formation (`RSK-2`); double-counting EBM vs. Step 3 coastal anomalies (`RSK-1`). |

#### SNAP 4: `AtmosphereContext` *(Seasonal Circulation, Winds, Fronts & Upwelling)*
| SNAP Category | Details |
| :--- | :--- |
| **APIs** | `solveAtmosphere(terrainHash, oceanHash, season, overrides)`, `getItczSpline(hash, season)`, `getPressureHighs(hash, season)`, `getWindField(hash, season)`, `getFronts(hash, season)`, `getUpwellingMask(hash, season)` |
| **Data** | Seasonal `ThermalEquator` & smoothed `ItczSpline`, oceanic subtropical highs (`25°` winter / `35°` summer) & winter continental highs (`5–10 °C` colder than sea), per-cell 2D tangent wind vectors (NH CW / SH CCW anticyclones, Coriolis-reversing cross-equator trades, mountain corralling), slanted mid-lat fronts, seasonal Ekman coastal upwelling intensity. |
| **Pub/Sub** | **Sub:** `dag.stage.requested[ATMOSPHERE:SUMMER\|WINTER]` (parallel) · **Pub:** `winds.solved`. |
| **External Systems / UI** | **UI:** Season Switcher Pill (*July / January / Annual*), Prevailing Wind Arrow/Streamline Overlay, Draggable ITCZ & High-Pressure Handles, Coastal Upwelling (Fisheries/Fog/Coral-Inhibition) overlay. |
| **Stories** | Smooth ITCZ from thermal equator; place oceanic & winter continental highs; synthesize seasonal winds & slanted fronts; identify seasonal upwelling coasts; drag high/ITCZ anchors. |
| **Risks** | Discontinuous wind curl across fronts or cross-equatorial Coriolis sign flips; fuzzy continental-high merging on complex archipelagos (`TS-5`). |

#### SNAP 5: `HydrologyContext` *(6-Pass Spherical Geodesic Moisture Advection)*
| SNAP Category | Details |
| :--- | :--- |
| **APIs** | `advectPrecip(terrainHash, oceanHash, atmoHash, season, overrides)`, `getPrecipTiers(hash, season)`, `getPassMask(hash, season, passId)`, `getSourceBitmask(hash, season, cellId)` |
| **Data** | Per-cell, per-season `PrecipTier` (`DRY \| WET \| VERY_WET`), `FetchDistanceKm`, 6 individual pass masks (`Warm Currents`, `ITCZ ±15°`, `Mid-Lat Fronts`, `Orographic ≥1 km`, `Lee Cyclogenesis ≥2 km & ≤200 km coast`, `Polar Front 40°/30°`), and `PrecipSourceMask` bitfield. |
| **Pub/Sub** | **Sub:** `dag.stage.requested[HYDROLOGY:SUMMER\|WINTER]` (parallel) · **Pub:** `precip.advected`. |
| **External Systems / UI** | **UI:** Step 6 6-Pass Toggle Inspector, Moisture-Reach (`2k/3k km`) & Rainshadow Debug Halos, Precipitation Override Brush (`+1 / -1` tier). |
| **Stories** | Advect all 6 Part VIb moisture passes natively on the sphere; inspect individual pass contributions; paint non-destructive wet/dry overrides. |
| **Risks** | ITCZ overshooting `20°` west-coast deserts (`TS-6`); over-drying deep continental interiors; boundary speckle across discrete tiers. |

#### SNAP 6: `ClimateContext` *(Climate Bands, Köppen-14/31, Provenance & Lore)*
| SNAP Category | Details |
| :--- | :--- |
| **APIs** | `classifyBands(oceanHash)`, `classifyKoppen(oceanHash, hydroJul, hydroJan, mode, overrides)`, `getCellProvenance(hash, cellId)`, `getBiomeFieldCard(koppenCode)`, `suggestBiogeographicRegions(koppenHash, terrainHash)` |
| **Data** | Per-cell `ClimateBand` (Step 4), `Koppen14` & `Koppen31` enum arrays, slope-thinned geodesic `SteppeRim` mask (`100–300 km` tropics / `2×` high-lat), static Part VIb *Conditions / Ecology / Society* Field Card catalog, Biogeographic Region barrier graph. |
| **Pub/Sub** | **Sub:** `dag.stage.requested[CLIMATE]` · **Pub:** `climate.bands_ready` (fast Step 4 gate), `climate.classified`. |
| **External Systems / UI** | **UI:** 14-Zone / 31-Zone Legend & Toggle (with `Ds`/`Dw` plausibility badges), Click-to-Inspect **Provenance Receipt Popover**, **Biome Field Card Drawer**, Step 7 Polish Brush & Biogeographic Region Overlay. |
| **Stories** | Render Step 4 Bands immediately at `<500 ms`; classify 14 (and opt-in 31) Köppen zones with continuous `Af→Am→Aw→B` smoothing; inspect any cell's causal receipt & lore; sketch biogeographic regions. |
| **Risks** | Edge-case rule collisions (equatorial alpine `ET` inside `C`-band, `As/Aw` split, implausible 31-zone `Ds`/`Dw` patches); conflating prescriptive climate zones with descriptive biomes. |

#### SNAP 7: `WorkspaceContext` *(Reactive DAG, Overrides, Snapshots & Interop)*
| SNAP Category | Details |
| :--- | :--- |
| **APIs** | `updateParams(patch)`, `applyOverride(stage, delta)`, `eraseOverrideToPhysics(stage, region)`, `resolveStaleOverride(deltaId, action)`, `saveSnapshot(label)`, `compareSnapshots(a, b)`, `exportAtlasBundle(format, layers)` |
| **Data** | Content-addressed DAG graph & `ArtifactStore` (memory + IndexedDB auto-save), ordered stage-tagged `OverrideDelta[]` ledger, `ScenarioSnapshot[]` with biome-% stats, portable `.world.json` project schema. |
| **Pub/Sub** | **Pub:** `dag.stage.requested`, `ui.stage.updated`, `ui.override.conflict`, `project.autosaved` · **Sub:** all 6 domain completion/warning events. |
| **External Systems / UI** | **External:** IndexedDB / File System Access API; PNG/GeoTIFF/SVG/JSON handoff to GPlates, QGIS, Paint.NET, Photoshop, Wonderdraft. **UI:** Synced 3D Globe ↔ Infinite-Wrap 2D Canvas, `Guided Express ↔ Full Studio` Mode Switch, 7-Step Pipeline Rail, Snapshot Swipe-Compare Drawer, Stale Override Banner, Multi-Layer Export Modal. |
| **Stories** | Auto-save locally with zero data loss; run incremental dual-res DAG (`<500 ms` L4 / `<3–5 s` L6); preserve/flag overrides on re-run; A/B compare orbital snapshots; export layered 2:1 cartography packs. |
| **Risks** | Browser/WASM memory pressure on multi-snapshot 41k-cell projects (`RSK-9`); override merge conflict fatigue (`RSK-3`); progressive-disclosure balance between Maren & Elena (`RSK-7`). |

*(Enabling CI Subsystem — `EarthBenchmarkHarness`: Headless CLI runner executing `TopologyContext → ClimateContext` against Earth ETOPO 1951–1980 + Teacup Ae on every PR, enforcing `<3.5 °C` land MAE, 12 Golden Earth Köppen Assertions, and the 6-world topological stress suite.)*

### Exit-Criterion Check (Boris & SNAP)
> **Practice Success Criterion:** *"At the end of a Boris exercise, Services, APIs, Data and Event Choreography and a backlog of work starts becoming obvious... Each SNAP consists of documentation about six categories: APIs, Data, External Systems/UI, Pub/Sub, Stories and Risks."*  
> **Facilitator Verification:** **PASS.** All 7 Bounded Contexts have clear sync/async Boris choreography (happy + unhappy paths) and complete 6-category SNAP sheets.
