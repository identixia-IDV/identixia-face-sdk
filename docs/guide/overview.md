# Overview

## What the SDK does

| Capability | Operations | Where it runs |
|---|---|---|
| Face detection | `detectFaces` finds every face, with a box, confidence, and photo orientation. Up to 50 faces per photo. | Everywhere |
| Landmarks and head pose | `getFaceLandmarks` (29 points: `server.29` on servers, `mobile.29` on devices), `estimateHeadPose` (yaw, pitch, roll) | Everywhere |
| Quality | `assessFaceQuality`: best-shot score, blur, exposure, eyes closed, occlusion, angles | Everywhere |
| Attributes and age | `getFaceAttributes`, `estimateAge`, and on servers `analyzeFaces` (many attributes in one call) | Everywhere |
| 1:1 verification | `extractFaceTemplate`, `compareFaces`, `verifyFace` | Everywhere |
| 1:N identification | Galleries (`createGallery`, `enrollFace`, `searchFaces`, `identifyFace`, ...) on servers; an on-device gallery in the mobile and web kits | Servers; kits on devices |
| Passive liveness | `detectPresentationAttack` rejects printed photos, screens, and masks from one image | Everywhere |
| Deepfake detection | `detectDeepfake` scores generated or swapped faces | Servers |
| Multi-frame liveness | `assessLiveness` on five or more frames | Servers |
| Active liveness | Randomized challenges (turn, look, circle, blink, smile, open mouth) with a passive check on every frame | Kits on devices and browsers; servers verify the signed result |
| Tracking and best shot | Sessions (`startSession`, `submitFrame`, `getBestShot`, ...) keep a `trackId` per face across video frames and a `personId` per person: a person who leaves and comes back is recognized (`personReturned`) | Everywhere |
| Workflows and batches | `runWorkflow`, `processBatch`, asynchronous jobs | Servers |

## How it is delivered

| Delivery | Contents | For |
|---|---|---|
| Native SDK files | Libraries for macOS (arm64, x86_64), Linux (x86_64, aarch64), Windows (x64, arm64), Android (arm64-v8a, armeabi-v7a, x86_64), iOS (device and simulator), and WebAssembly; the C header; bindings for Python, Node.js, Go, Java, C#, PHP, C++, Swift, Objective-C, Dart, and more; sealed models. Download from `https://downloads.identixia.com/facesdk/2.0.1/` or from the zip Identixia sends for the license | Any integration |
| HTTP service | A ready service with the same routes in FastAPI, Express, Gin, ASP.NET Core, Spring Boot, and Laravel | Server deployments |
| Android packages (Maven) | `com.identixia:face-sdk-core`, `com.identixia:face-kit` (engine, camera capture, gallery, active liveness), `com.identixia:face-ui` (ready screens) | Android apps |
| Apple packages (Swift Package Manager) | `IdentixiaFaceKit` and `IdentixiaFaceUI` | iOS and macOS apps |
| Web packages (npm) | `@identixia/face-kit` and `@identixia/face-ui` with four WebAssembly builds | Browser apps |
| Evaluation products | Ready-to-run products in three types (Full, Liveness, Recognition): a web service, desktop apps, browser apps, and mobile apps for Android, iOS, Flutter, React Native, Ionic, Capacitor, and .NET MAUI | Trying the SDK before integrating |

## Architecture

Every surface takes the same JSON envelope:

```json
{"schema": "ix.face/1", "operation": "compareFaces", "input": {...}, "options": {...}, "fields": [...]}
```

and returns:

```json
{"schema": "ix.face/1", "operation": "compareFaces", "metadata": {"status": 0, "state": "completed", ...}, "result": {...}, "error": null}
```

- **Server family.** The service runs the server models (larger, more attributes, several methods per task). It is an HTTP API. Requests can also go straight into the library through the C ABI or a language binding.
- **Mobile family.** Desktops, Android, iOS, and the browser run the mobile models (small and fast) on the device. The desktop product is a local application: on macOS the native SwiftUI app, on Windows and Linux an application window. Photos never leave the device.
- **Device and server together.** Your app can also detect faces on the device and send selected requests to your own Identixia server, for example to run deepfake checks or search a large gallery. The evaluation apps are standalone; connecting them to a server is part of your integration.

The two families produce different templates (`server3.identify.v1` with 512 values; `mobile.v5` with 256 values). A template can only be compared with templates from the same family; mixing them returns `template_incompatible`.

## Models

Models ship as sealed `.ixm` files: encrypted, compressed, signed, and readable only by the SDK that holds the matching data key. Each product type carries only the models it needs; see [Product types](editions.md) for sizes. Point the SDK at the model folder with `modelRoot` (C ABI), `models.path` (`config.yaml`), or `modelsUrl` (web).

## Security and privacy

- Inference runs entirely on the machine that holds the SDK. Nothing is sent to Identixia.
- Templates are numeric vectors. They cannot be turned back into a photo, but they are biometric data in most jurisdictions; store them encrypted and with the consent your law requires.
- The license check is offline. Keys are signed with Ed25519; the library holds only the public key. See [Licensing](licensing.md).
