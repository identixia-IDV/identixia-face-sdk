# Server API frameworks

The commercial HTTP service loads a server library from [sdk-libraries.md](../sdk-libraries.md), opens the library, activates the host license, and registers the commercial routes in [endpoints/server.yaml](../endpoints/server.yaml). Host-only license calls stay off those routes. The services accept JSON with base64 images.

| Env | Meaning |
|---|---|
| `FACE_TOKEN` | Bearer secret the service expects. This is not the license token |
| `FACE_API_PORT` | Bearer API. Default 9470 |
| `FACE_HEALTH_PORT` | `/livez` and `/readyz`. Default 9471 |
| `FACE_MODEL_ROOT` | Directory of `.ixm` files and the signed catalog |
| `FACE_GRANT` | Grant path passed as `licenseRef` |
| `FACE_LICENSE` | Host license file |
| `IDENTIXIA_LIBRARY` | Server library for this ABI |
| `FACE_RECOGNITION_METHOD` | `1`, `2`, or `3`. Default `3`. Opens `face.identity.methodN.v1` and `face.onboard.methodN.v1` |

| Framework | File in this release |
|---|---|
| Python | `service/face_service.py` |
| FastAPI | `service/fastapi/identixia_face_service.py` |
| Express | `service/express/server.js` |
| Java | `service/spring/FaceServiceApplication.java` |
| ASP.NET Core | `service/aspnet/Program.cs` |
| Gin | `service/gin/main.go` |
| Laravel | `service/laravel/FaceController.php` |

Startup opens one context per pipeline in the tier. A named route sets `operation` from the path. A missing or wrong bearer token is HTTP 401.

| Operation | Context |
|---|---|
| `detectFaces`, `analyzeFaces`, `getFaceLandmarks`, `getFaceAttributes`, `estimateAge`, `cropFace` | `face.analyze.v1` |
| `estimateHeadPose`, `assessFaceQuality` | `face.analyze.v1` |
| `extractFaceTemplate`, `compareFaces`, `verifyFace`, `searchFaces`, `identifyFace`, gallery operations | `face.identity.method3.v1`, or the `FACE_RECOGNITION_METHOD` product |
| `detectPresentationAttack`, `detectDeepfake`, `assessLiveness` | `face.liveness.v1` |
| `runWorkflow` / `validateWorkflow` | `face.onboard.method3.v1`, or the `FACE_RECOGNITION_METHOD` product |

Call the running service:

```sh
curl --fail-with-body "http://127.0.0.1:9470/api/face/v1/faces/detect" \
  -H "Authorization: Bearer $FACE_TOKEN" \
  -H "Content-Type: application/json" \
  -d @examples/server/detectFaces/json/request.json
```
