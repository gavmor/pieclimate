# 2026-12-31-Native2DSphericalEBMWithAdapterSeam

**Status:** Accepted *(gated by Sprint 0 Lean Experiment `EXP-T1`)* | **Date:** 2026-12-31 | **Deciders:** Technical Architect, PM, Domain SME

### Why ("So what?")
Clima-Sim is the single worst pain point (`-5` emotional nadir) in Part VIb: Windows-only, crash-on-drag, no terrain saving in the free demo, coarse 1,296-cell grid that blurs mountain ranges, manual ice-albedo iteration, `lastmap.bmp` overwrite + 1px bottom garbage row, and `10–15 °C` high-latitude coastal ocean errors. Conversely, academic 3D GCMs (`ROCKE-3D`, `PlaSim`, `MITgcm`) require Linux/FORTRAN, hours of compute, and difficult topography imports—violating both our `<30 min` UX goal and our `<$0.02/MAU` local-first cost constraint.

### What is this
Build a **native Rust→WASM implicit 2D Spherical Energy Balance Model (EBM)** running inside browser Web Workers behind a clean **`ThermalSourceAdapter` port**:
- Uses unconditionally stable **Crank–Nicolson implicit time-stepping** on the spherical Laplacian with orbital seasonal insolation (converting `Argument of Obliquity` directly without manual 360-day calendar math), land/ocean mixed-layer heat capacity, **under-relaxed smooth sigmoid ice-albedo blending** (`-2 °C` to `+2 °C`) to eliminate oscillation, and Part VIb's `4.46 °C/km` elevation lapse rate.
- Calibrated directly against **Earth 1951–1980 climatology** (target: `≤3.5 °C` land MAE) so Step 3 coastal anomalies fit *our solver's* actual residuals rather than blindly inheriting Clima-Sim's error profile.
- The `ThermalSourceAdapter` port allows plugging in Clima-Sim `.wdf` import/export (Release 2) and external GCM NetCDF temperature fields (`PlaSim` / `ExoPlaSim` / `ROCKE-3D`, Release 3) with zero changes to Steps 3–7.

#### Alternatives Considered
| Alternative | Pros | Cons |
| :--- | :--- | :--- |
| **Clima-Sim `.wdf` Wrapper Only** | Low engineering risk (`3 pts`) | Still requires users to install and babysit a crashing Windows-only legacy app; kills sub-minute orbital iteration |
| **Cloud-Hosted 3D GCM Containers (ExoPlaSim)** | True 3D primitive equations & native rainfall | High cloud compute bills, multi-minute queues, mandatory accounts, breaks local-first economics |

### What can we do now?
- **Enabled Features:** Zero-install cross-platform execution (`≤3 s` at L6 WASM), automated ice-albedo convergence with `~40°` Snowball Threshold detection, instant orbital/insolation sliders, and seamless migration path for external GCM power users.
- **Caveats:** Strictly valid within Part VIb's **Earthlike Regime Guardrail** (Earthlike rotation/pressure, obliquity `≤40°`, eccentricity `≤0.2`). If Spike `EXP-T1` invalidates (`MAE >5.5 °C`), the `ThermalSourceAdapter` seam provides an immediate clean fallback to `.wdf`/external thermal input without rewriting downstream contexts.
- **Future Refactoring:** Keep forcing presets (`1951–1980`, `LGM −5 °C`, `Cretaceous +9.5 °C`) data-driven so custom CO₂/pressure curves can be added in Release 3 without altering the solver core.
