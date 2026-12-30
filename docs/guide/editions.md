# Product types and operations

Identixia FaceSDK comes in three product types. Each type is a set of operations and the models they need, and each needs a license tier. Detection, landmarks, head pose, quality, and the licensing calls run under any active tier.

| Type | For | License tier |
|---|---|---|
| Full | Everything below | `full` |
| Liveness | Active liveness (randomized head-movement and expression challenges) and passive liveness (presentation-attack detection), plus deepfake and multi-frame liveness on servers | `liveness` |
| Recognition | 1:1 verification, 1:N identification with galleries, face attributes and age, and live tracking that recognizes a person who leaves and comes back | `recognition` |

An operation outside the type fails before any work with `unsupported`, or, when its models are missing, with `inference` and the message `model file or data key is missing`. An operation outside the license tier fails with `not_licensed` or `license`. `getLicenseStatus` lists the features and operations the key allows and the ones it denies; see [Licensing](licensing.md#license-status).

## Server

| Type | Operations | Models | Size |
|---|---|---|---|
| Liveness | `detectFaces`, `estimateHeadPose`, `getFaceLandmarks`, `assessFaceQuality`, `detectPresentationAttack`, `detectDeepfake`, `assessLiveness`, and the challenge calls `startLivenessChallenge`, `submitLivenessFrame`, `finishLivenessChallenge`, `verifyLivenessResult` | 30 | 0.54 GB |
| Recognition | `detectFaces`, `compareFaces`, `verifyFace`, `extractFaceTemplate`, `analyzeFaces`, `getFaceAttributes`, `estimateAge`, `getFaceLandmarks`, `estimateHeadPose`, `assessFaceQuality`, galleries (`createGallery`, `enrollFace`, `listEnrollments`, `removeEnrollment`, `buildGalleryIndex`, `publishGalleryIndex`, `getGalleryStatus`, `deleteGallery`, `searchFaces`, `identifyFace`), and sessions | 40 | 1.88 GB |
| Full | All of the above, plus `cropFace`, `runWorkflow`, `validateWorkflow` | 48 | 2.14 GB |

Sessions are `startSession`, `submitFrame`, `readSessionEvents`, `getBestShot`, `finishSession`, and `cancelSession`. Every type also has `getCapabilities`, `getLicenseStatus`, `activateLicense`, and `getMachineCode`.

The server library itself is 72–98 MB per platform plus a 27–35 MB inference runtime.

## Desktop, mobile, and browser (on device)

Desktop products use this table: the same operations and the same mobile models. The desktop license stays bound to the machine, and `getMachineCode` is included.

| Type | Operations | Models | Size |
|---|---|---|---|
| Liveness | `detectFaces`, `estimateHeadPose`, `getFaceLandmarks`, `assessFaceQuality`, `detectPresentationAttack`, `getFaceAttributes` (eyes open and smile, for the blink and smile challenges), and the kit's challenge flow | 15 | 24.0 MB |
| Recognition | `detectFaces`, `compareFaces`, `verifyFace`, `extractFaceTemplate`, `getFaceAttributes`, `estimateAge`, `getFaceLandmarks`, `estimateHeadPose`, `assessFaceQuality`, sessions, and the kit's on-device gallery | 16 | 25.7 MB |
| Full | All of the above | 20 | 39.7 MB |

Native library size per Android ABI: 11.5 MB (arm64-v8a), 9.2 MB (armeabi-v7a), 11.2 MB (x86_64), plus the 3.8–8.3 MB inference runtime. Google Play delivers one ABI per phone. Each WebAssembly build is 4.3–4.8 MB.

### Mobile attributes

`getFaceAttributes` on a device returns any of `age`, `gender`, `ethnicity`, `smile`, `eyesOpen`, `headwear`, `glasses`, `facialHair`, `hairType`, and `hairColor`. Request them as `faces.attributes.<name>`; only the requested models run. The type must carry the model: `eyesOpen` needs the eye model, `smile` the smile model, `age`, `gender`, and `ethnicity` the demographics model, and the rest the appearance model. A liveness key allows only `eyesOpen` and `smile`.

### Server attributes

`getFaceAttributes` and `analyzeFaces` on a server return `glasses`, `facialHair`, `hairColor`, `hairType`, `headwear`, `mask`, `emotion`, `gender`, `ethnicity`, `makeup`, `occlusion`, `age`, and `smile`. Eye state on a server is a quality measure: request `faces.quality.eyesClosed` from `assessFaceQuality` or `analyzeFaces`.

## Tracking and re-identification

Recognition and Full sessions recognize people, not only faces. When a new track starts, the SDK reads a template of the face (up to three tries on its first frames) and compares it with every person seen earlier in the session. A score at or above `reidentifyThreshold` (default 0.7) gives the track that person's `personId` and emits `personReturned` with the previous track and the score; otherwise the SDK creates a new person and emits `personNew`. Each face in a frame result carries `trackId`, `personId`, and `visits` (how many times that person has entered the view). Two faces in the same frame never share a person.

Set `reidentify: false` in `startSession` options, or `tracker.reidentify` in `config.yaml`, to keep track ids only. Liveness keys do not include sessions. See [API guide](api.md#sessions-video).

## Choosing a type

| You want to | Choose |
|---|---|
| Confirm a selfie matches an ID photo, with a liveness check | Full |
| Stop printed photos, screen replays, masks, and deepfakes at onboarding or login | Liveness |
| Recognize returning people from an enrolled list, count visitors, or estimate age | Recognition |
| Follow faces in video and know when the same person comes back | Recognition |
| Several of the above | Full |
