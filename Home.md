# copcesium wiki

CesiumJS provider for real-time [COPC](https://copc.io/) (Cloud Optimized Point Cloud) streaming and rendering.

This wiki is the **in-depth companion** to the [README](https://github.com/Jangmyun/copcesium#readme). The README covers install and quick start; the wiki covers how the internals work, how to tune them, and how to get out of trouble.

## Pages

- **[Architecture](Architecture)** — the three-layer pipeline (Data → Cache & Scheduler → Render) and how a node travels through it.
- **[Options & Tuning](Options-and-Tuning)** — every option, what it trades off, and how to tune for quality vs. memory vs. bandwidth.
- **[Coordinate Systems](Coordinate-Systems)** — WKT auto-detection, the proj4 fallback table, compound CRSes, and vertical units.
- **[Converting to COPC](Converting-to-COPC)** — turning LAS/LAZ into `.copc.laz` with PDAL, untwine, or QGIS.
- **[Troubleshooting](Troubleshooting)** — CORS, Range Requests, blank screens, misplaced clouds, and other common failures.
- **[Third-Party Licenses](Third-Party-Licenses)** — what's bundled into the published package, and under which licenses.

## At a glance

- **Streaming, not loading** — only the octree nodes the camera can see are fetched, over HTTP Range Requests.
- **Off the main thread** — LAZ decompression and coordinate transforms run in a pool of reused Web Workers.
- **Screen-space-error LoD** — point density matches what the camera can actually resolve, with no flash of empty space mid-transition.
- **CRS-aware** — auto-detects the source coordinate system from the file's own WKT metadata.
- **Live-tunable** — `pixelSize`, `sseThreshold`, `heightOffset`, and the whole styling API (`colorMode`, `opacity`, `classificationFilter`, `intensityRange`) can be adjusted on a running data source with no reload.
- **Measurable** — `dataSource.stats` reports transferred bytes, file size, and per-stage (fetch/decode/upload) load timing, so the streaming claim is a number you can read, not just an assertion.
- **Genuinely drop-in** — a single self-contained `.mjs`; the Worker and its WASM are inlined at build time.

## Links

- [npm package](https://www.npmjs.com/package/copcesium)
- [Issue tracker](https://github.com/Jangmyun/copcesium/issues)
- [Example viewer (basic)](https://github.com/Jangmyun/copcesium/tree/main/examples/basic-viewer)
- [Example viewer (advanced, full sidebar UI)](https://github.com/Jangmyun/copcesium/tree/main/examples/advanced-viewer)
