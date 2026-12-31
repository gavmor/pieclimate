# Discovery, Framing & Technical Discovery Dossier — Automating *An Apple Pie from Scratch, Part VIb*

> **Working Product Codename:** **PieClimate** — *Browser-First Spherical Planetary Climate & Biome Workbench*  
> **Source Domain Procedure:** *Worldbuilding Pasta — [An Apple Pie from Scratch, Part VIb: Climate: Biomes and Climate Zones](https://worldbuildingpasta.blogspot.com/2020/05/an-apple-pie-from-scratch-part-vib.html)*  
> **Methodology Executed:** Pivotal / Tanzu Labs **Double-Diamond Product Discovery & Solution Framing** + **Parallel Technical Discovery** (from [labs-practices-skill](https://github.com/gavmor/labs-practices-skill/blob/main/SKILL.md), [A Guide to Product Discovery](https://github.com/gavmor/labs-practices-skill/blob/main/references/guides/guide-to-product-discovery/index.md), and [Running a Technical Discovery](https://github.com/gavmor/labs-practices-skill/blob/main/references/guides/running-a-technical-discovery/index.md))

---

## 1. Balanced Team Roster (Autonomous Sub-Agent Consultation)

Following [Balanced Teams](https://github.com/gavmor/labs-practices-skill/blob/main/references/learningpaths/application-development/balanced-teams.md), four dedicated sub-agents participated across six multi-round facilitated workshop phases (retaining shared context across rounds), while the lead agent facilitated from the chair (opening each practice's metadata, enforcing step rules & timeboxes, performing affinity clustering/tallying/2x2 plotting, and verifying exit criteria):

| Role | Lens Represented | Sub-Agent Scope |
| :--- | :--- | :--- |
| **Facilitator** | Labs Practices Script Fidelity | Agenda orchestration, synthesis, dot-vote tallying, 2x2 plotting, exit-criteria verification |
| **Product Manager (`PM`)** | *Viable* (Outcomes & Scope) | Product/business goals, ruthless prioritization, Lean Canvas, Lean Experiments, Story Map, INVEST stories, Outcome Roadmap |
| **Product Designer (`PD`)** | *Desirable* (Empathy & UX) | Proto-Personas, As-Is Journey Map, emotional arc, progressive disclosure (`Express ↔ Studio`), override UX, provenance & lore |
| **Domain SME (`SME`)** | *Scientifically Faithful* | Part VIb 7-step procedural accuracy, Köppen-14/31, Earth/Teacup Ae calibration, GPlates Machina Persona, marine & biogeographic fidelity |
| **Technical Architect (`ARCH`)** | *Feasible* (Architecture & Code) | Engineering-only complexity scoring, Clima-Sim Machina Persona, Spherical Mesh, 2D EBM, Stommel/Munk Gyres, Event Storming, Boris/SNAP, ADRs |

---

## 2. Produced Named Artifacts & Exit-Criteria Scorecard

All **16 Labs Practices** and **2 Technical/Story Guides** were executed in exact `Preceding → Following` sequence and verified against each source file's **Success / Expected Outcomes**:

| Phase | Artifact File | Labs Practices Executed | Exit Criterion Verification |
| :--- | :--- | :--- | :---: |
| **Phase 1: Kickoff** | [01_Kickoff_Goals_Assumptions_and_Personas.md](docs/workshops/01_Kickoff_Goals_Assumptions_and_Personas.md) | 1. [Goals & Anti-Goals](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/goals-anti-goals/index.md)<br>2. [Assumptions (2x2)](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/assumptions/index.md)<br>3. [Proto-Personas (+ Machina)](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/personas/index.md) | **PASS** — Top 2 goals/category dot-voted; 10 assumptions strictly stack-ranked on Risk vs. Knowledge 2x2; Consolidated Primary (**Maren Chen**), Secondary (**Elena Vance**), and 2 Machina Personas (**GPlates**, **Clima-Sim**) + research plan. |
| **Phase 2: Problem Discovery** | [02_Problem_Discovery_Journey_Map_and_Prioritization.md](docs/workshops/02_Problem_Discovery_Journey_Map_and_Prioritization.md) | 4. [Journey Map](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/journey-map/index.md)<br>5. [Problem Prioritization (2x2)](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/problem-prioritization/index.md) | **PASS** — Consolidated 9-step As-Is timeline (~18–35 hrs), emotional arc (`-5` nadir at Step 2a Clima-Sim, `-4` at Step 6 Precip), Elena's 2 drop-off cliffs, 5 HMWs, and Top 5 Goal-aligned problems on Pain vs. Frequency 2x2. |
| **Phase 3: Solution Framing** | [04_Solution_Framing_Brainstorming_Grooming_Prioritization_and_Risks.md](docs/workshops/04_Solution_Framing_Brainstorming_Grooming_Prioritization_and_Risks.md) | 6. [Solution Brainstorming](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/solution-brainstorming/index.md)<br>7. [Solution Grooming](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/solution-grooming/index.md)<br>8. [Solution Prioritization (2x2)](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/solution-prioritization/index.md)<br>9. [Risks & Mitigations](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/risks-and-mitigations/index.md) | **PASS** — ~54 ideas groomed into 12 Epics; Value vs. **Engineering-only Complexity** 2x2 cleanly separates Quick Wins from Spike-First Strategic Bets (`SOL-3`, `SOL-4`); Top 6 categorized risks have concrete, testable mitigations & owners. |
| **Phase 4: Domain Modeling** | [03_Domain_Modeling_Ubiquitous_Language_Event_Storming_Boris_SNAP.md](docs/workshops/03_Domain_Modeling_Ubiquitous_Language_Event_Storming_Boris_SNAP.md) | 10. [Ubiquitous Language](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/ubiquitous-language/index.md)<br>11. [Event Storming](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/event-storming/index.md)<br>12. [Boris & SNAP](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/boris/index.md) | **PASS** — 24 canonical terms (enforcing `ClimateZone` ≠ `Biome`); Event Storming timeline with Summer/Winter & Land/Marine parallel lanes + 6 red hotspots; Boris sync/async ("lean events, rich APIs") choreography; 7 complete 6-category SNAP sheets. |
| **Phase 5: Validation** | [05_Business_Validation_Lean_Canvas_and_Lean_Experiments.md](docs/workshops/05_Business_Validation_Lean_Canvas_and_Lean_Experiments.md) | 13. [Lean Business Canvas](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/lean-business-canvas/index.md)<br>14. [Lean Experiments](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/lean-experiments/index.md) | **PASS** — Full 10-section Canvas (`<$0.02/MAU` local-first economics + `Cartographer Pro` sustainability); Strategyzer Test Cards with falsifiable hypotheses, thresholds & Super-Fail conditions (`EXP-1` + `EXP-T1`); 5-item Experiment Tracker. |
| **Phase 6: Delivery Readiness** | [06_Delivery_Readiness_Story_Map_User_Stories_and_Roadmap.md](docs/workshops/06_Delivery_Readiness_Story_Map_User_Stories_and_Roadmap.md) | 15. [Story Mapping](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/story-mapping/index.md)<br>16. [User Story Writing](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/user-stories/index.md) & [Event-Based Stories](https://github.com/gavmor/labs-practices-skill/blob/main/references/guides/writing-agile-user-stories.md)<br>17. [Outcome-Oriented Roadmap](https://github.com/gavmor/labs-practices-skill/blob/main/references/practices/outcome-oriented-roadmap/index.md) | **PASS** — 6-epic Story Map sliced into 3 equal-value Releases; 12 INVEST + Gherkin Release 1 stories (`44 pts`, ~6 wks: 9 human + 3 system-actor stories); 7 measurable Outcomes across NOW / NEAR TERM / FUTURE. |
| **Phase 6: Architecture Decisions** | [docs/adr/README.md](docs/adr/README.md) | 18. [Architectural Decision Records](https://github.com/gavmor/labs-practices-skill/blob/main/references/guides/architectural-design-records-what-were-the-engineers-thinking/index.md) | **PASS** — 4 dated ADRs (`2026-12-31-*`) answering *Why / What + Alternatives / Now What*: Equal-Area Spherical Mesh, Native 2D EBM + Adapter Seam, Stommel/Munk Ocean Gyres, and Content-Addressed DAG + Semantic `OverrideDelta` Ledger. |

---

## 3. Architectural & Product Highlights (Executive Synthesis)

```mermaid
flowchart LR
    P1["Kickoff\nGoals, Assumptions 2x2,\nMaren / Elena / GPlates / Clima-Sim"] --> P2["Problem Discovery\n9-Step Journey Map (-5 Nadir)\nTop 5 Problems & 5 HMWs"]
    P2 --> P3["Solution Framing\n12 Epics, Eng-Only Complexity 2x2,\nTop 6 Risks & Mitigations"]
    P3 --> P4["Domain Modeling\n24 Terms, 7 Bounded Contexts,\nBoris Sync/Async & SNAP"]
    P4 --> P5["Lean Validation\n10-Section Canvas\nEXP-T1 + EXP-1 Test Cards"]
    P5 --> P6["Delivery Readiness\n3-Release Story Map, 44-pt MVP,\n7 Outcomes & 4 Dated ADRs"]
```

- **The Core Wedge:** Compress a brittle **18–35 hour, 5-tool manual slog** (`GPlates` + `Paint.NET` + crash-prone `Clima-Sim` + `.wdf` sheets) into a **<30-minute local-first browser workbench** (`<$0.02/MAU` marginal cost) that runs on a canonical **equal-area icosahedral spherical mesh** (Level 4 `~2.5k` cells `≤300 ms` preview; Level 6 `~41k` cells `≤3–5 s` full bake).
- **The Technical Sweet Spot:** Pair an implicit **Crank–Nicolson 2D Spherical EBM** (with smooth sigmoid ice-albedo equilibrium & a clean `ThermalSourceAdapter` seam for `.wdf`/GCM NetCDF) + a **2D Spherical Stommel/Munk Barotropic Streamfunction PDE** for ocean gyres on arbitrary alien continents + **6-Pass Spherical Geodesic Moisture Advection** + **Rule-Based Köppen-14/31 & Slope-Thinned Steppe Rims**.
- **The UX Differentiator:** Unite **Glass-Box Explainability** (click-anywhere **Provenance Receipts** + plain-English **Biome Field Cards**) with **Non-Destructive "Bake & Tweak" Override Delta Layers** (never silently deleting user edits on orbital re-runs) inside a two-speed `Guided Express` ↔ `Full Studio` shell.

---

## 4. Recommended Immediate Week-1 Execution Plan

1. **Days 1–3 — Technical Spike `EXP-T1` (`ARCH` + `SME`):** Build the headless Rust→WASM implicit 2D Spherical EBM calibrated against Earth (1951–1980) (`≤3.5 °C` land MAE, `≤15` iterations, `≤3.0 s` L6 WASM) and verify Teacup Ae `15° → 25°` shifts.
2. **Days 1–5 — Product/UX Validation `EXP-1` (`PD` + `PM` + `SME`):** Run the Blind Part VIb Realism & *"Bake, Paint & Re-Tilt"* Glass-Box Study with 10–12 practitioners from `r/worldbuilding` and Worldbuilding Pasta Discord (target: `≥75%` `≥4/5` plausibility, `<15m` cleanup, and validate exact MVP override stages).
3. **Week 2 — Technical Spike `EXP-T2` + Usability Audit `EXP-2`:** Validate the Stommel/Munk gyre solver across our **6-world topological stress suite** AND run the 20-map real-world heightmap calibration audit before opening Sprint 1 IPM on our 44-point Release 1 backlog (`US-01`–`US-09`, `ENG-01`–`ENG-03`).
