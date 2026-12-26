# Result structure

Every successful and failed operation uses one JSON object. Field names do not change between server and mobile. Pipeline and template format do.

## Versions

| Name | Current value | Rule |
|---|---|---|
| `schema` | `ix.face/1` | Required on every request and response. A new major (`ix.face/2`) may remove or rename fields. A later minor may add optional fields. Readers ignore unknown fields |
| ABI | `65536` (`1.0`) | High 16 bits are the major. `ix_face_create` requires major 1. A new minor may add optional struct tail fields. `struct_size` lets an older caller omit them |
| `metadata.release` | `face.2.0.0` | The SDK and model combination. A new release may change scores. It does not change `schema` by itself |
| `metadata.pipeline` | one id from [pipelines/server.yaml](pipelines/server.yaml) or [pipelines/mobile.yaml](pipelines/mobile.yaml) | The pipeline opened for the call. `/api/face/v1` is the HTTP major. A new pipeline major is a new id |
| template `formatId` | `server3.identify.v1` or `mobile.v5` | Compared before any similarity value is used. A mismatch is `template_incompatible` |
| similarity `scale` | `server3.curve.1` on the server, `mobile.v5` on the device | The number is meaningful only with its scale and direction |
| license | `IX2` / `IXMC2`, payload `"v": 2`, Ed25519 signature | License version 2. See [license.md](license.md) |
| model file | `ixm-envelope/2` | See [model-encryption.md](model-encryption.md) |

## Envelope

```json
{
  "schema": "ix.face/1",
  "operation": "detectFaces",
  "metadata": {
    "status": 0,
    "state": "completed",
    "executionId": "e1",
    "requestId": "r1",
    "timestamp": "2026-12-17T00:00:00Z",
    "release": "face.2.0.0",
    "pipeline": "face.analyze.v1"
  },
  "result": {},
  "error": null
}
```

`state` is `completed`, `partial`, `accepted`, or `error`.

`status` is `0` when the operation ran. That includes no face, a failed match, and a review decision. A negative `status` means the operation did not produce an evaluation. `result` is then null and `error` is set.

```json
{
  "schema": "ix.face/1",
  "operation": "verifyFace",
  "metadata": {"status": -31, "state": "error", "executionId": "e2", "timestamp": "2026-12-17T00:00:00Z"},
  "result": null,
  "error": {"code": "template_incompatible", "message": "template format does not match", "path": "/input/reference", "retryable": false}
}
```

## HTTP status

Used only by the server endpoints.

| HTTP | When |
|---|---|
| 200 | `completed` or `partial` |
| 202 | `accepted` |
| 400 | malformed JSON, or `operation` does not match the route |
| 401 | missing or wrong bearer token |
| 403 | license, purpose, or field denied, including a host-only operation |
| 404 | unknown route, or an unknown session, job, gallery, or capability id |
| 409 | revision or idempotency conflict |
| 410 | expired session or reference |
| 413 | body over the limit |
| 406 | the requested output form is not acceptable |
| 415 | content type is not JSON or multipart |
| 422 | unsupported operation, pipeline, or template |
| 429 | quota |
| 503 | worker unavailable |
| 504 | deadline. Honor `Retry-After` when it is present |
| 500 | unexpected failure with a redacted diagnostic |

## Common result fields

`decision` is `{verdict, policy, reason?}`. `verdict` is `pass`, `fail`, or `review`.

`similarityScore` is `{value, scale, direction}`. `direction` is `higher` when a larger value is a closer match. Omit the score when the caller did not request it. Do not invent a value when comparison did not run.

`boundingBox` is `{x, y, width, height}` in image pixels.

`faces[]` entries include `faceId` and only the fields the caller selected, plus identifiers the projection requires.

A result that lists faces also carries `orientation`: `NORMAL`, `CW_90`, `CW_180`, or `CW_270`. When the image as given has no face, the orientation network may turn it once and search again. `orientation` names that clockwise turn. Boxes and points are always in the pixels of the image as given.

Each detected face has `confidence`, `rawScore`, and `filterScore`. `rawScore` is the detector output. `confidence` is that score mapped through the face-size precision table and is compared with the `precision` option (0.5). `filterScore` is the false-detection filter and is compared with `filterThreshold` (0.5).

## Multiple faces

Every face in an image is processed, up to `maxFaces`. Recognition and presentation-attack calls default to 10 faces. Server detection, landmarks, pose, quality, and attributes default to 50. Server age and every mobile call default to 10. `faceSelection: "largest"` keeps only the largest face. Face ids follow detection order in each image.

| Operation | Per-face result | Top-level result |
|---|---|---|
| `detectFaces`, `getFaceLandmarks`, `estimateHeadPose`, `assessFaceQuality`, `getFaceAttributes`, `analyzeFaces` | one `faces[]` entry per face | `orientation` |
| `estimateAge` | `faces[].estimatedAgeYears` | `estimatedAgeYears` of the largest face |
| `verifyFace`, `compareFaces` | `faces.probe[]`, `faces.reference[]`, and `pairs[]` with `probeFaceId`, `referenceFaceId`, `similarityScore`, and on verify a `verdict` | the best pair: `similarityScore`, `probeFaceId`, `referenceFaceId`, and on verify `decision` |
| `searchFaces`, `identifyFace` | `faces[]` with `candidates` and, on identify, `decision` | `candidates` and `probeFaceId` of the probe face with the highest top score |
| `detectPresentationAttack` | `faces[]` with `score` and, on the server, `decision` | `score`, `decision`, and `faceId` of the largest face |

`extractFaceTemplate` and `enrollFace` use the largest face. `detectDeepfake` scores the crop of the largest face with the face model and, for `captureSource: "camera"`, the whole image with the frame model. Each model reports the probability that the image is real, from 0 to 1, and `score` is the lower of the models that ran. The verdict is `pass` at 0.5 or above. `mode: "face"` or `mode: "frame"` runs one model only.

## Galleries

A gallery holds templates from one recognition method and has a revision `rN` that increases on every enroll, remove, and publish. `enrollFace` takes `subjectId` and an optional `templateId`. Enrolling an existing `templateId` replaces it. `expectedRevision`, when sent, must equal the current revision or the call fails with `conflict`. An unknown gallery fails with `not_found`. A gallery created under one method rejects probes from another with `template_incompatible`.

## Quality

Quality method 1, the server default, returns `method`, `bestShot`, `blurriness`, `overexposure`, `underexposure`, `eyesClosed` (`left`, `right`), `occludedZones` (zone numbers 0 to 23), and `angles` (`yaw`, `pitch`, `roll`). Quality method 2 returns `method`, `blur`, `brightness`, and `noise`. `faces.quality` returns every measure of the method. A `faces.quality.<measure>` field (`bestShot`, `blurriness`, `exposure`, `eyesClosed`, `occludedZones`, `angles`, `blur`, `brightness`, `noise`, or `sharpness`) runs only that measure's model and returns `method` and that key. `attributes.age` is the age in years from the estimateAge model. `attributes.gender` and `attributes.ethnicity` are `{value, score}`. `attributes.smile` is `{value, score}`, where score is the emotion model's happiness probability.

The macOS arm64 library in this release fills these result fields: detection `faceId`, `boundingBox` (`x`, `y`, `width`, `height`), `confidence`, `rawScore`, `filterScore`, and `orientation`; 29 landmarks with presence; `headPose` yaw, pitch, and roll in degrees (`poseMethod` 1 or 2); estimated age; quality method 1 or 2; and the attribute named in `fields`. `getFaceAttributes` and `analyzeFaces` run only the models those fields name. `fields: ["faces.attributes.gender"]` runs detection and the gender model. `fields: ["faces.estimatedAgeYears", "faces.attributes.gender"]` runs detection, age, and gender. It does not run glasses, emotion, ethnicity, or the other attributes. The library also fills crop size, the method-4 template, similarity and the verify decision for every face pair, gallery revisions and candidates, presentation-attack scores for every face, deepfake scores, and the workflow envelopes.

Head pose angles use one convention on every library and pose method, in degrees from the camera's point of view of an unmirrored image. `yaw` is positive when the person turns their head to their own left, so the face points toward the right edge of the image, and negative when they turn to their own right. A selfie preview is usually mirrored: there, a positive yaw moves the face toward the left edge of the screen, the same side as the person's left hand. `angles` in quality method 1 follows the same convention.

The mobile library fills detection with the same box and score fields and `orientation`; `mobile.29` landmarks with presence; `estimatedAgeYears`; the attributes `age`, `gender`, `ethnicity`, `smile`, `eyesOpen` (`left`, `right`, each `value` and `openness`), `headwear`, `glasses`, `facialHair`, `hairType`, and `hairColor`; `headPose`; quality `bestShot` and `occludedZones`, each from its own network and run only when named; the 256-value `mobile.v5` template, similarity, and the verify decision at 0.7 for every face pair; and the presentation-attack score for every face.

## Sessions

`startSession` takes `eventFields`, any of the per-face fields above. `submitFrame` detects faces, keeps each face's `trackId` while its box overlaps the previous frame's (IoU 0.3 or more), and returns every face with `trackId`, `boundingBox`, `confidence`, and the `eventFields` values. Only the models those fields name run on each frame. A track ends after `trackMaxMissedFrames` frames without its face (default 10). `readSessionEvents` returns `trackStarted`, `frame`, `trackEnded`, and `sessionFinished` events in `eventSequence` order; the newest 256 are kept. With `faces.quality.bestShot` in `eventFields`, `getBestShot` returns the frame where each track scored highest, and `ix_face_best_shot` copies that face crop. The server keeps up to 64 sessions; mobile keeps one.
