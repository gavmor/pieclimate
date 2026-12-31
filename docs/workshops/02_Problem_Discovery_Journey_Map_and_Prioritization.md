# Workshop Phase 2: Problem Discovery — Journey Map & Problem Prioritization

> **Preceding Artifacts:** [01_Kickoff_Goals_Assumptions_and_Personas.md](./01_Kickoff_Goals_Assumptions_and_Personas.md)  
> **Primary Persona Mapped:** **Maren Chen** (*The Hard-Realism Worldbuilder*) — with **Elena Vance** (*The Story-First Cartographer*) mapped as abandonment touchpoints  
> **Balanced Team Participants:** `PM`, `PD`, `SME`, `ARCH` | **Facilitator:** Antigravity

---

## 1. As-Is Customer Journey Map (Manual Part VIb Workflow)

### Practice Metadata (from [journey-map/index.md](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/journey-map/index.md))
- **Why:** Arrange current user behaviors, tools, emotions, and pain points into chronological order to reveal high-leverage opportunities for intervention before framing solutions.
- **When:** Discovery (as-is state), preceding Problem Prioritization and Solution Framing.
- **Length:** 60 min *(10 min solo timelines across 4 roles → share-out → dot-voting → consolidation into 1 unified 9-step timeline → emotion curve & pain points → HMW generation)*.

### Consolidated End-to-End Timeline *(Total As-Is Effort: ~18–35 hours across 2–5 weekends)*

| Stage | Timeline Step & Est. Duration | Doing & Tools Used | Emotion (-5..+5) | Core Pain Points & Secondary Persona Touchpoints |
| :-: | :--- | :--- | :-: | :--- |
| **1** | **Prep Map & Orbital Math**<br>*(0.5–1.5 hrs)* | Exports 2:1 "Rectangular" topography from **GPlates**; picks obliquity, eccentricity, arg. of obliquity in *Irradiance Fast Rot* **Spreadsheet**; converts arg. of obliquity (`+180°`, `÷30`) into Clima-Sim's 360-day Jan-1 solstice perihelion date; flips map 180° if retrograde. | **+2** *(Energized)* | Error-prone calendar/offset conversion; GPlates margins/seam quirks; immediate 4-app desk setup with zero visual feedback on orbital seasonality. |
| **2** | **Step 1: Basic Albedo Sketch**<br>*(1.5–2.5 hrs)* | Hand-paints Ice Caps (`1 km ≈ 8°` lat, `40°` snowball warning), Deserts (`15–30°`, `1–3k km` inland, `1–2 km` rainshadows), Dense Forests (`±10°` eq, `45–60°` west coasts) in **Paint.NET/GIMP**, alt-tabbing to **GPlates** globe ruler. | **+1** *(Wary)* | Catch-22 cognitive friction ("guessing deserts to compute climate"); equirectangular pole stretching forces constant GPlates switching. |
| **3** | **Step 2a: Clima-Sim Terrain Transcription**<br>*(2–4 hrs)* | Resizes map to `720×420` `.bmp`/`.jpg`; overlays 1,296-cell grid in **Paint.NET** for 4 surface types + 4 elevation tiers; clicks cells manually in Windows-only **Clima-Sim demo** (or hacks **Ostimeus's `.wdf` Google Sheet**). | **-5** *(Nadir: Dread / Rage)* | **Peak Drop-Off:** Crash-on-cursor-drag; free demo cannot save terrain; Windows-only; coarse grid swallows small islands/ranges; misclicked elevations require repainting surface type. **🚩 Elena Vance abandons here (#1).** |
| **4** | **Step 2b: Temp Run, Ice-Albedo Loop & `lastmap.bmp` Export**<br>*(3–6 hrs)* | Runs Full Mode (`-4.46 °C/km` surface temp, High isotherm quality); manually iterates grid until summer `<0 °C` = ice and `<10 °C` = no forest; exports & renames auto-overwritten `lastmap.bmp` 4–6× (July, Jan(2), ±2 mo); crops 1px bottom garbage row, resizes to 2:1, hand-fills isotherm edge/pole gaps. | **-4** *(Exhausted / Mechanical)* | Tedious manual convergence loop; pure file-renaming toil; broken isotherms that stop short of edges and fail to wrap across `±180°` / `±90°`. |
| **5** | **Step 3: Ocean Currents & Mountain Temp Warping**<br>*(2–4 hrs)* | Draws equatorial countercurrents, equatorial currents, poleward western boundary currents, `40–50°` detachment, eastern cold/warm splits, `80°` polar easterlies & gyres. Manually warps isotherms (`+15 °C` west / `−10 °C` east peak at `50–70°`) and sharpens `>4 km` plateaus (`<10 °C`). | **-1** *(Mentally Strained)* | No numeric grid remains—warping 4+ flat isotherm PNGs consistently by eye is error-prone; ambiguous rules around straits, archipelagos, and inland seas. |
| **6** | **Step 4: Climate Bands & "Commit or Restart?" Gate**<br>*(1.5–3 hrs)* | Traces seasonal thermal equators; stacks `18 °C / 0 °C / 22 °C / 10 °C / ±2 mo` land bands + marine coral (`≥18 °C` winter) & sea ice (`<-2 °C`). Decides whether continents look habitable or need new orbital settings. | **-2** *(Sunk-Cost Dread)* | **The Sunk-Cost Cliff:** Discovering a continent turned solid tundra (just as *Teacup Ae* did at 15° tilt!) means changing obliquity/insolation and throwing away 8–14 hours of Step 2–4 work. |
| **7** | **Step 5: ITCZ, Highs, Winds & Upwelling**<br>*(2.5–5 hrs)* | Smooths thermal equator → seasonal ITCZ; places oceanic highs (`25°` winter / `35°` summer) & winter continental highs (`5–10 °C` cooler than sea); spirals NH CW / SH CCW anticyclones; curves cross-equator Coriolis-reversing trades; draws slanted fronts & Ekman upwelling. | **-2** *(Uncertain / Overwhelmed)* | High cognitive load & self-doubt across coupled seasonal rules with zero sanity checking; dumb raster brushstrokes. **🚩 Elena Vance abandons here (#2).** |
| **8** | **Step 6: 6-Layer Additive Precipitation**<br>*(4–8 hrs)* | Stacks `Dry → Wet → Very Wet` across 2 seasons × 6 passes: (1) Warm Currents (`2,000 km`, `1,000 m` relief), (2) ITCZ `±15°`, (3) shifting Fronts, (4) Orographic (`≥1 km`, `≤3,000 km`), (5) Lee Cyclogenesis (`≥2 km`, sea `≤200 km`), (6) Polar Front (`40°`/`30°`; `2k/1k/1.5k km`)—repeatedly checking **GPlates** globe ruler. | **-4** *(Visual Soup / Fatigue)* | Highest time sink & working-memory overload (12+ semi-transparent layers); worst equirectangular distance-distortion trap in the entire guide. |
| **9** | **Step 7: Köppen Zones, Polish & Biogeography**<br>*(2.5–5 hrs)* | Intersects bands × seasonal rain into 14 (or 31) Köppen zones; paints `100–300 km` (`2×` high-lat, thin on steep slopes) steppe strips; enforces `Af→Am→Aw→B` continuity; patches ITCZ, `20°` west-coast deserts & high-lat distortion; sketches Biogeographic Regions. | **+3** *(Proud—yet Trapped)* | Tedious manual boolean intersection; output is "frozen in amber"—any future tectonic/story edit breaks climate consistency; zero cell-level provenance. |

### Maren Chen's Emotional Arc Across the Manual Workflow

```mermaid
xychart-beta
    title "As-Is Emotional Journey — Maren Chen (Manual Part VIb)"
    x-axis ["1.Prep", "2.Sketch", "3.ClimaSim", "4.Export", "5.Currents", "6.Bands", "7.Winds", "8.Precip", "9.Koppen"]
    y-axis "Emotion Score (-5 Miserable to +5 Thrilled)" -5 --> 5
    line [2, 1, -5, -4, -1, -2, -2, -4, 3]
```

### Synthesized "How Might We...?" (HMW) Opportunities
1. **HMW-1 (Eliminate Clima-Sim Bottleneck):** *How might we turn a 2:1 equirectangular heightmap + orbital controls directly into crash-proof, ice-albedo-converged, current- and elevation-corrected seasonal temperatures—eliminating 1,296-cell transcription and `lastmap.bmp` toil?*
2. **HMW-2 (Automate & Demystify Circulation & 6-Pass Precipitation):** *How might we automatically compute coupled ocean currents, seasonal ITCZ/highs/winds/upwelling, and 6-layer moisture advection as inspectable, glass-box layers so Maren gains confidence and Elena isn't drowned in meteorology jargon?*
3. **HMW-3 (Turn the Sunk-Cost Cliff into Live Iteration):** *How might we make orbital, climate-state, spin-flip, and topographic edits re-evaluate Steps 2–7 in seconds so Step 4 becomes a joyful planetary sandbox?*
4. **HMW-4 (Erase Projection Distortion Forever):** *How might we run all distances, relief barriers, polar wraps, and steppe buffers natively on spherical geometry so creators never alt-tab to GPlates's ruler tool again?*
5. **HMW-5 (Unite Automation with Non-Destructive Authorial Control):** *How might we let creators hand-override intermediate layers (currents, ITCZ, highs, precipitation, Köppen borders) and surface lived-in climate lore without losing manual edits on upstream re-runs?*

### Exit-Criterion Check
> **Practice Success Criterion:** *"At the end of a Journey Map the team will have a shared holistic view of a Persona's experience. The process reveals opportunities to address user pain points and prevents misalignment during the 'framing' process."*  
> **Facilitator Verification:** **PASS.** All four disciplines converged on the same 9-stage timeline, emotional troughs (-5 at Step 2a Clima-Sim, -4 at Step 2b Export & Step 6 Precipitation, -2 Sunk-Cost Cliff at Step 4), Elena's two abandonment cliffs, and 5 crisp HMW statements.

---

## 2. Problem Prioritization (2x2 User Pain vs. Frequency Matrix)

### Practice Metadata (from [problem-prioritization/index.md](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/problem-prioritization/index.md))
- **Why:** Identify the highest-pain, highest-frequency user problems aligned with our top Goals so Solution Framing focuses ruthlessly on the top 3–5 problems rather than solving everything at once.
- **When:** End of Problem Discovery, immediately preceding Solution Brainstorming.
- **Length:** 60–120 min *(collect all surfaced problems → cull against Kickoff Goals → plot surviving problems on User Pain vs. Frequency 2x2 → agree on Top 3–5)*.

### Step 2: Goal-Alignment Culling Filter
- **Kept (8 Problems — Aligned with Top Product Goals PG-1 & PG-2):** `PROB-1` through `PROB-8` below.
- **Culled ("No" Pile — Violates Anti-Goals AG-3 & AG-4):**
  - *No built-in tectonic simulator / terrain sculptor* (AG-3: users bring heightmaps from GPlates/Wilbur/editors).
  - *No parchment/fantasy art renderer or procedural civilization generator* (AG-4: clean layered exports hand off to art tools).

### Step 3–4: Balanced Team 2x2 Scoring & Convergence

*Team scores reconciled across `PM`, `PD`, `SME`, and `ARCH` (1 = Lowest, 10 = Highest).*

| Rank | ID | Problem Statement | Avg Pain (X) | Avg Freq (Y) | Priority Tier |
| :-: | :-: | :--- | :-: | :-: | :--- |
| **1** | **PROB-1** | **Clima-Sim Bottleneck, Crash/No-Save Trap & `lastmap.bmp` Toil (Step 2):** Manual 1,296-cell clicking, Windows-only crashes, manual ice-albedo convergence, and messy isotherm gap-filling. | **9.8** | **9.8** | **🎯 Top 5 Focus (#1)** |
| **2** | **PROB-2** | **Cognitive Overload & Geodesic Tedium in Currents, Winds & 6-Pass Precipitation (Steps 3, 5, 6):** Juggling coupled gyres, highs, Coriolis-reversing trades, fronts, upwelling, and 6×2 moisture layers without physics drift or visual soup. | **8.8** | **9.5** | **🎯 Top 5 Focus (#2)** |
| **3** | **PROB-3** | **Destructive Sunk-Cost Iteration Wall (Step 4 & Beyond):** Changing obliquity, eccentricity, spin, or mountains invalidates 10–25 hours of flattened raster layers with zero reproducibility. | **9.3** | **8.3** | **🎯 Top 5 Focus (#3)** |
| **4** | **PROB-4** | **Equirectangular Polar Distortion, Seam Wrapping & GPlates Ruler Tax (Steps 1, 2, 6, 7):** Flat 2:1 distortion breaks `1k–3k km` fetch distances, `100–300 km` steppe strips, poles, and `±180°` wrapping. | **7.5** | **9.3** | **🎯 Top 5 Focus (#4)** |
| **5** | **PROB-5** | **All-or-Nothing Automation vs. Non-Destructive Authorial Overrides (Steps 3, 5–7):** Creators need artistic veto power over messy borders, currents, and story-critical zones without upstream re-runs wiping their edits. | **7.5** | **8.0** | **🎯 Top 5 Focus (#5)** |
| 6 | **PROB-6** | **Manual Boolean Layer Intersection & Steppe/Köppen Edge-Case Classification (Steps 4 & 7):** Intersecting 4+ temp maps × 2 rain maps into 14/31 zones + relief-sensitive steppe borders + marine zones. | **6.3** | **8.7** | Fast Follow *(solved automatically by PROB-1–4 pipeline)* |
| 7 | **PROB-7** | **Input Elevation vs. Local Relief Ambiguity & Jargon Entry Cliff (Elena's Wall):** Messy non-DEM user PNGs and intimidating meteorological terminology block casual/story-first creators at Step 0 & Step 5. | **7.0** | **6.5** | Secondary UX Lens *(progressive disclosure + guided importer)* |
| 8 | **PROB-8** | **Opaque Provenance & Disconnected Downstream Lore:** Flattened PNGs hide *why* a zone exists and disconnect Part VIb's ecology/society insights and reusable wind/current maps. | **5.5** | **7.0** | Secondary Enhancer *(glass-box inspector + exports)* |

### 2x2 Problem Prioritization Matrix (Visual Plot)

```mermaid
quadrantChart
    title Problem Prioritization 2x2 — User Pain vs. Frequency
    x-axis "Low User Pain" --> "High User Pain"
    y-axis "Low Frequency" --> "High Frequency"
    quadrant-1 "SOLVE FIRST: High Pain, High Freq"
    quadrant-2 "EFFICIENCY WINS: Lower Pain, High Freq"
    quadrant-3 "DEFER: Lower Pain, Lower Freq"
    quadrant-4 "TARGETED FIXES: High Pain, Lower Freq"
    "PROB-1 Clima-Sim & Export Toil": [0.96, 0.96]
    "PROB-2 Currents/Winds/6-Pass Rain": [0.88, 0.93]
    "PROB-3 Sunk-Cost Iteration Wall": [0.92, 0.82]
    "PROB-4 Projection & GPlates Tax": [0.76, 0.91]
    "PROB-5 Non-Destructive Overrides": [0.75, 0.78]
    "PROB-6 Manual Koppen Boolean": [0.62, 0.85]
    "PROB-7 DEM Ambiguity & Jargon": [0.70, 0.62]
    "PROB-8 Opaque Provenance & Lore": [0.54, 0.68]
```

### Agreed Top 5 Focus Problems Entering Solution Framing
1. **PROB-1:** Clima-Sim fragility, coarse 1,296-cell transcription & `lastmap.bmp` toil
2. **PROB-2:** Cognitive overload & geodesic tedium in coupled Currents, Winds & 6-Pass Precipitation
3. **PROB-3:** Destructive sunk-cost iteration wall on orbital & topographic edits
4. **PROB-4:** Equirectangular polar distortion, seam wrapping & GPlates distance-measuring tax
5. **PROB-5:** All-or-nothing automation vs. non-destructive authorial overrides

### Exit-Criterion Check
> **Practice Success Criterion:** *"Success is achieved when the team agrees to the top 3-5 problems on which it will focus."*  
> **Facilitator Verification:** **PASS.** All four Balanced Team perspectives converged cleanly on `PROB-1` through `PROB-5` as our exact focus set for Solution Brainstorming.
