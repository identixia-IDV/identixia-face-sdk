# FAQ and troubleshooting

## Licensing

**The status says `wrong_device` after I moved the server.** Desktop and server keys are bound to one machine. Send the new machine's `getMachineCode` output for a new key.

**The status says `no_machine_id` in Docker.** The container has no machine id. Mount the host's: `-v /etc/machine-id:/etc/machine-id:ro`, and use a key that allows containers.

**The same key works in two apps.** It does not: an app key names package names or bundle ids, and another id gets `wrong_app`. List every id (debug and release variants too) when you request the key.

**Does the SDK contact a license server?** No. Activation and every check run offline.

**What happens when the key expires?** Operations fail with `not_licensed` and `getLicenseStatus().reason` is `expired`. Installing a renewed key takes effect immediately; no restart is needed.

## Results

**`compareFaces` fails with `template_incompatible`.** The templates come from different families: a phone template (`mobile.v5`) cannot be compared with a server template (`server3.identify.v1`). Extract both on the same side.

**An operation fails with `inference` and "model file or data key is missing".** The product type does not ship a model the operation needs, or the model folder is incomplete. Check `models.path` (or `modelRoot`) and that `catalog.json` and `catalog.sig` are present.

**Activation fails with `grant_locked`.** `grant.json` was not issued for this machine, app id, or domain. Use the grant that came with this license.

**`getFaceAttributes` fails with "unknown field".** The field is not offered on this platform. Eye state is `faces.attributes.eyesOpen` on devices and `faces.quality.eyesClosed` on servers. See [Editions](editions.md#mobile-attributes).

**A real person fails passive liveness.** Passive liveness is tuned for live camera selfies. Downloaded, scanned, or re-compressed photos score lower. Check the [capture guidelines](capture.md#liveness).

**No face is found.** The face may be smaller than `minFaceSize` (40 pixels), turned more than about 60°, or cut off by the frame. Lower `precision` to keep less clear faces.

**Scores changed after an upgrade.** `metadata.release` names the model set. Re-extract stored templates when the release changes the recognition model; thresholds in the release notes stay valid unless stated.

## Performance

**The first call is slow.** The first call to each operation loads its models (0.2 to 7 seconds on a server, depending on the model). Call `warmUp` at startup, or send one request per operation before taking traffic.

**More threads did not make it faster.** Past four threads, most models gain little on one request. For throughput, run more processes with 2 to 4 threads each. See [Deployment](deployment.md#sizing).

**The browser build is slow on one machine.** It may be running the `scalar` build: check `engine.variant`. Browsers without WebAssembly SIMD (very old Safari) fall back to it.

## Platforms

**Windows says a DLL is missing.** Install the Microsoft Visual C++ 2015–2022 Redistributable (x64 or arm64); the inference runtime needs it. Keep `identixia_face.dll` and `onnxruntime.dll` in the same folder.

**Linux says `GLIBC_2.28` not found.** The system is older than the supported minimum. Use Ubuntu 20.04, Debian 10, RHEL 8, or newer, or a container with one of them.

**macOS blocks the library.** Libraries downloaded through a browser are quarantined. Run `xattr -dr com.apple.quarantine <sdk folder>`, or distribute it inside your signed app.

**Android Studio cannot find `com.identixia` packages.** GitHub Packages needs a GitHub user and a token with `read:packages` in the repository credentials.

**The iOS app installs but does not open ("Untrusted Developer").** The app is signed with a development certificate. On the iPhone, open Settings > General > VPN & Device Management and trust the developer.
