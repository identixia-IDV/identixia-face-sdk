# Web (WebAssembly)

`@identixia/face-kit` runs the mobile models in the visitor's browser, in WebAssembly on a Web Worker. Images never leave the device and the page stays responsive. `@identixia/face-ui` adds camera screens for capture, verification, and active liveness.

## Builds

| Build | Needs | Use |
|---|---|---|
| `simd` | WebAssembly SIMD | Default in every current browser |
| `scalar` | WebAssembly | Picked automatically where SIMD is missing |
| `simd-mt` | SIMD, SharedArrayBuffer, cross-origin isolation | Opt-in; about 30% faster presentation attack checks |
| `mt` | SharedArrayBuffer, cross-origin isolation | Opt-in, without SIMD |

`variant: "auto"` (the default) chooses `simd` or `scalar`. `detectVariant()` reports the choice; `canUseThreads()` tells whether the page can run a threaded build. Each build is 4.3 to 4.8 MB and every build runs the models through XNNPACK.

## Serving

Serve from your site:

| Path | Contents |
|---|---|
| `wasm/<build>/identixia_face.mjs`, `identixia_face.wasm` | The engine. Bundlers that understand `new URL(..., import.meta.url)` copy them; otherwise copy the folder and pass `wasmUrl` |
| `models/` | The product type's `.ixm` files with `catalog.json` and `catalog.sig` |
| `grant.json` | The model grant |
| `license.txt` | Your domain-bound key (or pass `license` as a string) |

Headers:

| Header | Value | When |
|---|---|---|
| `Content-Type` for `.wasm` | `application/wasm` | Always; enables streaming compilation |
| `Cross-Origin-Opener-Policy` | `same-origin` | Only for `simd-mt` and `mt` |
| `Cross-Origin-Embedder-Policy` | `require-corp` | Only for `simd-mt` and `mt` |

The camera needs HTTPS (or `localhost`). Cross-origin isolation blocks third-party resources that do not send `Cross-Origin-Resource-Policy`; test the whole page before enabling the threaded builds.

## Loading and caching

Models are fetched once and kept in Cache Storage (`cacheName`, default `identixia-models-v2`; `null` always downloads); a second visit starts in 0.2 to 0.3 seconds. The Full type downloads 39.7 MB of models, Liveness 24.0 MB, and Recognition 25.7 MB. `onProgress` reports download progress. `modelFiles` lists the files to load; `operations` limits which operations the engine accepts.

## Licensing

A web key is bound to host names. `await engine.machineCode()` returns an `IXMC2.` code naming the page's host; send it to Identixia, or simply list your domains. `*.example.com` covers every subdomain but not `example.com`; list both if you serve both. `localhost` can be added for development. `engine.activate(key)` keeps an activated key in local storage; `FaceEngine.forgetLicense()` removes it.

## Gallery

The kit's gallery (`enrollFace`, `identifyFace`, `listEnrollments`, `removeEnrollment`, `getGalleryStatus`, `createGallery`, `deleteGallery`) lives in IndexedDB. Templates and face crops are sealed with AES-256-GCM under a WebCrypto key that cannot be exported. Clearing site data removes the gallery.

## Performance

Measured in Chrome on a current Mac; see the [Performance report](performance.md#browser-webassembly) for all builds and operations.

## Limits

- Deepfake detection, multi-frame liveness, workflows, and server galleries are server operations. Call your Identixia server from the page for those; `gallery: false` turns off the browser gallery so gallery requests can go to the server instead.
- One engine runs one request at a time. Create one engine per page.
- A visitor can always modify code that runs in their browser. Keep high-value decisions on a server.
