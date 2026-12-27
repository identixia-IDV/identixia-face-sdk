# Identixia FaceSDK

On-premise face recognition, face detection, and liveness detection for servers and desktops.

This repository holds the public headers and documentation. Libraries, models, bindings, and the HTTP service are raw files on Cloudflare:

```
https://downloads.identixia.com/facesdk/2.0.1/
```

Start with `FILES.json` for the file list and checksums. Public buckets do not list a folder, so download by exact path, for example:

```
https://downloads.identixia.com/facesdk/2.0.1/lib/linux-x86_64/libidentixia_face.so
https://downloads.identixia.com/facesdk/2.0.1/lib/linux-x86_64/libonnxruntime.so.1
https://downloads.identixia.com/facesdk/2.0.1/models/catalog.ixm
https://downloads.identixia.com/facesdk/2.0.1/models/recognition/recognition-s3.ixm
```

Identixia can also send one zip built from those raw files for the platform and product type on the license. The zip never includes `license.txt` or `grant.json`; those are issued per customer.

A license key is required to open the models.

| Type | Family | Models |
|---|---|---|
| Full | Server | 48 models, 2.14 GB |
| Liveness | Server | 30 models, 0.54 GB |
| Recognition | Server | 40 models, 1.88 GB |
| Full | Mobile, desktop, browser | 20 models, 39.7 MB |
| Liveness | Mobile, desktop, browser | 15 models, 24.0 MB |
| Recognition | Mobile, desktop, browser | 16 models, 25.7 MB |

Documentation: [docs/README.md](docs/README.md) and [https://identixia.com/docs/](https://identixia.com/docs/).
