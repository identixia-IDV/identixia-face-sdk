# Release notes

## 2.0.4

### Changed

- **Model names.** Shipped models use neutral names such as `recognition/recognition-s3.ixm`. The names no longer describe the source models.
- **Sealed catalog.** Each product ships `models/catalog.ixm`. The readable catalog, its signature, and the sidecar JSON files are not included.
- **License checks.** A Docker host reports `docker_denied` before `platform_denied`. A grant that does not open returns `grant_locked` and leaves an already active license in place. A liveness key with no permission list allows eye and mouth attributes.
- **Server memory.** The server library releases its decrypted copy of a model after the runtime has loaded it.

## 2.0.0

### New

- **WebAssembly.** The mobile engine runs in browsers in four builds (`simd`, `scalar`, `simd-mt`, `mt`), with the npm packages `@identixia/face-kit` and `@identixia/face-ui`, an encrypted in-browser gallery, best-shot capture, tracking, and active liveness.
- **Product types.** Three types on every platform, each carrying only its models: Full; Liveness (active and passive); and Recognition (recognition, attributes, and tracking).
- **Re-identification in tracking.** Sessions give each person a `personId`. A person who leaves the view and comes back keeps their id, with a `personReturned` event; `visits` counts their entries.
- **Permissions in the license status.** `getLicenseStatus` lists the features and operations the key allows, and the operations it denies.
- **Cross-platform mobile.** Evaluation apps for React Native, Ionic, Capacitor, and .NET MAUI, next to Android, iOS, and Flutter. They share one workspace and call the native library on the device through a small bridge.
- **License format 2.** Keys are signed with Ed25519, so the library holds no secret that could issue keys. Desktop and server keys bind to a hashed machine id and refuse machines without one. Android keys bind to package names, iOS keys to bundle ids, and web keys to domains. Keys can allow or deny containers and virtual machines and limit concurrent processes. Seventeen precise rejection reasons.
- **Faster devices.** Android, iOS, and WebAssembly run the models through XNNPACK: on-device verification and presentation-attack detection are substantially faster than in 1.x on the same hardware class.
- **Thread setting.** `threads` (1 to 64) now sets the inference threads on every platform; the HTTP services read `FACE_THREADS`.
- **Packages.** Maven (`com.identixia:face-sdk-core`, `com.identixia:face-kit`, `com.identixia:face-ui`), Swift Package Manager (`IdentixiaFaceKit`, `IdentixiaFaceUI`), and npm (`@identixia/face-kit`, `@identixia/face-ui`).

### Changed

- 1.x keys (`IX1.`) are refused with `license_version`. Request 2.0 keys with the new machine codes (`IXMC2.`).
- The Windows x64 library no longer needs MinGW runtime DLLs.

### Platform minimums

Linux glibc 2.28, Windows 10, macOS 13.3, Android 7.0 (API 24), iOS 16. See [System requirements](requirements.md).

### Known limits

- Deepfake detection, multi-frame liveness, workflows, batches, and server galleries run on servers only.
- One process runs one request at a time; scale with processes.
