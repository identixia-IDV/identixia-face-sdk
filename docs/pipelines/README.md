# Pipelines

Release `face.2.0.4`. A pipeline is a commercial product. Server products are [server.yaml](server.yaml). Mobile products are [mobile.yaml](mobile.yaml). The HTTP service that opens them is [frameworks/server.md](../frameworks/server.md). The language package that calls the native library is [languages/server.md](../languages/server.md).

`ix_face_create` opens one product. The service opens every product in the licensed tier, each as its own context. `metadata.pipeline` is the product that ran the call.

| Tier | Products the service opens |
|---|---|
| recognition | `face.analyze.v1`, `face.identity.method3.v1` |
| liveness | `face.liveness.v1`, `face.liveness.temporal.v1` |
| recognition+liveness | those four, plus `face.onboard.method3.v1` |
| full | the same set as recognition+liveness |

`FACE_RECOGNITION_METHOD=1` or `2` swaps in `face.identity.methodN.v1` and `face.onboard.methodN.v1`. `face.analyze.detect2.v1` and `face.analyze.detect3.v1` are the inspection product on the other detectors. `face.analyze.attributes1.v1` is the shared attribute graph with regression landmarks and pose method 1.

## Default methods and how to choose them

| Purpose | Default | Other methods | How to choose |
|---|---|---|---|
| Detection | 1 | 2, 3 | Open `face.analyze.detect2.v1` or `face.analyze.detect3.v1` |
| Recognition | 3 | 1, 2 | Open `face.identity.methodN.v1` and `face.onboard.methodN.v1`. The services read `FACE_RECOGNITION_METHOD` |
| Attributes (glasses, facial hair, hair, headwear) | 2 | 1 | Open `face.analyze.attributes1.v1`, or send `attributeMethod` |
| Head pose | 1 | 2 | Send `poseMethod` |
| Quality | 1 | 2 | Send `qualityMethod` |
| Landmarks | 29 points, heatmap | none | |
| Recognition decision | `threshold` 0.7 | any 0 to 1 | Send `threshold` on `verifyFace` or `identifyFace` |

The product id is fixed when the context opens. A request cannot switch detection or recognition. Named functions take the product id as the third argument of `ix_face_open`, for example `ix_face_open(models, grant, "face.identity.method1.v1")`. `"server"` runs the defaults. Request options are in [request-options.yaml](../endpoints/request-options.yaml).

Mobile has one model per purpose. Its request options are `precision`, `filterThreshold`, `autoOrient`, `maxFaces`, verify `threshold` (0.7), and presentation-attack `domain`.

`face.identity.method3.v1` is the 1:1, 1:N, and enrollment product. Its template is `server3.identify.v1` / `server3.r1` / `server3.curve.1`, 512 dimensions, policy `verify.selfie.v1`. Methods 1 and 2 use `server1` (256) and `server2` (384).

`face.onboard.method3.v1` runs presentation attack, face-crop deepfake, eye-closure quality, and `verifyFace`, and returns each result. `face.liveness.v1` runs pad, the face deepfake model (and the whole-frame model for camera input), both quality methods, pose, and still `assessLiveness`. `face.liveness.temporal.v1` runs five ordered frames.

Gender, ethnicity, and emotion are fields on the attributes method. Server capture is not a commercial pipeline. Mobile capture is `mobile.capture.v1`.

```text
sdk.runWorkflow("face.onboard.method3.v1", values)
```

`values` maps `selfie` and `portrait` to image bytes. HTTP posts that id to `POST /api/face/v1/workflows/run`.
