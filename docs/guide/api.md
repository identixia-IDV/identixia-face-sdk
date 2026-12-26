# API guide

Every surface (HTTP, C ABI, language bindings, Android, iOS, and web kits) takes the same `ix.face/1` request and returns the same response. Field-level detail is in [../endpoints/server.yaml](../endpoints/server.yaml), [../endpoints/mobile.yaml](../endpoints/mobile.yaml), [../endpoints/request-options.yaml](../endpoints/request-options.yaml), and [../results.md](../results.md).

## Request

```json
{
  "schema": "ix.face/1",
  "operation": "verifyFace",
  "requestId": "optional-caller-id",
  "input": {
    "probe": {"subject": {"image": {"base64": "<jpeg or png>"}}},
    "reference": {"subject": {"image": {"base64": "<jpeg or png>"}}}
  },
  "options": {"threshold": 0.7},
  "fields": ["faces.boundingBox"]
}
```

| Key | Meaning |
|---|---|
| `schema` | Always `ix.face/1` |
| `operation` | The operation name. A named HTTP route sets it; a body value that disagrees with the route is rejected |
| `input` | Images and references. An image is `{"base64": ...}` in an HTTP JSON body, `{"part": "<name>"}` naming a binary part (C ABI, language bindings, HTTP multipart; the library reads images only from parts), or `{"bytes": Uint8Array}` in the web kit |
| `options` | Operation settings, such as `maxFaces`, `threshold`, `qualityMethod`. Unknown keys are rejected before any work |
| `fields` | Which values to compute. Required on `analyzeFaces` and `getFaceAttributes`. Only the models for the named fields run, so asking for less is faster |
| `execution` | `mode` (`sync` or `async` for `assessLiveness`), `timeoutMs`, `priority` |
| `idempotencyKey` | Required on gallery writes; a retried write with the same key is applied once |

## Response

```json
{
  "schema": "ix.face/1",
  "operation": "verifyFace",
  "metadata": {"status": 0, "state": "completed", "executionId": "...", "requestId": "...", "timestamp": "...", "release": "face.2.0.0", "pipeline": "face.identity.method3.v1"},
  "result": {
    "similarityScore": {"value": 0.99439, "scale": "server3.curve.1", "direction": "higher"},
    "decision": {"verdict": "pass", "policy": "verify.selfie.v1", "threshold": 0.7},
    "pairs": [...]
  },
  "error": null
}
```

- `metadata.status` is 0 on success and negative on a technical failure. A `fail` verdict is a success: the SDK did its work and the answer is no.
- `metadata.release` names the SDK and model combination. A new release may change scores, so store it with any score you keep.
- Every face in a photo is processed up to `maxFaces`. Face results are in `result.faces[]`, each with `faceId`, `boundingBox` (`x`, `y`, `width`, `height` in pixels of the original image), and `confidence`.

## HTTP

| Item | Value |
|---|---|
| Dispatcher | `POST /api/face/execute` with any operation in the body |
| Named routes | `POST /api/face/v1/...`, one per operation (below) |
| Authentication | `Authorization: Bearer <FACE_TOKEN>`; a missing or wrong token is HTTP 401 |
| Body | JSON with base64 images, or multipart with one JSON part and one binary part per image |
| Health | `GET /livez` and `GET /readyz` on the health port (9471) |

| Route | Operation |
|---|---|
| `/api/face/v1/capabilities/list`, `/capabilities/describe`, `/plans/preview` | `getCapabilities`, `describeCapability`, `planExecution` |
| `/api/face/v1/faces/detect`, `/faces/analyze`, `/faces/landmarks`, `/faces/pose`, `/faces/quality`, `/faces/attributes`, `/faces/crop` | `detectFaces`, `analyzeFaces`, `getFaceLandmarks`, `estimateHeadPose`, `assessFaceQuality`, `getFaceAttributes`, `cropFace` |
| `/api/face/v1/age/estimate` | `estimateAge` |
| `/api/face/v1/templates/extract`, `/faces/compare`, `/faces/verify` | `extractFaceTemplate`, `compareFaces`, `verifyFace` |
| `/api/face/v1/faces/search`, `/faces/identify` | `searchFaces`, `identifyFace` |
| `/api/face/v1/liveness/pad`, `/liveness/deepfake`, `/liveness/assess` | `detectPresentationAttack`, `detectDeepfake`, `assessLiveness` |
| `/api/face/v1/workflows/validate`, `/workflows/run`, `/batches/process` | `validateWorkflow`, `runWorkflow`, `processBatch` |
| `/api/face/v1/jobs/status`, `/jobs/results`, `/jobs/cancel`, `/references/release` | `getJobStatus`, `readJobResults`, `cancelJob`, `releaseReference` |
| `/api/face/v1/galleries/create`, `/enroll`, `/list-enrollments`, `/remove-enrollment`, `/build-index`, `/publish-index`, `/status`, `/delete` | `createGallery`, `enrollFace`, `listEnrollments`, `removeEnrollment`, `buildGalleryIndex`, `publishGalleryIndex`, `getGalleryStatus`, `deleteGallery` |

Sessions (`startSession`, `submitFrame`, `readSessionEvents`, `getBestShot`, `finishSession`, `cancelSession`) go through the dispatcher. `warmUp`, `getLicenseStatus`, `activateLicense`, and `getMachineCode` are host-only: the HTTP service refuses them with HTTP 403, and the host calls them through the library.

| HTTP status | Meaning |
|---|---|
| 200 | Completed, including an empty face list and a `fail` or `review` verdict |
| 202 | A frame, drain, or job was accepted |
| 400 | Invalid JSON, or `metadata.status` is negative (see `error`) |
| 401 | Missing or wrong bearer token |
| 403 | Host-only operation |
| 404 | Unknown route |
| 500 | The SDK returned no result |

## Errors

A failed call has a negative `metadata.status` and an `error` object:

```json
{"code": "not_licensed", "message": "license is not active", "path": "/input", "retryable": false}
```

| Status | Name | `error.code` values | Meaning and what to do |
|---|---|---|---|
| -1 | Argument | `argument`, `no_face`, `not_found`, `conflict`, `template_incompatible` | The request is wrong for this operation: an unknown key or field, a missing image, no face where one is required, an unknown gallery or session, a duplicate write, or templates from different families. Fix the request |
| -2 | Buffer | | The output buffer passed to a named C function or `ix_face_best_shot` is too small. Call again with a larger buffer |
| -3 | Not open | | The library or context was closed or never opened |
| -4 | Not licensed | `not_licensed`, `license` | No active license, or the license tier does not include this operation. Check `getLicenseStatus` |
| -5 | Model | `model` | A model file is missing, damaged, or not covered by the grant. Check the model folder and `grant.json` |
| -6 | Inference | `inference`, `no_face` | The work could not be done. `model file or data key is missing` means the product type does not ship a model this operation needs |
| -7 | License | `license` | `activateLicense` refused the key; `getLicenseStatus().reason` says why (see [Licensing](licensing.md)) |
| -8 | Unsupported | `unsupported` | The operation or option is not part of this product type or platform |

An image that cannot be decoded is an `argument` error with the image's `path`. The SDK reads JPEG and PNG.

## Scores and thresholds

| Result | Range | Default decision | Notes |
|---|---|---|---|
| `similarityScore` (server, `server3.curve.1`) | 0 to 1, higher is a closer match | `pass` at 0.7 | Same person in our tests: 0.994. Different people: 0.09 |
| `similarityScore` (mobile and web, `mobile.v5`) | 0 to 1 | `pass` at 0.7 | Same person: 0.993. Different people: 0.12 |
| Presentation attack `score` | 0 to 1, probability the face is live | `pass` at 0.5 | Server and device. Tuned for live camera captures; see [capture](capture.md) |
| Deepfake `score` | 0 to 1, higher means more likely a deepfake | `pass` at 0.5 or lower | One combined score. `captureSource: camera` includes the frame check in that same score |
| Multi-frame liveness `score` | 0 to 1 | `pass` at 0.5 | Five or more frames |
| Quality `bestShot` | 0 to 1 | Kits auto-capture at 0.6, enroll at 0.4 or more | |
| Detection `confidence` | 0 to 1 | kept at `precision` 0.5 | Raise `precision` to drop small, unclear faces |

Raise the verification threshold to lower false accepts; lower it to lower false rejects. Set it per use: payments and account recovery deserve a higher threshold than photo tagging. Measure on your own population before going live.

## Templates

`extractFaceTemplate` returns `template.formatId` (`server3.identify.v1`, 512 values, or `mobile.v5`, 256 values) and the base64 `data`. Store templates with the `formatId` and `metadata.release`. Templates from one family cannot be compared with the other (`template_incompatible`). Recognition methods 1, 2, and 3 on servers use their own formats (`server1`, `server2`, `server3` with 256, 384, and 512 values). Keep one method per gallery.

## Galleries (server)

1. `createGallery` once.
2. `enrollFace` for each person, with an `idempotencyKey`.
3. `buildGalleryIndex`, then `publishGalleryIndex`. Searches use the published index; enrollments after publishing are searched after the next build and publish.
4. `identifyFace` returns the best candidates per probe face and a decision; `searchFaces` returns candidates only.

The mobile and web kits keep their own encrypted on-device gallery with the same operation names.

## Sessions (video)

`startSession` with `kind` and `eventFields`, then `submitFrame` per camera frame with `frameSequence` and `timestampMs`. Each face keeps a `trackId` while it stays in view (box overlap of 0.3 or more); a track ends after 10 frames without its face. `getBestShot` returns the highest-scoring frame per track when `faces.quality.bestShot` is in `eventFields`. A server keeps up to 64 sessions; a device keeps one. Only the models named by `eventFields` run on each frame.

Sessions recognize returning people. When a track starts, the SDK reads a template of the face and compares it with the people seen earlier in the session:

| Event | When | Fields |
|---|---|---|
| `trackStarted`, `trackEnded` | A face enters or leaves the view | `trackId`, `frameSequence` |
| `personNew` | A new track matches nobody seen earlier | `trackId`, `personId` |
| `personReturned` | A new track matches a person seen earlier | `trackId`, `personId`, `previousTrackId`, `similarity` |

Every face in a `submitFrame` result carries `trackId`, `personId`, and `visits`. Options in `startSession`: `reidentify` (default `true`; needs a recognition or full key and the recognition model) and `reidentifyThreshold` (default 0.7), and `trackMaxMissedFrames` (default 10). `effectiveConfig.reidentify` in the `startSession` result says whether re-identification is on. People are remembered until the session finishes.

```json
{"type": "personReturned", "frameSequence": 42, "trackId": "track-3", "personId": "person-1", "previousTrackId": "track-1", "similarity": 0.9531}
```

## Active liveness

The kits draw `actions` (default 3) challenges at random from `turn`, `look`, `circle`, `blink`, `smile`, and `mouth`, check the passive score on every frame, and confirm that the first and last frames show the same person. With a server, `startLivenessChallenge`, `submitLivenessFrame`, `finishLivenessChallenge`, and `verifyLivenessResult` run the same flow on the server and return a signed result token, valid for 10 minutes, that your backend verifies. Settings are under `liveness:` in `config.yaml`.

## Concurrency

A process runs one request at a time, across all of its contexts; calls from other threads wait. Each request uses `threads` CPU threads (default 2). To serve requests in parallel, run several processes behind a load balancer: a machine with N cores runs about N / `threads` processes at full speed. A process with more threads finishes a single request sooner; several processes with fewer threads give more requests per second. See [Deployment](deployment.md#sizing).
