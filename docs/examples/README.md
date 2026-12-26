# Examples

Every case in [endpoints/server.yaml](../endpoints/server.yaml) and [endpoints/mobile.yaml](../endpoints/mobile.yaml) has a request, a response, and a call line here. The JSON uses the placeholders from the endpoint file unless the case records a library measurement. `<measured>`, `<pixels>`, `<years>`, and `<pass|fail|review>` are shapes. The engine fills them. The blank-image `detectFaces` / `json` case is the only one with an empty face list and status 0.

The sample-face detect response lists `orientation`, `faceId`, `boundingBox.x`, `boundingBox.y`, `boundingBox.width`, `boundingBox.height`, `confidence`, `rawScore`, and `filterScore`. The pose response adds `headPose.yaw`, `headPose.pitch`, and `headPose.roll`. Those numbers are the macOS arm64 library result for that face. The macOS demo shows the same fields on the photo and in the result table.

The service in [frameworks/server.md](../frameworks/server.md) listens on port 9470. A named route and `POST /api/face/execute` take the same request JSON.

```sh
curl --fail-with-body "http://127.0.0.1:9470/api/face/v1/faces/detect" \
  -H "Authorization: Bearer $FACE_TOKEN" \
  -H "Content-Type: application/json" \
  -d @examples/server/detectFaces/json/request.json
```

Multipart posts `request.json` as the `request` part and the image bytes as the part named in the body. Mobile cases have an `sdk` line in `call.txt` and no HTTP path. The platform ABI is in [exports/server.md](../exports/server.md) and [exports/mobile.md](../exports/mobile.md). Named functions are in [exports/functions.md](../exports/functions.md).

## Server


### getCapabilities

- [list](server/getCapabilities/list/request.json) — [response](server/getCapabilities/list/response.json)

### describeCapability

- [detection](server/describeCapability/detection/request.json) — [response](server/describeCapability/detection/response.json)

### planExecution

- [detect](server/planExecution/detect/request.json) — [response](server/planExecution/detect/response.json)

### warmUp

- [local](server/warmUp/local/request.json) — [response](server/warmUp/local/response.json)

### getLicenseStatus

- [local](server/getLicenseStatus/local/request.json) — [response](server/getLicenseStatus/local/response.json)

### activateLicense

- [local](server/activateLicense/local/request.json) — [response](server/activateLicense/local/response.json)

### getMachineCode

- [local](server/getMachineCode/local/request.json) — [response](server/getMachineCode/local/response.json)

### detectFaces

- [json](server/detectFaces/json/request.json) — [response](server/detectFaces/json/response.json)
- [multipart](server/detectFaces/multipart/request.json) — [response](server/detectFaces/multipart/response.json)

### analyzeFaces

- [selected fields](server/analyzeFaces/selected-fields/request.json) — [response](server/analyzeFaces/selected-fields/response.json)
- [age and gender](server/analyzeFaces/age-and-gender/request.json) — [response](server/analyzeFaces/age-and-gender/response.json)

### getFaceLandmarks

- [29 points](server/getFaceLandmarks/29-points/request.json) — [response](server/getFaceLandmarks/29-points/response.json)

### estimateHeadPose

- [still](server/estimateHeadPose/still/request.json) — [response](server/estimateHeadPose/still/response.json)

### assessFaceQuality

- [still](server/assessFaceQuality/still/request.json) — [response](server/assessFaceQuality/still/response.json)
- [one-measure](server/assessFaceQuality/one-measure/request.json) — [response](server/assessFaceQuality/one-measure/response.json)

### getFaceAttributes

- [glasses](server/getFaceAttributes/glasses/request.json) — [response](server/getFaceAttributes/glasses/response.json)
- [age, gender, ethnicity, and smile](server/getFaceAttributes/age-gender-ethnicity-and-smile/request.json) — [response](server/getFaceAttributes/age-gender-ethnicity-and-smile/response.json)

### cropFace

- [padding](server/cropFace/padding/request.json) — [response](server/cropFace/padding/response.json)

### estimateAge

- [still](server/estimateAge/still/request.json) — [response](server/estimateAge/still/response.json)

### extractFaceTemplate

- [probe](server/extractFaceTemplate/probe/request.json) — [response](server/extractFaceTemplate/probe/response.json)

### compareFaces

- [two images](server/compareFaces/two-images/request.json) — [response](server/compareFaces/two-images/response.json)

### verifyFace

- [two images](server/verifyFace/two-images/request.json) — [response](server/verifyFace/two-images/response.json)

### searchFaces

- [gallery](server/searchFaces/gallery/request.json) — [response](server/searchFaces/gallery/response.json)

### identifyFace

- [gallery](server/identifyFace/gallery/request.json) — [response](server/identifyFace/gallery/response.json)

### detectPresentationAttack

- [still](server/detectPresentationAttack/still/request.json) — [response](server/detectPresentationAttack/still/response.json)

### detectDeepfake

- [uploaded photo](server/detectDeepfake/uploaded-photo/request.json) — [response](server/detectDeepfake/uploaded-photo/response.json)
- [camera capture](server/detectDeepfake/camera-capture/request.json) — [response](server/detectDeepfake/camera-capture/response.json)
- [face crop](server/detectDeepfake/face-crop/request.json) — [response](server/detectDeepfake/face-crop/response.json)
- [full frame](server/detectDeepfake/full-frame/request.json) — [response](server/detectDeepfake/full-frame/response.json)

### assessLiveness

- [still](server/assessLiveness/still/request.json) — [response](server/assessLiveness/still/response.json)
- [five frames](server/assessLiveness/five-frames/request.json) — [response](server/assessLiveness/five-frames/response.json)
- [async](server/assessLiveness/async/request.json) — [response](server/assessLiveness/async/response.json)

### validateWorkflow

- [detect](server/validateWorkflow/detect/request.json) — [response](server/validateWorkflow/detect/response.json)

### runWorkflow

- [onboard](server/runWorkflow/onboard/request.json) — [response](server/runWorkflow/onboard/response.json)

### processBatch

- [two detects](server/processBatch/two-detects/request.json) — [response](server/processBatch/two-detects/response.json)

### releaseReference

- [template handle](server/releaseReference/template-handle/request.json) — [response](server/releaseReference/template-handle/response.json)

### getJobStatus

- [queued](server/getJobStatus/queued/request.json) — [response](server/getJobStatus/queued/response.json)

### readJobResults

- [page](server/readJobResults/page/request.json) — [response](server/readJobResults/page/response.json)

### cancelJob

- [cancel](server/cancelJob/cancel/request.json) — [response](server/cancelJob/cancel/response.json)

### createGallery

- [create](server/createGallery/create/request.json) — [response](server/createGallery/create/response.json)

### enrollFace

- [from image](server/enrollFace/from-image/request.json) — [response](server/enrollFace/from-image/response.json)

### listEnrollments

- [page](server/listEnrollments/page/request.json) — [response](server/listEnrollments/page/response.json)

### removeEnrollment

- [one template](server/removeEnrollment/one-template/request.json) — [response](server/removeEnrollment/one-template/response.json)

### buildGalleryIndex

- [queue](server/buildGalleryIndex/queue/request.json) — [response](server/buildGalleryIndex/queue/response.json)

### publishGalleryIndex

- [publish](server/publishGalleryIndex/publish/request.json) — [response](server/publishGalleryIndex/publish/response.json)

### getGalleryStatus

- [status](server/getGalleryStatus/status/request.json) — [response](server/getGalleryStatus/status/response.json)

### deleteGallery

- [confirm](server/deleteGallery/confirm/request.json) — [response](server/deleteGallery/confirm/response.json)

### startSession

- [tracking](server/startSession/tracking/request.json) — [response](server/startSession/tracking/response.json)

### submitFrame

- [frame](server/submitFrame/frame/request.json) — [response](server/submitFrame/frame/response.json)

### readSessionEvents

- [poll](server/readSessionEvents/poll/request.json) — [response](server/readSessionEvents/poll/response.json)

### getBestShot

- [track](server/getBestShot/track/request.json) — [response](server/getBestShot/track/response.json)

### finishSession

- [finish](server/finishSession/finish/request.json) — [response](server/finishSession/finish/response.json)

### cancelSession

- [cancel](server/cancelSession/cancel/request.json) — [response](server/cancelSession/cancel/response.json)

## Mobile

### warmUp

- [local](mobile/warmUp/local/request.json) — [response](mobile/warmUp/local/response.json)

### getLicenseStatus

- [local](mobile/getLicenseStatus/local/request.json) — [response](mobile/getLicenseStatus/local/response.json)

### activateLicense

- [local](mobile/activateLicense/local/request.json) — [response](mobile/activateLicense/local/response.json)

### getMachineCode

- [local](mobile/getMachineCode/local/request.json) — [response](mobile/getMachineCode/local/response.json)

### getCapabilities

- [local](mobile/getCapabilities/local/request.json) — [response](mobile/getCapabilities/local/response.json)

### describeCapability

- [detection](mobile/describeCapability/detection/request.json) — [response](mobile/describeCapability/detection/response.json)

### detectFaces

- [local](mobile/detectFaces/local/request.json) — [response](mobile/detectFaces/local/response.json)
- [capture](mobile/detectFaces/capture/request.json) — [response](mobile/detectFaces/capture/response.json)

### getFaceLandmarks

- [29 points](mobile/getFaceLandmarks/29-points/request.json) — [response](mobile/getFaceLandmarks/29-points/response.json)

### estimateAge

- [still](mobile/estimateAge/still/request.json) — [response](mobile/estimateAge/still/response.json)

### getFaceAttributes

- [smile](mobile/getFaceAttributes/smile/request.json) — [response](mobile/getFaceAttributes/smile/response.json)

### assessFaceQuality

- [still](mobile/assessFaceQuality/still/request.json) — [response](mobile/assessFaceQuality/still/response.json)
- [one-measure](mobile/assessFaceQuality/one-measure/request.json) — [response](mobile/assessFaceQuality/one-measure/response.json)

### estimateHeadPose

- [still](mobile/estimateHeadPose/still/request.json) — [response](mobile/estimateHeadPose/still/response.json)

### extractFaceTemplate

- [probe](mobile/extractFaceTemplate/probe/request.json) — [response](mobile/extractFaceTemplate/probe/response.json)

### compareFaces

- [two images](mobile/compareFaces/two-images/request.json) — [response](mobile/compareFaces/two-images/response.json)

### verifyFace

- [two images](mobile/verifyFace/two-images/request.json) — [response](mobile/verifyFace/two-images/response.json)

### detectPresentationAttack

- [score](mobile/detectPresentationAttack/score/request.json) — [response](mobile/detectPresentationAttack/score/response.json)
- [verdict rejected](mobile/detectPresentationAttack/verdict-rejected/request.json) — [response](mobile/detectPresentationAttack/verdict-rejected/response.json)

### startSession

- [capture](mobile/startSession/capture/request.json) — [response](mobile/startSession/capture/response.json)

### submitFrame

- [frame](mobile/submitFrame/frame/request.json) — [response](mobile/submitFrame/frame/response.json)

### readSessionEvents

- [poll](mobile/readSessionEvents/poll/request.json) — [response](mobile/readSessionEvents/poll/response.json)

### finishSession

- [drain](mobile/finishSession/drain/request.json) — [response](mobile/finishSession/drain/response.json)

### cancelSession

- [cancel](mobile/cancelSession/cancel/request.json) — [response](mobile/cancelSession/cancel/response.json)

### getBestShot

- [track](mobile/getBestShot/track/request.json) — [response](mobile/getBestShot/track/response.json)
