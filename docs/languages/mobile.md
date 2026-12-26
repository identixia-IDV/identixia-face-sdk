# Mobile languages

On-device code loads the mobile library and calls the platform ABI or the named functions. Online packages call the server service in [frameworks/server.md](../frameworks/server.md).

| Language | Package in this release | Calls |
|---|---|---|
| Kotlin / Java | `lib/android/identixia-facesdk-android-core.aar`, `packages/android/FaceSdk.java` | `FaceSdk.open`, `execute`, `close` |
| Swift | `packages/swift/IdentixiaFaceSDK.swift` and the XCFramework | `open(config:)`, `execute(request:parts:)`, `close()` |
| Objective-C | `packages/objc/IdentixiaFaceSDK.h` and `.m` | the same three methods |
| Dart | `packages/flutter/lib/identixia_facesdk.dart` | platform channel `identixia_facesdk` |
| TypeScript | `packages/react-native/index.js` | native module `open`, `execute`, `close` |
| C# | `packages/maui/IdentixiaFaceSdk.cs` | the same `open` / `execute` / `close` |

`open` takes the pipeline id. Inspection uses `mobile.inspect.v1`. Local 1:1 uses `mobile.verify.v1`. Capture uses `mobile.capture.v1`. Presentation-attack score uses `mobile.pad.v1`.

```swift
let sdk = IdentixiaFaceSDK()
try sdk.open(config: [
    "pipeline": "mobile.verify.v1",
    "modelRoot": "identixia/models",
    "licenseRef": "host-default",
    "threads": 2,
    "device": "cpu",
])
```

The browser package source is `packages/wasm/index.js`. This release does not include a `.wasm` library.

The online client posts to `http://<host>:9470` with `Authorization: Bearer`.
