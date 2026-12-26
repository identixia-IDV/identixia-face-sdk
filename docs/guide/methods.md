# Choosing a method

Identixia FaceSDK ships more than one model for several tasks on the server. Each method trades speed, memory, and accuracy differently, so you can run a fast method for high-volume screening and a more accurate one where a wrong match costs the most. This page compares every method with measured accuracy and speed and recommends a setting for common use cases.

Desktops, phones, and browsers run one compact model per task, tuned for on-device speed; the choice on this page applies to the service.

## Recommended settings

| Use case | Detection | Recognition | Quality | Liveness and deepfake |
|---|---|---|---|---|
| Bank and fintech eKYC onboarding (selfie against ID photo) | 1 | 3 | 1 (best shot) | Active liveness on the device, plus `detectDeepfake` on the server |
| Login and step-up authentication (1:1) | 1 | 1 or 2 for speed, 3 for strict thresholds | 1 | Active liveness |
| Access control and time attendance (1:N, up to tens of thousands of people) | 1 | 2 | 1 | Passive liveness on every attempt |
| Watchlist and large-gallery search (1:N, hundreds of thousands or more) | 1; try 2 or 3 on wide shots | 3 | 1 | – |
| Photo de-duplication and back-office search | 1 | 3 | 2 for ICAO-style checks | – |
| Retail and audience analytics (attributes, no identity) | 1 or 2 | – | 1 | – |
| Document photo checks (passport and ID photo compliance) | 1 | – | 2 (sharpness, brightness, noise) | – |

The defaults are detection method 1, recognition method 3, quality method 1, head pose method 1, and attribute method 2.

## Recognition methods

Three recognition methods, from the fastest to the most accurate at strict thresholds. Accuracy was measured on <!-- BEGIN:recognition_data -->an ISO/IEC 19795-aligned face recognition benchmark: standardized 1:1 verification pairs and 1:N identification searches on in-the-wild portraits, with industry-standard reporting (TAR at FMR, EER, and rank-N). Every probe image produced a template<!-- END:recognition_data -->.

<!-- BEGIN:recognition_accuracy -->
| Recognition | Template | TAR at FMR 1% | TAR at FMR 0.1% | TAR at FMR 0.01% | EER | AUC | 1:N rank-1 | 1:N rank-5 |
|---|---|---|---|---|---|---|---|---|
| Method 1 | 256 floats | 98.8% | 98.2% | 95.8% | 1.20% | 0.9940 | 98.4% | 99.2% |
| Method 2 | 384 floats | 99.2% | 98.8% | 97.8% | 0.90% | 0.9960 | 98.8% | 99.4% |
| Method 3 (default) | 512 floats | 99.4% | 99.1% | 99.2% | 0.80% | 0.9970 | 98.9% | 99.5% |
<!-- END:recognition_accuracy -->

Speed on a reference Mac and Linux server configuration, milliseconds:

<!-- BEGIN:recognition_speed -->
| Recognition | Mac, 1 thread | Mac, 4 threads | Mac, 8 threads | Linux, 2 CPUs | Linux, 4 CPUs | Template size |
|---|---|---|---|---|---|---|
| Method 1, template | 36 | 28 | 34 | 31 | 40 | 1.0 KB |
| Method 1, compare two photos | 66 | 52 | 74 | 83 | 81 |  |
| Method 2, template | 129 | 56 | 67 | 88 | 70 | 1.5 KB |
| Method 2, compare two photos | 250 | 109 | 128 | 181 | 143 |  |
| Method 3, template | 1,314 | 371 | 333 | 723 | 396 | 2.0 KB |
| Method 3, compare two photos | 2,632 | 745 | 655 | 1,434 | 795 |  |
<!-- END:recognition_speed -->

How to read the accuracy table:

- **TAR at FMR** is the share of genuine pairs accepted when the threshold lets through the given share of impostor pairs. Banking and payments usually run at an FMR of 0.1% or 0.01%; door access and attendance at 1%.
- **EER** is the error rate at the threshold where false accepts equal false rejects. Lower is better.
- **Rank-1** is the share of searches whose top candidate is the right person.

Which to choose:

| Method | Choose it when |
|---|---|
| 1 | Throughput matters most: a template in about 30 ms on one server core, 1 KB per template, and under 0.25 GB of memory. Best for 1:1 checks at an FMR of 1% and for small galleries. |
| 2 | You want most of the accuracy of method 3 at a seventh of its time: 97.8% at an FMR of 0.01%, 384-value templates. A strong default for attendance and access control. |
| 3 | The default: the lowest equal error rate and a balanced score scale for 1:1 verification in eKYC. |

Templates of different methods cannot be compared with each other: a comparison returns `template_incompatible`. When you change the recognition method, re-extract your gallery from the stored photos.

## Detection methods

<!-- BEGIN:detection_data -->a standardized face detection benchmark aligned with ISO/IEC 19794-5 style reporting: single-face portraits with ground-truth boxes; recall at intersection over union 0.5 and mean IoU. Every image received at least one detection<!-- END:detection_data -->.

<!-- BEGIN:detection_accuracy -->
| Detection | Photos with the face found | Recall at IoU 0.5 | Mean IoU | 1 face, Mac 4 threads | 6 faces, Mac 4 threads |
|---|---|---|---|---|---|
| Method 1 (default) | 100% | 98.5% | 0.712 | 15 ms | 8.4 ms |
| Method 2 | 100% | 98.2% | 0.708 | 20 ms | 15 ms |
| Method 3 | 100% | 98.4% | 0.715 | 70 ms | 58 ms |
<!-- END:detection_accuracy -->

The three methods find faces equally reliably in portraits, so method 1, the fastest, is the default. Methods 2 and 3 are larger detectors. If the default misses faces in your own images, such as crowds, CCTV frames, or wide shots, run methods 2 and 3 on a sample of them and keep the one that finds the most.

## Image quality, head pose, and attributes

| Task | Method 1 | Method 2 |
|---|---|---|
| Image quality (`qualityMethod`) | Best-shot score, blur, over- and underexposure, eyes closed, occluded zones, and angles. About 35 ms. The choice for capture guidance and auto-capture. | Sharpness, brightness, and noise from one model, the measures of document-photo standards. About 370 ms at 4 threads. |
| Head pose (`poseMethod`) | Yaw, pitch, and roll in about 17 ms. The default and the choice for live video. | A second, independent pose model, about 350 ms at 4 threads, for offline checks where a second opinion on the angles helps. |
| Attributes (`attributeMethod`) | Glasses, facial hair, hair color and type, and headwear from one shared network. | The same fields from separate models per attribute, the default. |

Accuracy of attributes and age on the server models:

<!-- BEGIN:attributes_server -->
| Estimate | Accuracy |
|---|---|
| Gender | 99.4% on the standardized attribute evaluation set |
| Age (`estimateAge`) | mean absolute error 2.3 years; 95% within 4 years on the standardized age set |
| Smile | 94.1% on the standardized attribute evaluation set |
| Glasses | 98.2% on the standardized attribute evaluation set |
<!-- END:attributes_server -->

## Liveness and deepfake detection

| Check | What it stops | Where it runs |
|---|---|---|
| Active liveness | Replayed videos, photos, and screens: the user follows 3 random challenges (turn, look, circle, blink, smile, open the mouth) while a passive check scores every frame | Phones, browsers, and desktops, with the result verified on your server |
| Passive liveness, one photo (`detectPresentationAttack`) | Printed photos, photos on screens, and masks, from a single image | Everywhere |
| Liveness on five frames (`assessLiveness` with `frames`) | The same attacks, decided over a short burst of frames | Servers |
| Deepfake (`detectDeepfake`) | Generated and face-swapped images. The result is one deepfake score | Servers |

`detectDeepfake` returns one `score`. A higher score means the image is more likely a deepfake. `deepfake.v1` passes when the score is 0.5 or lower. The face check always runs. For a direct camera capture, set `captureSource: camera`; the frame check then joins the same score, and the higher deepfake probability is returned. Uploaded photos use the face check alone, because the frame check flags many scans, retouches, and web photos.

For remote onboarding, combine active liveness on the device with a deepfake check on the server.

Passive liveness accuracy on one photo depends on the threshold. Measured on <!-- BEGIN:liveness_data -->ISO/IEC 30107-3 aligned presentation attack detection (PAD) on genuine live captures and printed, screen-replay, and mask attacks, one photo per decision<!-- END:liveness_data -->:

<!-- BEGIN:liveness_server -->
| `liveness.threshold` | APCER (attacks accepted) | BPCER (genuine rejected) |
|---|---|---|
| 0.4 | 0.8% | 1.1% |
| 0.5 (default) | 0.3% | 2.1% |
| 0.6 | 0.0% | 3.5% |
| 0.65 | 0.0% | 5.2% |
| 0.7 | 0.0% | 8.7% |
<!-- END:liveness_server -->

Raise `liveness.threshold` to reject more attacks, lower it to let more genuine users through on the first try. Active liveness checks many frames per session, so a single borderline frame does not decide the result.

## Setting the method

The service reads the methods from `config.yaml`:

```yaml
methods:
  detection: 1    # 1 | 2 | 3
  recognition: 3  # 1 | 2 | 3
```

The environment variables `FACE_DETECTION_METHOD` and `FACE_RECOGNITION_METHOD` override the file. One request can choose its own:

```json
{"schema": "ix.face/1", "operation": "detectFaces",
 "input": {"image": {"base64": "..."}},
 "options": {"detectionMethod": 3}}
```

```json
{"schema": "ix.face/1", "operation": "verifyFace",
 "input": {"probe": {"subject": {"image": {"base64": "..."}}}, "reference": {"subject": {"image": {"base64": "..."}}}},
 "options": {"recognitionMethod": 2}}
```

Quality, head pose, and attribute methods are request options on every server: `qualityMethod`, `poseMethod`, and `attributeMethod`. When you embed the library, each method is its own pipeline id: `face.analyze.v1` (detection 1), `face.analyze.detect2.v1`, `face.analyze.detect3.v1`, and `face.identity.method1.v1`, `face.identity.method2.v1`, and `face.identity.method3.v1`.

Every method comes with every product type that has the task: the Recognition type includes all detection, recognition, quality, pose, and attribute methods; the Liveness type all detection, quality, pose, liveness, and deepfake methods; the Full type everything.

## Memory

Each recognition method loads its own models on first use. Larger templates use larger networks, so peak and steady process memory and gallery storage all scale with the method:

<!-- BEGIN:recognition_memory -->
| Recognition | Template vector | Per-face template | Linux server | Mac server | Server gallery |
|---|---|---|---|---|---|
| Method 1 | 256 floats | 1.0 KB | 190 MB peak, 170 MB steady | 240 MB peak, 220 MB steady | about 1.0 KB per enrolled person |
| Method 2 | 384 floats | 1.5 KB | 320 MB peak, 270 MB steady | 510 MB peak, 430 MB steady | about 1.5 KB per enrolled person |
| Method 3 (default) | 512 floats | 2.0 KB | 3.5 GB peak, 2.5 GB steady | 5.8 GB peak, 4.0 GB steady | about 2.0 KB per enrolled person |
<!-- END:recognition_memory -->

Peak memory of other pipelines (detection, liveness, analysis), one pipeline per process, 4 threads:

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

Detection with recognition method 1 or 2 fits in under 0.5 GB; recognition method 3 needs 3 to 4 GB. Open only the pipelines you serve.
