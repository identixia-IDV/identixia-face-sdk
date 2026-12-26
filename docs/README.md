# Identixia FaceSDK

Contract `ix.face/1`. The product is the platform API and a native function library together. Both surfaces export the same commercial operations. Reserved operations are not part of the contract.

HTTP clients call the server service. A local app can call the platform ABI or one named function per operation. Either local call returns the `ix.face/1` envelope.

| Topic | File |
|---|---|
| Customer guide: overview, product types, requirements, quick start, API, licensing, web, capture, performance, deployment, FAQ, release notes | [guide/README.md](guide/README.md) |
| Server endpoints | [endpoints/server.yaml](endpoints/server.yaml) |
| Mobile endpoints | [endpoints/mobile.yaml](endpoints/mobile.yaml) |
| Request options | [endpoints/request-options.yaml](endpoints/request-options.yaml) |
| Server exports | [exports/server.md](exports/server.md) |
| Named functions | [exports/functions.md](exports/functions.md) |
| Mobile exports | [exports/mobile.md](exports/mobile.md) |
| Export options | [exports/options.md](exports/options.md) |
| C header | [exports/identixia_face.h](exports/identixia_face.h) |
| Model encryption | [model-encryption.md](model-encryption.md) |
| License | [license.md](license.md) |
| SDK libraries | [sdk-libraries.md](sdk-libraries.md) |
| Server languages | [languages/server.md](languages/server.md) |
| Mobile languages | [languages/mobile.md](languages/mobile.md) |
| Server API frameworks | [frameworks/server.md](frameworks/server.md) |
| Mobile frameworks | [frameworks/mobile.md](frameworks/mobile.md) |
| Result structure | [results.md](results.md) |
| Pipelines | [pipelines/README.md](pipelines/README.md) |
| Examples | [examples/README.md](examples/README.md) |

The `v1` in `/api/face/v1` is the HTTP contract. A pipeline is a commercial product. The service in [frameworks/server.md](frameworks/server.md) loads the library, opens the tier in [pipelines/server.yaml](pipelines/server.yaml), and listens on port 9470.

Every commercial endpoint operation has a `cases` example. Platform calls are in the export files. Named functions are in [exports/functions.md](exports/functions.md).

`face.identity.method3.v1` is `server3.identify.v1` / `server3.r1` / `server3.curve.1`. Methods 1, 2, and 3 use `server1`, `server2`, and `server3` with 256, 384, and 512 dimensions. Mobile 1:1 uses `mobile.v5` (256 dimensions) on `mobile.verify.v1`. These families stay separate.

Server sessions (`startSession`, `submitFrame`, `readSessionEvents`, `getBestShot`, `finishSession`, `cancelSession`) run on every server pipeline, in the library process and through the HTTP dispatcher. Mobile capture stays on `mobile.capture.v1`. Both give each face a `trackId` across frames and compute only the session's `eventFields`.
