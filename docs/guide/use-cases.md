# Use cases and solutions

Identixia FaceSDK gives one face recognition, liveness detection, and face analysis engine for servers, desktops, Android, iOS, cross-platform apps, and browsers. This page shows how customers combine its operations for the most common products, with the methods and settings to start from. The accuracy and speed figures come from the [Performance report](performance.md).

## Remote identity verification and eKYC

Onboard customers remotely by matching a live selfie with the photo on their ID document, while proving the selfie comes from a real person in front of the camera.

1. On the phone or in the browser, run active liveness: three random challenges with a passive check on every frame, and keep the sharpest frontal frame with `getBestShot`.
2. Send the captured frame and the document photo to your server.
3. On the server, run `verifyFace` with recognition method 3 (EER 2.98%, 95.8% of genuine pairs accepted at a false match rate of 0.01%) and `detectDeepfake` to reject generated or swapped faces.
4. Store the template, not the photo, if your retention policy allows.

Products: Service (REST API) with the Full type on the server; Android, iOS, Flutter, React Native, or Web for capture.

## Passwordless login and step-up authentication

Let users sign in or approve a payment with their face instead of a password or one-time code.

- Enroll once with active liveness and keep the template on your server or in the device keychain.
- At login, run passive or active liveness on the device and a 1:1 comparison against the stored template. Comparing stored templates skips the extraction step, so only the new photo costs model time.
- Recognition method 1 or 2 keeps each login under 100 ms of server time; method 3 lets you run the strictest thresholds for payments.

## Access control and time attendance

Open doors and record attendance by identifying people at a terminal or tablet against a gallery of employees.

- Run detection, tracking, and passive liveness on the device; send one best frame per person.
- Identify against the gallery (1:N) with recognition method 2: rank-1 98.8%, a template in 56 ms, and 0.3 GB of memory per process.
- Tune `liveness.threshold` to your entrance: 0.5 by default, 0.6 where no printed photo must pass.

Products: Android or iOS for terminals, Desktop for Windows, Linux, or macOS kiosks, and the Service for the central gallery.

## Watchlist, investigation, and large-gallery search

Search hundreds of thousands of faces for a person of interest, or de-duplicate a photo archive.

- Use recognition method 3 for the highest acceptance at strict thresholds (95.8% at a false match rate of 0.01%).
- Use detection method 2 or 3 on CCTV frames and wide shots, and image quality method 1 to skip unusable faces.
- Scale horizontally: each process handles one request at a time, so add processes and servers behind a load balancer.

## Retail and audience analytics

Count visitors and measure age, gender, and expressions without identifying anyone.

- Run `analyzeFaces` with only the attributes you report: each attribute runs its own model, so asking for fewer is faster.
- Gender accuracy 99.2% on the standardized attribute set; age error 3.3 years on phones and 2.3 years on servers (mean absolute error).
- Tracking gives each visitor a stable id while they are in view, so one person is counted once.

## Online exam proctoring and remote work

Check that the enrolled person stays in front of the camera during an exam or a shift.

- Enroll with active liveness, then compare a frame every few seconds in the browser with WebAssembly: about 33 ms per template on a laptop, so it runs alongside video calls.
- Flag frames with no face, several faces, or a different person, and keep the decision on your server.

## Photo compliance for documents

Check that passport, visa, and ID card photos meet capture standards before submission.

- Image quality method 2 measures sharpness, brightness, and noise; method 1 adds blur, exposure, eyes closed, and occlusion.
- Head pose method 1 gives yaw, pitch, and roll to reject tilted photos; landmarks and the face box check framing.

## Choosing a product

| Where the face is captured | Where the decision is made | Products |
|---|---|---|
| Phone app | Your server | Android, iOS, Flutter, React Native, Ionic, Capacitor, or .NET MAUI, plus Service |
| Web page | Your server | Web (WebAssembly) plus Service |
| Kiosk, terminal, or PC | On the device | Desktop or macOS |
| Uploaded photos | Your server | Service (REST API in Python, Node.js, Java, PHP, .NET, or Go) |

See [Product types and operations](editions.md) for what each type includes and [Choosing a method](methods.md) for every method's accuracy and speed.
