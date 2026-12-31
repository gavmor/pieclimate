# 2026-12-31-EqualAreaSphericalMeshCore

**Status:** Accepted | **Date:** 2026-12-31 | **Deciders:** Technical Architect, Domain SME, Product Designer

### Why ("So what?")
Equirectangular `2:1` rasters stretch east–west distances by $1/\cos(\phi)$ toward the poles and break continuity across `±180°` longitude and `±90°` poles. In *Worldbuilding Pasta Part VIb*, this geometric mismatch creates two severe problems:
1. **User Pain:** Worldbuilders constantly alt-tab to GPlates's 3D globe ruler to judge `1,000–3,000 km` moisture fetches and `100–300 km` steppe strips, and still end up with distorted high-latitude deserts and broken polar isotherms.
2. **Engineering Velocity & Numerical Stability:** Solving heat diffusion or barotropic vorticity on an equirectangular grid shrinks polar cell widths toward zero, imposing crippling CFL stability limits, polar singularities, and brittle wrap-around edge cases across every single stage (Steps 1–7).

### What is this
All internal simulation stages (`Topology → Thermal → Ocean → Atmosphere → Hydrology → Climate`) execute on a canonical **equal-area icosahedral (Goldberg / dual-hex) spherical mesh** with **dual execution resolution**:
- **Level 4 (`~2,562` cells):** Real-time interactive slider previews (`≤300 ms`).
- **Level 6 (`~40,962` cells):** Full-resolution climate bake (`≤3–5 s`).

The `2:1` equirectangular projection is confined strictly to the **import/export anti-corruption boundary** via precomputed barycentric resampling tables.

#### Alternatives Considered
| Alternative | Pros | Cons |
| :--- | :--- | :--- |
| **2D Equirectangular Grid with $\cos(\phi)$ weights** | Trivial 1:1 pixel mapping; simple 2D brush math | Polar singularities break PDEs; tiny polar cells wreck time steps; messy `±180°` seam bugs across 7 stages |
| **HEALPix Equal-Area Grid** | Excellent astrophysical equal-area nesting | Irregular 7/8-neighbor transitions at diamond boundaries complicate dual-mesh vector rendering compared to icosahedral hex/pent duals |
| **Cubed-Sphere Grid** | Structured 2D array indexing per cube face | Corner metric distortion and 6-face seam interpolation complexity |

### What can we do now?
- **Enabled Features:** Exact great-circle geodesic fetch (`200 / 1,000 / 1,500 / 2,000 / 3,000 km`), distortion-free slope-weighted steppe rims, clean sparse spherical Laplacians, native `±180°` / `±90°` brush wrapping, and zero-seam 3D Globe rendering.
- **Caveats:** Barycentric resampling at the `2:1` export edge introduces slight anti-aliasing softness on single-pixel islands (mitigated by clean nearest/crisp categorical resampling for discrete Köppen outputs).
- **Future Refactoring:** Isolating geometry behind a `SphericalMesh` trait lets us later add `Level 7` (`~163k` cells) or regional refinement without touching domain solver math.
