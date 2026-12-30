# SDK libraries

One library file exports both commercial surfaces: the platform ABI (`ix_face_create`, `ix_face_execute`, and the result readers) and the named functions in [exports/functions.md](exports/functions.md). `ix_face_abi_version` is `65536`.

## This release

Server libraries use ONNX Runtime. Android libraries use LiteRT. The iOS framework links TensorFlow Lite. Language packages and framework services are in `packages/` and `service/`.

| Target | Files |
|---|---|
| macos-arm64 | `lib/macos-arm64/libidentixia_face.dylib`, `libonnxruntime.1.dylib` |
| macos-x86_64 | `lib/macos-x86_64/libidentixia_face.dylib`, `libonnxruntime.1.dylib` |
| linux-x86_64 | `lib/linux-x86_64/libidentixia_face.so`, `libonnxruntime.so` |
| linux-aarch64 | `lib/linux-aarch64/libidentixia_face.so`, `libonnxruntime.so` |
| windows-x64 | `lib/windows-x64/identixia_face.dll`, `identixia_face.lib`, `onnxruntime.dll` |
| windows-arm64 | `lib/windows-arm64/identixia_face.dll`, `identixia_face.lib`, `onnxruntime.dll` |
| Android | `lib/android/identixia-facesdk-android-core.aar` with `arm64-v8a`, `armeabi-v7a`, and `x86_64` |
| iOS | `lib/ios/IdentixiaFaceSDK.xcframework` with device arm64 and a simulator slice for arm64 and x86_64 |

`include/identixia_face.h` declares both surfaces. Keep the ONNX Runtime library in the same folder as the server library. Android JNI names are `Java_com_identixia_FaceSdk_nativeOpen`, `nativeExecute`, `nativeSession`, `nativeActivate`, and `nativeClose`. The Android package also keeps the same libraries under `android/jni/<abi>/`.

The iOS framework carries the mobile models at `identixia/models`. The Android AAR carries them at `assets/identixia/models`. Server models stay in `models/`. The grant and the license sit beside the SDK folder.

These designed targets were not produced in this release: Linux armv7, Linux riscv64, Windows x86, Android x86, and WASM.

`FACE_MODEL_ROOT` is `models` for the server library. `licenseRef` for `ix_face_create` is the grant path. `ix_face_open` takes the models directory and the grant path. Named calls write the envelope into the caller's buffer.

## Release tree

```text
identixia-facesdk-2.0.4/
  include/identixia_face.h
  models/
  lib/macos-arm64/
  lib/macos-x86_64/
  lib/linux-x86_64/
  lib/linux-aarch64/
  lib/windows-x64/
  lib/windows-arm64/
  lib/android/identixia-facesdk-android-core.aar
  lib/ios/IdentixiaFaceSDK.xcframework
  packages/
  service/
  docs/
```
