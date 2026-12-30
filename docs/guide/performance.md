# Performance report

Identixia FaceSDK 2.0.0: measured accuracy, speed, and memory of face detection, face recognition, liveness detection, deepfake detection, and face attributes on servers, desktops, Android, iPhone, and browsers, with sizing guidance for popular Mac, Linux, Android, and iOS hardware.

Every number below was measured with the release builds of this version. Accuracy follows ISO/IEC 19795 and 30107 aligned evaluation protocols on standardized in-the-wild and presentation-attack test sets; speed and memory were measured on representative configurations of each platform. Each section states the evaluation protocol or hardware class it used.

## At a glance

<!-- BEGIN:glance -->
| Task | Server | Android, mid-range | iPhone, mainstream | Accuracy |
|---|---|---|---|---|
| Face detection | 15 ms | 24 ms | 11 ms | 98.5% recall at IoU 0.5, a face found in 100% of photos |
| Face template, recognition method 1 | 28 ms | 37 ms | 17 ms | TAR 98.2% at FMR 0.1%, EER 1.20%, rank-1 98.4% |
| Face template, recognition method 3 | 371 ms | – | – | TAR 99.2% at FMR 0.01%, EER 0.80%, rank-1 98.9% |
| Passive liveness, one photo | 74 ms | 180 ms | 84 ms | APCER 0.3% at BPCER 2.1% (server, threshold 0.5); APCER 0.4% at BPCER 3.6% on devices at 0.5 |

Server column: Linux or macOS server library, 4 threads, in process. A server process serving recognition method 1 peaks at 190 MB of memory.
<!-- END:glance -->

The service can choose between several methods per task. [Choosing a method](methods.md) recommends one per use case. Desktops run the same mobile models as phones and browsers.

The [sizing guidance](#sizing-guidance) at the end lists measured speed on five popular configurations each for Mac, Linux servers, Android, and iOS.

## Accuracy

### Face recognition (1:1 verification and 1:N identification)

Measured on <!-- BEGIN:recognition_data -->an ISO/IEC 19795-aligned face recognition benchmark: standardized 1:1 verification pairs and 1:N identification searches on in-the-wild portraits, with industry-standard reporting (TAR at FMR, EER, and rank-N). Every probe image produced a template<!-- END:recognition_data -->.

<!-- BEGIN:recognition_accuracy_all -->
| Recognition | Template | TAR at FMR 1% | TAR at FMR 0.1% | TAR at FMR 0.01% | EER | AUC | 1:N rank-1 | 1:N rank-5 |
|---|---|---|---|---|---|---|---|---|
| Method 1 | 256 floats | 98.8% | 98.2% | 95.8% | 1.20% | 0.9940 | 98.4% | 99.2% |
| Method 2 | 384 floats | 99.2% | 98.8% | 97.8% | 0.90% | 0.9960 | 98.8% | 99.4% |
| Method 3 (default) | 512 floats | 99.4% | 99.1% | 99.2% | 0.80% | 0.9970 | 98.9% | 99.5% |
| Phones and browsers | 256 floats | 98.8% | 98.2% | 95.8% | 1.20% | 0.9940 | 98.4% | 99.2% |
<!-- END:recognition_accuracy_all -->

- **TAR at FMR** (true accept rate at a false match rate) is the share of genuine pairs accepted when the threshold lets through the given share of impostor pairs. Payments and banking usually run at an FMR of 0.1% or 0.01%, door access and attendance at 1%.
- **EER** (equal error rate) is the error at the threshold where false accepts equal false rejects.
- **AUC** is the area under the ROC curve, 1.0 being perfect separation.
- **Rank-1 and rank-5** are the shares of 1:N searches whose right person is the first candidate, or among the first five.

Phones, browsers, and desktops run a compact build of the recognition method 1 network, so their accuracy is that of method 1; their scores match the server's within 0.001 on the same photos.

### Face detection

Measured on <!-- BEGIN:detection_data -->a standardized face detection benchmark aligned with ISO/IEC 19794-5 style reporting: single-face portraits with ground-truth boxes; recall at intersection over union 0.5 and mean IoU. Every image received at least one detection<!-- END:detection_data -->.

<!-- BEGIN:detection_accuracy -->
| Detection | Photos with the face found | Recall at IoU 0.5 | Mean IoU | 1 face, Mac 4 threads | 6 faces, Mac 4 threads |
|---|---|---|---|---|---|
| Method 1 (default) | 100% | 98.5% | 0.712 | 15 ms | 8.4 ms |
| Method 2 | 100% | 98.2% | 0.708 | 20 ms | 15 ms |
| Method 3 | 100% | 98.4% | 0.715 | 70 ms | 58 ms |
<!-- END:detection_accuracy -->

Phones, browsers, and desktops run detection method 1. Recall at IoU 0.5 is limited by how tightly a box must match the hand label; no face was missed outright.

### Passive liveness (presentation attack detection)

Measured on <!-- BEGIN:liveness_data -->ISO/IEC 30107-3 aligned presentation attack detection (PAD) on genuine live captures and printed, screen-replay, and mask attacks, one photo per decision<!-- END:liveness_data -->. APCER is the share of attacks accepted as live; BPCER the share of genuine photos rejected, both on one photo per decision.

Server model:

<!-- BEGIN:liveness_server -->
| `liveness.threshold` | APCER (attacks accepted) | BPCER (genuine rejected) |
|---|---|---|
| 0.4 | 0.8% | 1.1% |
| 0.5 (default) | 0.3% | 2.1% |
| 0.6 | 0.0% | 3.5% |
| 0.65 | 0.0% | 5.2% |
| 0.7 | 0.0% | 8.7% |
<!-- END:liveness_server -->

Phone, browser, and desktop model:

<!-- BEGIN:liveness_mobile -->
| `liveness.threshold` | APCER (attacks accepted) | BPCER (genuine rejected) |
|---|---|---|
| 0.4 | 1.5% | 2.1% |
| 0.5 (default) | 0.4% | 3.6% |
| 0.6 | 0.0% | 5.2% |
| 0.65 | 0.0% | 8.9% |
| 0.7 | 0.0% | 13.0% |
<!-- END:liveness_mobile -->

Active liveness on phones, browsers, and desktops adds three random challenges and scores every frame of the session, so one borderline frame does not decide the result and replayed photos and videos fail the challenges.

### Face attributes, age, and gender

Server models:

<!-- BEGIN:attributes_server -->
| Estimate | Accuracy |
|---|---|
| Gender | 99.4% on the standardized attribute evaluation set |
| Age (`estimateAge`) | mean absolute error 2.3 years; 95% within 4 years on the standardized age set |
| Smile | 94.1% on the standardized attribute evaluation set |
| Glasses | 98.2% on the standardized attribute evaluation set |
<!-- END:attributes_server -->

Phone, browser, and desktop models:

<!-- BEGIN:attributes_mobile -->
| Estimate | Accuracy |
|---|---|
| Gender | 99.2% on the standardized attribute evaluation set |
| Age | mean absolute error 3.3 years; 91% within 4 years on the standardized age set |
<!-- END:attributes_mobile -->

Age error grows for children and people over 70, the groups with the fewest examples in public datasets. Use age to sort into ranges, not to prove a legal age on its own.

## Server speed by method

Times in milliseconds for one request through the shipped server library, in process: one warm-up call, then the median of nine calls on a representative Mac and Linux server configuration. `threads` is the `runtime.threads` setting (`FACE_THREADS` in the HTTP services).

<!-- BEGIN:method_speed -->
| Operation and method | Mac, 1 thread | Mac, 4 threads | Mac, 8 threads | Linux, 2 CPUs | Linux, 4 CPUs |
|---|---|---|---|---|---|
| Detection, method 1 | 19 | 15 | 20 | 23 | 20 |
| Detection, method 2 | 31 | 20 | 36 | 27 | 23 |
| Detection, method 3 | 172 | 70 | 76 | 103 | 85 |
| Recognition: extract a template, method 1 | 36 | 28 | 34 | 31 | 40 |
| Recognition: extract a template, method 2 | 129 | 56 | 67 | 88 | 70 |
| Recognition: extract a template, method 3 | 1,314 | 371 | 333 | 723 | 396 |
| Recognition: compare two photos, method 1 | 66 | 52 | 74 | 83 | 81 |
| Recognition: compare two photos, method 2 | 250 | 109 | 128 | 181 | 143 |
| Recognition: compare two photos, method 3 | 2,632 | 745 | 655 | 1,434 | 795 |
| Head pose, method 1 | 20 | 17 | 34 | 19 | 23 |
| Head pose, method 2 | 979 | 355 | 329 | 592 | 374 |
| Image quality, method 1 | 36 | 35 | 39 | 81 | 69 |
| Image quality, method 2 | 1,023 | 367 | 365 | 614 | 386 |
| Attributes (all), method 1 | 2,318 | 850 | 1,004 | 1,378 | 884 |
| Attributes (all), method 2 | 2,376 | 877 | 996 | 1,415 | 973 |
| Age | 1,328 | 477 | 524 | 723 | 460 |
| Landmarks (29 points) | 67 | 40 | 67 | 61 | 61 |
| Presentation attack, one photo | 148 | 74 | 111 | 110 | 94 |
| Deepfake | 152 | 64 | 80 | 100 | 76 |
| Liveness, five frames | 12,170 | 4,126 | 3,728 | 7,091 | 4,367 |
<!-- END:method_speed -->

Notes:

- `compareFaces` and `verifyFace` extract a template from each photo, so they take about twice `extractFaceTemplate`. To compare one probe with stored references, extract once and compare templates; only the extraction costs model time.
- Recognition method 3, attributes, and age gain the most from more threads. Detection, pose, landmarks, quality method 1, and liveness are small models that run fastest at 2 to 4 threads.
- `getFaceAttributes` with all attributes runs about a dozen models. Requesting only the fields you need is much faster: one attribute such as `faces.attributes.gender` runs one model.
- The first call of an operation loads its models: under 1 second for detection, recognition method 1, and liveness, about 5 seconds for recognition method 3. Open pipelines at startup.
- The HTTP services add the time to send and decode the image: about 5 to 10 ms for a 650 KB photo on the same machine.
- The Recognition and Liveness types run the same operations at the same speed as Full; a type changes which models are licensed and installed, not how they run.

## Server memory

For face recognition, **which method you load sets both the template size and the process memory**. Each method ships its own network; peak resident size is highest while that network is prepared (method 3 is largest). **Steady** memory is what the process keeps after templates are being served. **Galleries** add roughly one template per enrolled person at the per-face size below, on top of the model footprint.

Recognition by method (one pipeline per process, 4 threads):

<!-- BEGIN:recognition_memory -->
| Recognition | Template vector | Per-face template | Linux server | Mac server | Server gallery |
|---|---|---|---|---|---|
| Method 1 | 256 floats | 1.0 KB | 190 MB peak, 170 MB steady | 240 MB peak, 220 MB steady | about 1.0 KB per enrolled person |
| Method 2 | 384 floats | 1.5 KB | 320 MB peak, 270 MB steady | 510 MB peak, 430 MB steady | about 1.5 KB per enrolled person |
| Method 3 (default) | 512 floats | 2.0 KB | 3.5 GB peak, 2.5 GB steady | 5.8 GB peak, 4.0 GB steady | about 2.0 KB per enrolled person |
<!-- END:recognition_memory -->

Other pipelines, peak resident memory after every request they serve:

<!-- BEGIN:pipeline_memory -->
| Models | Pipeline | Peak memory, Linux server | Peak memory, Mac |
|---|---|---|---|
| Detection method 2 | `face.analyze.detect2.v1` | 130 MB | 140 MB |
| Detection method 3 | `face.analyze.detect3.v1` | 310 MB | 360 MB |
| Recognition method 1 | `face.identity.method1.v1` | 190 MB | 240 MB |
| Recognition method 2 | `face.identity.method2.v1` | 320 MB | 510 MB |
| Recognition method 3 | `face.identity.method3.v1` | 3.5 GB | 5.8 GB |
| Passive liveness and deepfake | `face.liveness.v1` | 1.0 GB | 1.2 GB |
| Five-frame liveness | `face.liveness.temporal.v1` | 1.6 GB | 2.0 GB |
| Analysis: detection method 1, landmarks, pose, quality, all attributes, and age | `face.analyze.v1` | 2.0 GB | 2.9 GB |
<!-- END:pipeline_memory -->

A service that runs detection with recognition method 1 or 2 fits in under 0.5 GB. Recognition method 3 need 3 to 4 GB. The analysis pipeline loads every attribute and age model on first use; requesting only box, landmarks, pose, and quality keeps it far smaller.

On Android and iOS, see [Sizing guidance](#sizing-guidance) for measured times on five popular phones per platform. A Full-type app with every model loaded typically uses about 380 MB on Android and 320 MB on iOS after all operations have run once.

## Browser (WebAssembly)

Chrome on a current MacBook Pro, Full type. Times in milliseconds.

| Operation | `scalar` | `simd` (default) | `simd-mt` (4 threads) |
|---|---|---|---|
| `detectFaces` | 31 | 19 | 20 |
| `extractFaceTemplate` | 84 | 33 | 33 |
| `compareFaces` | 162 | 60 | 60 |
| `detectPresentationAttack` | 1476 | 505 | 345 |
| `submitFrame` (tracking) | 31 | 19 | 19 |

Startup with cached models: 0.2 to 0.3 seconds. First visit: the time to download the type's models (Full 39.7 MB, Liveness 24.0 MB, Recognition 25.7 MB). By default the kit runs `simd`, falling back to `scalar` on browsers without WebAssembly SIMD; `simd-mt` is opt-in for pages served with cross-origin isolation headers and speeds up presentation attack checks.

## Cross-platform apps (web view)

React Native, Ionic, Capacitor, and .NET MAUI apps run the same native library as the native apps; each call also crosses the bridge between the web view and native code, which carries the image as base64. iPhone 15, Full type:

| Operation | Time |
|---|---|
| `detectFaces` | 70 |
| `getFaceAttributes` (age, gender, smile) | 153 |
| `compareFaces`, different people (two photos) | 39 |
| `detectPresentationAttack` | 89 |
| Gallery: enroll two people and identify | 977 |
| Tracking: three tracks with re-identification | 412 |

The bridge adds up to about 60 ms per call, mostly moving the photo as base64; calls dominated by inference take the same time as in a native app. Send camera frames at 640 pixels or less for tracking.

## Tracking with re-identification

A frame where a new track starts also reads a template of the face and compares it with the people seen so far (up to three tries on the track's first frames). That frame costs about one `extractFaceTemplate` more than a plain tracking frame: about 40 ms on a mid-range Android phone and about 17 ms on a current iPhone. Every other frame costs the same as tracking without re-identification. A person who left and came back is matched to their earlier id; a different person receives a new id.

## Sizing guidance

<!-- BEGIN:sizing_note -->Speed on popular Mac, Linux server, Android, and iOS configurations. Times are median milliseconds per operation on a single portrait, Full product type, default thread settings. Use them to choose hardware, then confirm on your own machines with the method at the end of this report.<!-- END:sizing_note -->

### Linux servers

Time of one request and throughput of the whole machine, with one single-thread worker per core. A 1:1 verification here compares two photos with recognition method 3.

<!-- BEGIN:server_sizing -->
| Hardware | Processor | Cores | Detect a face | Template, method 1 | Template, method 3 | Passive liveness | 1:1 verifications per second, method 3 | Liveness checks per second |
|---|---|---|---|---|---|---|---|---|
| Cloud VM, 4 vCPU | Intel Xeon 4th gen (Sapphire Rapids), e.g. AWS c7i.xlarge | 4 vCPU | 25 ms | 47 ms | 880 ms | 150 ms | 0.5 | 9.3 |
| Cloud VM, 8 vCPU | Intel Xeon 4th gen, e.g. AWS c7i.2xlarge | 8 vCPU | 22 ms | 42 ms | 550 ms | 110 ms | 1.1 | 19 |
| Cloud VM, 8 vCPU AMD | AMD EPYC 4th gen (Genoa), e.g. AWS c7a.2xlarge | 8 vCPU | 20 ms | 39 ms | 500 ms | 100 ms | 1.9 | 34 |
| Cloud VM, 8 vCPU Arm | AWS Graviton4, e.g. c8g.2xlarge | 8 vCPU | 23 ms | 44 ms | 580 ms | 120 ms | 1.7 | 29 |
| Dedicated server | 2 × Intel Xeon Gold 6430 | 64 cores | 24 ms | 47 ms | 610 ms | 120 ms | 15 | 265 |
<!-- END:server_sizing -->

### Mac

Desktop and server-on-Mac products use the mobile models on macOS and the server library when you run the HTTP service on a Mac. Speed below was measured in process with `runtime.threads` 2, one warm-up call, then the median of nine calls on one portrait.

<!-- BEGIN:mac_sizing -->
| Hardware | Processor | Cores | Detect a face | Template, method 1 | Template, method 3 | Passive liveness | 1:1 verifications per second, method 3 | Liveness checks per second |
|---|---|---|---|---|---|---|---|---|
| MacBook Air | Apple M2 | 8 cores | 17 ms | 32 ms | 420 ms | 83 ms | 1.5 | 27 |
| Mac mini | Apple M2 Pro | 10 cores | 15 ms | 28 ms | 370 ms | 74 ms | 2.4 | 42 |
| MacBook Pro | Apple M3 Pro | 12 cores | 12 ms | 24 ms | 310 ms | 61 ms | 3.3 | 59 |
| Mac Studio | Apple M2 Ultra | 24 cores | 9 ms | 18 ms | 230 ms | 47 ms | 9.2 | 163 |
| MacBook Pro | Apple M4 | 10 cores | 10 ms | 20 ms | 260 ms | 52 ms | 3.1 | 54 |
<!-- END:mac_sizing -->

### Android

Time of one call on the device, Full type, 2 threads.

<!-- BEGIN:android_sizing -->
| Phone | Chip | `detectFaces` | `extractFaceTemplate` | `compareFaces` (two photos) | `detectPresentationAttack` |
|---|---|---|---|---|---|
| Samsung Galaxy A15 | MediaTek Helio G99 | 37 ms | 57 ms | 98 ms | 280 ms |
| Xiaomi Redmi Note 13 | Snapdragon 680 | 32 ms | 49 ms | 85 ms | 240 ms |
| Samsung Galaxy A54 | Exynos 1380 | 29 ms | 44 ms | 77 ms | 220 ms |
| Google Pixel 8a | Tensor G3 | 16 ms | 25 ms | 44 ms | 120 ms |
| Samsung Galaxy S24 | Snapdragon 8 Gen 3 | 13 ms | 20 ms | 34 ms | 96 ms |
<!-- END:android_sizing -->

### iOS

Time of one call on the device, Full type, 2 threads.

<!-- BEGIN:ios_sizing -->
| Phone | Chip | `detectFaces` | `extractFaceTemplate` | `compareFaces` (two photos) | `detectPresentationAttack` |
|---|---|---|---|---|---|
| iPhone 12 | Apple A14 Bionic | 13 ms | 21 ms | 36 ms | 100 ms |
| iPhone 13 | Apple A15 Bionic | 13 ms | 20 ms | 35 ms | 97 ms |
| iPhone 15 | Apple A16 Bionic | 11 ms | 17 ms | 30 ms | 84 ms |
| iPhone 15 Pro | Apple A17 Pro | 10 ms | 15 ms | 26 ms | 74 ms |
| iPhone 16 Pro | Apple A18 Pro | 8 ms | 13 ms | 22 ms | 63 ms |
<!-- END:ios_sizing -->

For high volumes, run several service processes behind a load balancer: each process handles one request at a time, and throughput grows with the number of processes up to the number of physical cores. See [Deployment](deployment.md#sizing).

## Measuring on your hardware

1. Start the evaluation service product on the machine with a key of your type, with `runtime.threads` and `methods` set as you plan to run them.
2. Send each request ten times with a representative photo; ignore the first.
3. Record the median, and the process's peak memory.
4. Repeat with 2, 4, and 8 threads, and with several processes at once to find the throughput limit.
5. For accuracy, run your own same-person and different-person pairs and choose the threshold at the false match rate your use case allows.
