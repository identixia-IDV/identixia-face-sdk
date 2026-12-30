# Identixia FaceSDK 2.0 guide

Identixia FaceSDK finds, measures, compares, and checks the liveness of human faces. It runs on servers, desktops, phones, and in the browser, with the same `ix.face/1` request and result format everywhere.

This guide is for teams evaluating, integrating, and operating the SDK. The reference files next to it describe every field.

| Page | What it answers |
|---|---|
| [Overview](overview.md) | What the SDK does, how it is delivered, and how the pieces fit |
| [Use cases and solutions](use-cases.md) | eKYC, login, access control, attendance, watchlists, analytics, proctoring, and photo compliance |
| [Product types and operations](editions.md) | Which operations each type includes, the license tier it needs, and its model size |
| [Choosing a method](methods.md) | Accuracy, speed, and memory of every detection, recognition, quality, pose, attribute, and liveness method, and which to use |
| [Performance report](performance.md) | Measured accuracy, speed, and memory on servers, desktops, phones, and browsers, with sizing guidance for popular hardware |
| [System requirements](requirements.md) | Supported operating systems, processors, browsers, memory, and disk |
| [Quick start](quick-start.md) | Installing the package for each platform and making the first call |
| [API guide](api.md) | Requests, results, HTTP routes, sessions, galleries, thresholds, and errors |
| [Licensing](licensing.md) | Machine codes, app and domain binding, activation, and every rejection reason |
| [Web (WebAssembly)](web.md) | Browser builds, required headers, caching, and domain licenses |
| [Image and capture guidelines](capture.md) | Photo and camera requirements for reliable results |
| [Deployment and tuning](deployment.md) | Threads, methods, containers, scaling, security, and monitoring |
| [Security and privacy](security.md) | On-premise processing, SDK protection, templates, and building GDPR, BIPA, and CCPA compliant products |
| [FAQ and troubleshooting](faq.md) | Common questions and fixes |
| [Glossary](glossary.md) | TAR, FMR, EER, APCER, BPCER, and other biometric terms |
| [Release notes](release-notes.md) | What changed in each release |

Reference:

| Topic | File |
|---|---|
| Server operations, routes, and examples | [../endpoints/server.yaml](../endpoints/server.yaml) |
| Mobile and browser operations | [../endpoints/mobile.yaml](../endpoints/mobile.yaml) |
| Request options and fields | [../endpoints/request-options.yaml](../endpoints/request-options.yaml) |
| Result structure | [../results.md](../results.md) |
| License format | [../license.md](../license.md) |
| C ABI and named functions | [../exports/server.md](../exports/server.md), [../exports/functions.md](../exports/functions.md), [../exports/identixia_face.h](../exports/identixia_face.h) |
| Language bindings | [../languages/server.md](../languages/server.md), [../languages/mobile.md](../languages/mobile.md) |
| Pipelines | [../pipelines/README.md](../pipelines/README.md) |
| Request and response examples | [../examples/README.md](../examples/README.md) |
