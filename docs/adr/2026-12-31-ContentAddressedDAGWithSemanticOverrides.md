# 2026-12-31-ContentAddressedDAGWithSemanticOverrides

**Status:** Accepted | **Date:** 2026-12-31 | **Deciders:** Technical Architect, Product Designer, PM

### Why ("So what?")
Part VIb explicitly expects creators to pivot orbital parameters mid-project (e.g., *Teacup Ae* shifting obliquity from `15°` to `25°` after seeing Step 4 tundra) *and* apply "personal intuition and artistry" to messy borders, Ferrel fronts, and deserts. Flattened raster editors force a destructive tradeoff: either lose all manual art whenever an upstream parameter changes, or freeze the planet permanently so climate physics can never be re-run.

### What is this
Architect the entire 7-step application around a **local-first, content-addressed reactive DAG** paired with an **ordered ledger of semantic `OverrideDelta` records**:
- Every pipeline stage produces an immutable `StageArtifact<T>` keyed by `sha256(upstreamHashes + stageParams + stageOverrideHash)` and cached in memory + IndexedDB (with LRU eviction capping local disk usage `<250 MB/project`).
- User edits are stored separately as stage-tagged **`OverrideDelta`** objects (cell mask patches, `±1` moisture tier shifts, pinned pressure-high coordinates, and Release 2 spherical Bézier current/ITCZ splines), each carrying a `validityPredicate`.
- On upstream changes (e.g., new obliquity or coastline), valid deltas replay automatically; deltas failing their `validityPredicate` are **quarantined** (never silently deleted) and surfaced via a non-blocking **Stale Override** banner + hatched visual diff (`Keep | Re-bake to Physics`) plus a **Reset-to-Physics** eraser brush.

#### Alternatives Considered
| Alternative | Pros | Cons |
| :--- | :--- | :--- |
| **Destructive Flattened Raster Layers (Paint.NET model)** | Trivial to build (`2 pts`) | Directly violates Top Product Goal `PG-2`; every orbital/mountain edit wipes user work |
| **Final-Stage-Only Post-Process Mask (Step 7 only)** | Zero upstream merge conflicts | Breaks physical coherence—painting a forest or desert doesn't update provenance receipts, steppe rims, or neighboring rainfall |

### What can we do now?
- **Enabled Features:** O(1) incremental stage caching (`≤500 ms` override re-bakes), instant Scenario Snapshot A/B branching, O(1) click-to-inspect **Provenance Receipts** (`CellProvenance`), zero-loss IndexedDB auto-save, and deterministic `.world.json` sharing.
- **Caveats:** To keep Release 1 complexity bounded (`6` vs. `8`), MVP ships **raster mask deltas (Step 6 precip & Step 7 Köppen)** first, adding **Step 3 current flips & Step 5 draggable ITCZ/high splines** in Release 2 once Experiment `EXP-1` confirms which intermediate layers users actually edit.
- **Future Refactoring:** Because every DAG node is pure and content-addressed, adding a WebGPU compute backend or optional cloud snapshot sync later requires zero changes to the domain DAG semantics.
