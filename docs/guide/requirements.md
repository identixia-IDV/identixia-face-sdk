# System requirements

## Servers

| Platform | Processor | Minimum OS | Runtime files |
|---|---|---|---|
| Linux x86_64 | 64-bit Intel or AMD | glibc 2.28 or newer: Ubuntu 20.04, Debian 10, RHEL/Rocky/Alma 8, Amazon Linux 2023 | `libidentixia_face.so`, `libonnxruntime.so.1` |
| Linux aarch64 | ARMv8-A (Graviton, Ampere, Raspberry Pi 4/5 64-bit) | glibc 2.28 or newer | same |
| Windows x64 | 64-bit Intel or AMD | Windows 10 or Windows Server 2016 | `identixia_face.dll`, `onnxruntime.dll`, and the Microsoft Visual C++ 2015–2022 Redistributable |
| Windows arm64 | Snapdragon X and other ARM64 PCs | Windows 11 on Arm | same |
| macOS arm64 | Apple silicon | macOS 13.3 | `libidentixia_face.dylib`, `libonnxruntime.1.dylib` |
| macOS x86_64 | Intel | macOS 13.3 | same |

Containers: any Linux image with glibc 2.28 or newer. Alpine (musl) is not supported; use a Debian or Ubuntu slim image. See [Deployment](deployment.md#containers) for the license mount.

### Memory and disk

| Type | Disk for models | Memory per process: peak, then steady (measured) |
|---|---|---|
| Full | 2.1 GB | 4.2 GB, then 2.5 GB |
| Liveness | 0.5 GB | 1.8 GB, then 1.8 GB |
| Recognition | 1.9 GB | 4.4 GB, then 3.0 GB |

The peak happens once, while the heaviest licensed models (usually recognition method 3) are prepared on first use. Steady memory depends on **which recognition method** the process keeps open; see the [Performance report](performance.md#server-memory) for peak, steady, and per-face template size for every method. Give each process at least the peak for the methods you enable, or load models at startup one process at a time. A Recognition or Full deployment with method 3 needs 8 GB of RAM for one process; method 1 or 2 needs far less; Liveness needs 4 GB. Models are read only when they are loaded, so disk speed affects startup, not request time. Server galleries add about 1.0 KB, 1.5 KB, or 2.0 KB per enrolled person for recognition methods 1, 2, or 3.

## Desktops

Desktop products use the same platforms as the table above, and the mobile models rather than the server models. The runtime is the mobile library for that computer. Model sizes are the on-device sizes listed with the phone and browser products.

### Processors

x86-64 or ARMv8-A. The SDK uses AVX2, AVX-512, or NEON when the processor has them. No GPU is needed. Measured speed and sizing examples are in the [Performance report](performance.md); one request uses `threads` cores (default 2).

## Android

| Item | Requirement |
|---|---|
| Android version | 7.0 (API 24) or newer |
| ABIs | arm64-v8a, armeabi-v7a, x86_64 (emulators) |
| Memory | 2 GB RAM or more; a Full-type app with every model loaded typically uses about 380 MB |
| Camera | Front camera, 640 × 480 or better, for capture and liveness |
| Build | Android Gradle Plugin 8, Kotlin 2.0 or newer, Java 17 |

## iOS and macOS apps

| Item | Requirement |
|---|---|
| iOS | 16.0 or newer, iPhone 8 or newer (arm64) |
| macOS app | macOS 13.3 or newer |
| Simulator | arm64 and x86_64 |
| Build | Xcode 15 or newer (Swift 5.9 tools) |
| Camera | Front camera; the app needs `NSCameraUsageDescription` |
| Memory | A Full-type app with every model loaded typically uses about 320 MB on current iPhones |

## Browsers (WebAssembly)

| Build | Needs | Browsers |
|---|---|---|
| `simd` (default) | WebAssembly SIMD | Chrome and Edge 91+, Firefox 89+, Safari 16.4+, Chrome for Android 91+, iOS Safari 16.4+ |
| `scalar` | WebAssembly | Every browser of the last five years |
| `simd-mt`, `mt` (opt-in) | SharedArrayBuffer and cross-origin isolation (COOP and COEP headers) | Same as above, on pages served with the headers |

The page must be served over HTTPS (or from `localhost`) for camera access. The models for a product type are downloaded once and kept in the browser cache. See [Web](web.md).

## Network

Standalone apps and the SDK need no network connection: inference and license checks are offline. Combined apps need a connection to your server. The HTTP service listens on the port you choose (9470 by default in the service, 9470 in evaluation products).
