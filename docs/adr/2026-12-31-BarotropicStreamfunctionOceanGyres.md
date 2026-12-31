# 2026-12-31-BarotropicStreamfunctionOceanGyres

**Status:** Accepted *(gated by Week 2 Lean Experiment `EXP-T2`)* | **Date:** 2026-12-31 | **Deciders:** Technical Architect, Domain SME

### Why ("So what?")
Part VIb Step 3 ocean currents drive both high-latitude coastal thermal adjustments (`+15 °C` west / `-10 °C` east near `60°`) and Step 5 oceanic subtropical high placement (`25°` winter / `35°` summer off cold gyre legs). Purely rule-based coastline tracing relies heavily on human visual intuition ("ignore minor bays", "split on perpendicular coasts", "detach at `40–50°`") and fails catastrophically on alien fictional topologies such as Pangaea supercontinents, fractured archipelagos, narrow equatorial straits, or polar ring-oceans.

### What is this
Compute global ocean circulation by solving the **2D spherical wind-driven linearized barotropic vorticity PDE (Stommel/Munk gyre model)**:
$$\beta \frac{\partial \psi}{\partial \lambda} + r \nabla^2 \psi = \nabla \times \tau$$
- Applied over morphologically classified open-ocean basins (filtering out isolated inland seas `<2%` ocean area and minor coastal bays, which *inherit* adjacent open-ocean current sign per Part VIb).
- Enforces Dirichlet boundary conditions ($\psi = 0$) along coastlines and `<-2 °C` permanent summer sea-ice margins.
- Derives warm/cold current classification, western boundary intensification, mid-latitude detachment (`~40–50°`), and smooth coastal thermal advection directly from $\psi$ gradients and streamlines—while seeding editable vector current splines for Release 2 user overrides.

#### Alternatives Considered
| Alternative | Pros | Cons |
| :--- | :--- | :--- |
| **Rule-Based Coastline Tracing & Latitude Heuristics** | Mirrors manual drawing instructions conceptually | Explodes into unmaintainable edge-case spaghetti on bays, archipelagos, straits, and polar continents |
| **Time-Stepped Shallow-Water / Baroclinic Ocean Model** | Captures transient eddies and thermohaline depth | Order-of-magnitude slower in WASM; CFL instability; massive overkill for Köppen climate classification |

### What can we do now?
- **Enabled Features:** Physically realistic CW-North / CCW-South gyres, western boundary intensification, coastline-angle detachment, and strait pass-through emerge *automatically* on arbitrary fictional worlds in `≤1.5 s` WASM—validated against our 6-world topological stress suite.
- **Caveats:** Linearized barotropic models omit deep thermohaline circulation (AMOC) and require careful regularization around disjoint island holes (non-zero constant $\psi_k$ circulation constraints). If Spike `EXP-T2` encounters ill-conditioned matrices on extreme archipelagos, we will regularize island-hole boundary conditions or blend with an interactive spline-template fallback.
- **Future Refactoring:** Streamfunction contours (`ψ = const`) cleanly double as the vector geometry exported to SVG for maritime sailing-route maps in Release 2.
