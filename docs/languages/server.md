# Server languages

A language binding loads the SDK library from [sdk-libraries.md](../sdk-libraries.md) and calls either the platform ABI in [exports/server.md](../exports/server.md) or the named functions in [exports/functions.md](../exports/functions.md).

`open` calls `ix_face_abi_version`, then `ix_face_create`. `execute` calls `ix_face_execute` and reads `ix_face_result_json`. `close` calls `ix_face_destroy`. A named call opens with `ix_face_open` and invokes one function per commercial operation.

The library folder is `lib/<platform>-<abi>/`. Download it from `https://downloads.identixia.com/facesdk/2.0.1/lib/<platform>/`, together with the matching runtime library, `models/`, and `packages/`. ABI major must be 1 (`65536`). Image bytes are request parts. A JSON `base64` field is decoded into a part before `execute`.

## Python — `identixia-facesdk`

`packages/python/identixia_facesdk.py` loads the host library. `FaceSDK.open`, `execute`, and `close` are the usable methods. `packages/python/identixia_facesdk_api.py` posts to the service and does not load the library.

## Node.js — `@identixia/facesdk-native`

`packages/node` exports `load`. The macOS arm64 addon is `packages/node/macos-arm64/facesdk_native.node`. It exports `abiVersion`, `open`, `execute`, `sessionPush`, `sessionPoll`, `activate`, and `close`. `packages/node/facesdk_api.js` posts to the service.

## Java — `com.identixia:facesdk-native`

`packages/java/identixia-facesdk.jar` calls JNI `Java_com_identixia_FaceSdk_nativeOpen`, `nativeExecute`, `nativeSession`, `nativeActivate`, and `nativeClose`. Load the server library with `java.library.path` set to that ABI folder.

## C# — `Identixia.FaceSDK.Native`

`packages/csharp/FaceSdk.cs` declares the platform `ix_face_*` exports. `FaceSdk.Open`, `Execute`, `Activate`, and `Close` wrap them.

## C++ — `Identixia::FaceSDK`

`packages/cpp/identixia_facesdk.hpp` wraps `ix_face_create`, `ix_face_execute`, and `ix_face_destroy`.

## Go — `github.com/identixia-IDV/facesdk-go/native`

`packages/go/native/facesdk.go` uses cgo. `Open`, `Execute`, `Activate`, and `Close` are the usable functions.

## PHP — `identixia/facesdk-native`

`packages/php/FaceSdk.php` binds the platform exports through FFI. `FaceSdk::open`, `execute`, `activate`, and `close` are the usable methods.

## C

Call the exports in [exports/server.md](../exports/server.md) directly.

The HTTP client posts the commercial routes and omits `warmUp`, `getLicenseStatus`, `activateLicense`, and `getMachineCode`. Those four stay on the host.
