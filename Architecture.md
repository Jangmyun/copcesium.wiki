# Architecture

copcesium follows the three-layer pipeline the COPC-visualization brief recommends: a **Data Layer** that parses and decodes, a **Cache & Scheduler** on the main thread that decides what to draw and keeps memory bounded, and a **Render Layer** that pushes GPU draw commands. This page traces how a single octree node travels through those layers.

```
                    ┌─────────────────────────────────────────────┐
   camera moves →   │  CopcDataSource (main thread)                │
                    │   • preRender  → cheap frustum visibility    │
                    │   • moveEnd    → LoD re-selection            │
                    └───────────────┬─────────────────────────────┘
                                    │ selectNodes() picks keys
                                    ▼
        ┌───────────────────────────────────────────────────────┐
        │  Cache & Scheduler (main thread)                       │
        │   • NodeCache (LRU + pin)                              │
        │   • pendingKeys de-dup                                 │
        │   • WorkerPool dispatch (bounded concurrency)          │
        └───────────────┬───────────────────────────────────────┘
                        │ NodeConversionPayload
                        ▼
        ┌───────────────────────────────────────────────────────┐
        │  Data Layer (Web Worker × concurrency)                 │
        │   • Copc.loadPointDataView  (HTTP Range Request)       │
        │   • laz-perf WASM decode                               │
        │   • proj4 → lon/lat → ECEF                             │
        │   • color: RGB / classification / flat                 │
        └───────────────┬───────────────────────────────────────┘
                        │ NodeRenderData (Float64 positions, Uint8 colors) — transferred
                        ▼
        ┌───────────────────────────────────────────────────────┐
        │  Render Layer (main thread → GPU)                      │
        │   • PointCloudPrimitive                                │
        │   • ECEF split into high/low Float32 (RTE precision)   │
        │   • DrawCommand + VertexArray, POINTS                  │
        └───────────────────────────────────────────────────────┘
```

## Layer 1 — Data Layer (Web Worker)

Everything expensive happens off the main thread. `src/worker/worker.ts` runs inside a pool of Workers (`src/worker/WorkerPool.ts`) and, per node:

1. **Fetches point data** with `Copc.loadPointDataView(url, copc, node)` from [`copc.js`](https://github.com/connormanning/copc.js) — a single HTTP **Range Request** for that node's byte span.
2. **Decodes LAZ** via [`laz-perf`](https://github.com/hobuinc/laz-perf) WASM. The WASM module is compiled **once per Worker** and reused — recompiling per node is exactly what the pool exists to avoid.
3. **Reprojects** each point: source CRS → `EPSG:4326` lon/lat (proj4) → ECEF, using WGS84 ellipsoid math done by hand (the Worker never constructs a Cesium object).
4. **Colors** each point: RGB if present (with 16-bit → 8-bit auto-scaling), else an ASPRS classification color table, else a flat gray.

The result — `{ positions: Float64Array, colors: Uint8Array, pointCount }` — is **transferred** (not copied) back to the main thread via the message's transfer list.

### Why a Worker *pool* and not one Worker

Each Worker pays a one-time cost to compile the laz-perf WASM. A pool of `concurrency` (default 5) Workers amortizes that across the whole session and decodes up to 5 nodes in parallel without blocking the UI.

## Layer 2 — Cache & Scheduler (main thread)

`CopcDataSource` owns the scheduling. Two listeners drive it:

- **`scene.preRender` (every frame)** runs `_updateVisibility()` — a cheap pass that only re-tests already-selected nodes against the live frustum and toggles `show`. No BFS, no allocation, no loading. This catches camera changes between the throttled LoD passes.
- The expensive **LoD re-selection** (`_updateLoD()`) is throttled to `debounceMs` (default 100 ms) on `preRender`, and also fired immediately on **`camera.moveEnd`** so the final, resting view always gets its full refinement.

### Node selection

`src/lod/selectNodes.ts` walks the octree from the root, expanding the node with the **highest screen-space error first** using a max-heap. A node is subdivided further when its SSE exceeds `sseThreshold` and it has children with data — but every node the traversal visits along the way is selected, not just the ones it stops at. A COPC octree stores each point in exactly one node, so a node's points are not a coarse copy of its children's; they're distinct points interleaved through the same volume, and the cloud rendered is the union of the root down through the current cut. Selecting only the frontier would silently drop everything held above it. Nodes outside the frustum are dropped with their whole subtree, and a node with zero points is never selected (though it's still expanded so its populated children are reached). The walk stops at `maxVisibleNodes`, so the point budget cutoff keeps the *most visually important* nodes rather than whatever a FIFO order reached first — and since a parent is always popped before its children are pushed, the cutoff can only trim depth off the bottom, never leave a descendant selected without the ancestors it sits on top of.

### No flash of empty space

When the selection changes, copcesium **shows the new set before hiding the old**. A deselected node is only hidden once its *replacement* — anything in the new selection that covers the same volume, at any depth (a descendant on subdivision or an ancestor on merge, matched via octree containment, not just a direct parent/child) — is cached and actually shown. Until then the old node stays visible and pinned. Matching at any depth (not just one level) matters because a single LoD pass routinely moves the cut two or more levels at once — one mouse-wheel notch is worth roughly 1–1.5 levels of screen-space error, and `debounceMs` collapses several notches into one pass. A LoD transition therefore never leaves a gap where neither the old nor the new detail level is on screen.

### Bounded memory

`src/cache/NodeCache.ts` is an LRU keyed by node. `maxCacheNodes` (default 150) caps retained nodes; the least-recently-used **unselected** node is torn down (its GPU primitive removed) when the cap is exceeded. Currently-selected nodes are *pinned* and never evicted out from under the renderer.

## Layer 3 — Render Layer (GPU)

`src/renderer/PointCloudPrimitive.ts` is a hand-rolled Cesium primitive built on the low-level `DrawCommand` / `VertexArray` API rather than `Cesium.Primitive` (which allocates a JS object per point). Each node uploads its buffers as a single GPU vertex array and draws `PrimitiveType.POINTS`.

### Relative-to-eye precision

ECEF coordinates are large (millions of meters), and GPU floats are 32-bit — rendering them directly produces jitter. Each position is split into a **high/low Float32 pair** (`EncodedCartesian3.encode`), and the vertex shader reconstructs eye-relative coordinates with `czm_translateRelativeToEye` + `czm_modelViewProjectionRelativeToEye`. This is the standard Cesium RTE trick, done manually so no per-point Cesium object is needed.

Once uploaded, the CPU-side TypedArrays are released. GPU init is lazy (first `update()` call, when `frameState.context` is available) and failure-tolerant: a GPU error excludes just that node instead of aborting Cesium's frame loop.

## The full round-trip

1. Camera moves → `moveEnd`/`preRender` fires.
2. `selectNodes()` returns the key set for the current view.
3. New keys not in cache and not already pending are dispatched to the `WorkerPool`; any still-pending key that dropped out of the new selection is cancelled instead, freeing its worker slot for the current selection.
4. A Worker fetches (Range Request), decodes (laz-perf), reprojects (proj4→ECEF), colors, and transfers `NodeRenderData` back.
5. Main thread builds a `PointCloudPrimitive`, adds it to the scene, and caches it.
6. Reconciliation shows the new node and hides the now-covered old one; the LRU evicts anything over budget.

## Source map

| File | Layer | Role |
| --- | --- | --- |
| `src/CopcDataSource.ts` | Scheduler | Public API, listeners, LoD reconciliation, load dispatch |
| `src/copc/hierarchy.ts`, `node.ts` | Data | COPC hierarchy load, octree key math |
| `src/worker/worker.ts` | Data | Fetch + decode + reproject + color |
| `src/worker/WorkerPool.ts` | Data | Reused Worker pool, request/response protocol |
| `src/lod/selectNodes.ts` | Scheduler | SSE max-heap octree traversal |
| `src/lod/screenSpaceError.ts`, `boundingVolume.ts` | Scheduler | SSE math, frustum culling, bounding spheres |
| `src/cache/NodeCache.ts` | Scheduler | LRU + pin |
| `src/crs/detectCrs.ts`, `projections.ts`, `project.ts` | Data | CRS auto-detection, proj4 fallback table |
| `src/renderer/PointCloudPrimitive.ts`, `shaders.ts` | Render | DrawCommand primitive, RTE split, shaders |
