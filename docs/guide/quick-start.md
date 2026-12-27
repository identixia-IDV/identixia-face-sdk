# Quick start

Every path below ends with the same call: detect faces, then verify that two photos show the same person. You need a license key; see [Licensing](licensing.md) for how to request one.

## HTTP service

1. Download the SDK files for your platform from `https://downloads.identixia.com/facesdk/2.0.1/`, or unpack the zip Identixia sent for your license. The tree holds `lib/<platform>/`, `models/`, `service/`, and `docs/`.
2. Put your `license.txt` and `grant.json` next to the SDK, or point `FACE_LICENSE` and `FACE_GRANT` at them.
3. Start the service:

```sh
export IDENTIXIA_LIBRARY=$PWD/lib/linux-x86_64/libidentixia_face.so
export FACE_MODEL_ROOT=$PWD/models
export FACE_TOKEN=change-me-to-a-long-random-secret
python3 service/face_service.py          # or the FastAPI, Express, Gin, ASP.NET Core, Spring Boot, or Laravel service
```

4. Call it:

```sh
IMG=$(base64 < face.jpg | tr -d '\n')
curl -s http://127.0.0.1:9470/api/face/v1/faces/detect \
  -H "Authorization: Bearer $FACE_TOKEN" -H "Content-Type: application/json" \
  -d "{\"schema\":\"ix.face/1\",\"operation\":\"detectFaces\",\"input\":{\"image\":{\"base64\":\"$IMG\"}}}"
```

```sh
curl -s http://127.0.0.1:9470/api/face/v1/faces/verify \
  -H "Authorization: Bearer $FACE_TOKEN" -H "Content-Type: application/json" \
  -d "{\"schema\":\"ix.face/1\",\"operation\":\"verifyFace\",\"input\":{
        \"probe\":{\"subject\":{\"image\":{\"base64\":\"$IMG\"}}},
        \"reference\":{\"subject\":{\"image\":{\"base64\":\"$(base64 < id.jpg | tr -d '\n')\"}}}}}"
```

The verify result holds `similarityScore.value` (0 to 1) and `decision.verdict` (`pass` or `fail`). Health checks are `GET /livez` and `GET /readyz` on port 9471.

## In-process (Python)

```python
from identixia_facesdk import FaceSDK            # packages/python in the SDK

sdk = FaceSDK("lib/linux-x86_64/libidentixia_face.so")
sdk.activate(open("license.txt").read())
ctx = sdk.open({"pipeline": "face.identity.method3.v1", "modelRoot": "models", "licenseRef": "grant.json", "threads": 4})
face, id_photo = open("face.jpg", "rb").read(), open("id.jpg", "rb").read()
result = sdk.execute(ctx, {"schema": "ix.face/1", "operation": "verifyFace",
                           "input": {"probe": {"subject": {"image": {"part": "probe"}}},
                                     "reference": {"subject": {"image": {"part": "reference"}}}}},
                     {"probe": face, "reference": id_photo})
print(result["result"]["decision"]["verdict"], result["result"]["similarityScore"]["value"])
sdk.close(ctx)
```

The same three calls (open, execute, close) exist in Node.js, Java, C#, Go, PHP, C++, and C; see [../languages/server.md](../languages/server.md). Open one context per pipeline and reuse it: opening loads models, executing does not.

## Android

`settings.gradle`:

```groovy
dependencyResolutionManagement {
    repositories {
        google(); mavenCentral()
        maven {
            url "https://maven.pkg.github.com/identixia-IDV/identixia-face-android"
            credentials { username = "<github user>"; password = "<token with read:packages>" }
        }
    }
}
```

`app/build.gradle`:

```groovy
implementation "com.identixia:face-ui:2.0.1"    // ready screens; brings com.identixia:face-kit and com.identixia:face-sdk-core
```

Put `config.yaml` (with `models.path` naming your model folder), `license.txt`, and `grant.json` in the app module. Download the edition's models from `https://downloads.identixia.com/facesdk/2.0.1/models/` or from the zip Identixia sent. The evaluation products show the Gradle task that copies them into the app's assets. Then:

```kotlin
FaceEngine.init(applicationContext)
val faces = FaceEngine.call("detectFaces", mapOf("input" to mapOf("image" to mapOf("base64" to jpegBase64))))
val match = FaceEngine.call("verifyFace", mapOf("input" to mapOf(
    "probe" to mapOf("subject" to mapOf("image" to mapOf("base64" to selfie))),
    "reference" to mapOf("subject" to mapOf("image" to mapOf("base64" to idPhoto))))))
```

`call` is a suspending function and throws `FaceError` on failure. Subclass `IdentixiaActivity` from `face-ui` for the complete camera interface.

## iOS and macOS

Xcode, File > Add Package Dependencies: `https://github.com/identixia-IDV/identixia-face-apple` from `2.0.1`. Add `IdentixiaFaceKit` (and `IdentixiaFaceUI` for the screens). Add `config.yaml`, `license.txt`, `grant.json`, and the models to the app bundle, and `NSCameraUsageDescription` to `Info.plist`. Download the models from `https://downloads.identixia.com/facesdk/2.0.1/models/` or from the zip Identixia sent.

```swift
import IdentixiaFaceKit

let engine = FaceEngine.shared
let faces = try await engine.call("detectFaces", ["input": ["image": ["base64": jpegBase64]]])
let match = try await engine.call("verifyFace", ["input": [
    "probe": ["subject": ["image": ["base64": selfie]]],
    "reference": ["subject": ["image": ["base64": idPhoto]]]]])
```

## Web

```bash
npm install @identixia/face-kit
```

```js
import { FaceEngine } from "@identixia/face-kit";

const engine = await FaceEngine.create({
  modelsUrl: "/identixia/models/", grantUrl: "/identixia/grant.json", licenseUrl: "/identixia/license.txt",
});
const photo = { bytes: new Uint8Array(await file.arrayBuffer()) };
const faces = await engine.call("detectFaces", { input: { image: photo } });
```

Download the models from `https://downloads.identixia.com/facesdk/2.0.1/models/`, then serve those files, `grant.json`, and the license from your site. See [Web](web.md) for builds, headers, and caching.

## Evaluation products

Each evaluation product runs without integration work. The service: `python3 app.py --port 9470` in the product folder, then open `http://127.0.0.1:9470`. Desktop: double-click the launcher; on macOS that opens the native Identixia application. Android: install the APK from `artifacts/`. iOS: run `xcodegen generate` and open the project. Browser: serve the folder over HTTPS or from `localhost`. Every app shows a splash while its models load.
