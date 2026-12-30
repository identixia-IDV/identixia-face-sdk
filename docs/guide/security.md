# Security and privacy

Face images and templates are biometric data. Identixia FaceSDK is built so that you keep full control of them: everything runs on your own servers, devices, and browsers, and nothing is sent to Identixia.

## On-premise and on-device processing

- **No cloud calls.** The libraries never contact Identixia or any third party; the web kit downloads models only from the address where you host them. Inference, liveness, and matching run in your process.
- **No telemetry.** The SDK collects no usage data, images, or templates.
- **Offline licensing.** Licenses are verified locally against a signature; activation needs no internet connection.
- **Your data stays yours.** Images and templates are held in memory only for the call that uses them, unless your code stores them.

This makes the SDK suitable for air-gapped networks, government and banking environments, and apps that must work without a connection.

## Protection of the SDK

| Protection | What it does |
|---|---|
| License binding | Each license is bound to the web domains, Android application id, iOS bundle id, or machine it was issued for, and fails anywhere else |
| Signed licenses | Licenses and the model catalog are signed; any edit is rejected |
| Encrypted models | Every model ships encrypted. The data keys are not in `grant.json`; the grant opens only after the license is accepted on the device, app, or domain it was issued for. A product grant and catalog list only the models that product ships |
| Stripped libraries | Release libraries export the public SDK functions only |
| Server-only models | Deepfake models run on the server library. Desktops, phones, and browsers do not ship them |
| Integrity checks | The libraries check their license data and model catalog at startup |
| Expiry | Licenses carry an end date and stop the SDK when it passes |
| Memory cleanup | Model keys and decrypted model bytes are erased when the license expires or the SDK closes. After ONNX Runtime has loaded a server model, the library drops its own plaintext copy. After TensorFlow Lite has loaded a model, the library drops the vault copy and keeps the interpreter buffer until the model is closed. Parsed threshold and matcher tables are dropped from the vault cache after they are read |
| Release hardening | Release libraries export the public SDK functions only, hide internal symbols, and are built with stack protection |

See [Licensing](licensing.md) for every rejection reason.

These controls raise the cost of copying models or keys. They do not make a local library or an encrypted model impossible to inspect. Inference still needs the model in memory, and a browser can inspect a WebAssembly build. A determined reverse engineer with the running process can still study the binary. Packing is optional and is not a substitute for license binding, encryption, and keeping evaluation keys off machines you do not control. Hardware-backed key stores are not required.

## Templates

A face template is a list of numbers computed from a face for comparison; it is not an image and the SDK has no way to turn it back into one. Templates are tied to the recognition method that made them and cannot be compared across methods.

Store templates like passwords or card data: encrypted at rest, with access logged, and deleted when the person withdraws consent or the retention period ends.

## Building compliant products

Privacy laws treat face data as sensitive biometric data, including the GDPR in the European Union and the United Kingdom, the Illinois Biometric Information Privacy Act (BIPA), the California Consumer Privacy Act (CCPA and CPRA), and similar laws in other countries. Compliance depends on how you use the SDK. Practices that help:

- Tell people what you collect and why, and get explicit consent before enrolling a face.
- Collect the minimum: use attributes without recognition where identity is not needed.
- Keep templates rather than photos, and set a retention period.
- Run processing in the region where your users live; the SDK runs anywhere you deploy it.
- Let people see and delete their data.
- Combine liveness with a human review path for people who cannot pass it.

Identixia does not process your users' data, so it is not a processor of that data under the GDPR. Ask your legal advisor which obligations apply to your product.

## Fairness

Accuracy varies with image quality, pose, lighting, and the age of the person. The [Performance report](performance.md) describes the ISO-aligned evaluation protocols behind every figure. Before going live, test on photos of your own users and choose thresholds for the error rates your use case accepts.

## Reporting a security issue

Report vulnerabilities through [identixia.com](https://identixia.com). Include the product, version, and steps to reproduce.
