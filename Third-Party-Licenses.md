# Third-Party Licenses

copcesium is [MIT licensed](https://github.com/Jangmyun/copcesium/blob/main/LICENSE). `vite.config.ts` externalizes only `cesium` (a peer dependency); every other runtime dependency is bundled directly into the published `dist/copc-cesium.mjs`, including `laz-perf`'s WASM decoder, which is inlined as base64. All of them are permissive (MIT / BSD-2-Clause / Apache-2.0) — no copyleft, no license conflicts — but redistributing bundled code carries an obligation to preserve copyright notices and license text, which is what this page and the repo's [`THIRD_PARTY_LICENSES.md`](https://github.com/Jangmyun/copcesium/blob/main/THIRD_PARTY_LICENSES.md) do.

## Bundled dependencies

| Package | Version | License | Role |
| --- | --- | --- | --- |
| [copc](https://github.com/connormanning/copc) | 0.0.8 | MIT | COPC header/VLR/hierarchy parsing |
| [laz-perf](https://github.com/hobuinc/laz-perf) | 0.0.7 | Apache-2.0 | LAZ decoding (WASM) inside the Worker |
| [proj4](https://github.com/proj4js/proj4js) | 2.20.9 | MIT | Source CRS → Cesium coordinate transform |
| [mgrs](https://github.com/proj4js/mgrs) | 1.0.0 | MIT | proj4 transitive dependency |
| [wkt-parser](https://github.com/proj4js/wkt-parser) | 1.5.5 | MIT | proj4 transitive dependency |
| [cross-fetch](https://github.com/lquixada/cross-fetch) | 3.2.0 | MIT | copc transitive dependency |
| [node-fetch](https://github.com/node-fetch/node-fetch) | 2.7.0 | MIT | cross-fetch transitive dependency |
| [whatwg-url](https://github.com/jsdom/whatwg-url) | 5.0.0 | MIT | node-fetch transitive dependency |
| [tr46](https://github.com/jsdom/tr46) | 0.0.3 | MIT | whatwg-url transitive dependency |
| [webidl-conversions](https://github.com/jsdom/webidl-conversions) | 3.0.1 | BSD-2-Clause | whatwg-url transitive dependency |

`cesium` (Apache-2.0, `>=1.100.0`) is a **peer dependency** — it is never bundled or redistributed; the consuming app supplies its own copy.

## Full license texts

The complete license text and copyright notice for every package above is reproduced in [`THIRD_PARTY_LICENSES.md`](https://github.com/Jangmyun/copcesium/blob/main/THIRD_PARTY_LICENSES.md) at the repo root, and ships inside the published npm package (listed in `package.json`'s `files`).

## Why this page exists

Bundling permissive-licensed code without carrying its notices forward is a common oversight — the license terms are satisfied by the *source* npm packages having their own `LICENSE` files, but that guarantee disappears once code is minified into a single `dist/copc-cesium.mjs` with no separate `node_modules` to point to. This page and `THIRD_PARTY_LICENSES.md` exist so the obligation travels with the published artifact itself.
