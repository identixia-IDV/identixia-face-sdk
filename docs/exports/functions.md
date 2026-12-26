# Named functions

The same library that exports the platform ABI also exports one function per commercial operation. Declarations are in [identixia_face.h](identixia_face.h). Each call writes the `ix.face/1` envelope. `options_json` may be `{}` or null-terminated JSON with the same option names and `fields` list as [request-options.yaml](../endpoints/request-options.yaml). `fields` selects the models that run. `ix_face_attributes` and `ix_face_analyze` require `fields`. A gender-only call is `{"fields":["faces.attributes.gender"]}`. An age-and-gender call is `{"fields":["faces.estimatedAgeYears","faces.attributes.gender"]}`.

Open the library, activate the license, then call an operation. Detection and landmarks run once the license is active. Recognition operations need a recognition tier. Liveness operations need a liveness tier.

| Function | Operation |
|---|---|
| `ix_face_open` | Open the sealed models directory. The third argument is `"server"`, `"mobile"`, or a server product id from [pipelines/server.yaml](../pipelines/server.yaml), such as `"face.identity.method1.v1"`. A product id runs that product's detection and recognition methods. `"server"` runs detection 1 and recognition 4 |
| `ix_face_close` | Close the library |
| `ix_face_activate` | `activateLicense` |
| `ix_face_machine_code` | `getMachineCode` |
| `ix_face_license_status` | `getLicenseStatus` |
| `ix_face_detect` | `detectFaces` |
| `ix_face_landmarks` | `getFaceLandmarks` |
| `ix_face_attributes` | `getFaceAttributes` |
| `ix_face_age` | `estimateAge` |
| `ix_face_quality` | `assessFaceQuality` |
| `ix_face_pose` | `estimateHeadPose` |
| `ix_face_crop` | `cropFace` |
| `ix_face_analyze` | `analyzeFaces` |
| `ix_face_template` | `extractFaceTemplate` |
| `ix_face_compare` | `compareFaces` |
| `ix_face_verify` | `verifyFace` |
| `ix_face_search` | `searchFaces` |
| `ix_face_identify` | `identifyFace` |
| `ix_face_liveness` | `detectPresentationAttack` |
| `ix_face_deepfake` | `detectDeepfake` |
| `ix_face_liveness_frames` | five-frame `assessLiveness` |
| `ix_face_gallery_create` | `createGallery` |
| `ix_face_gallery_enroll` | `enrollFace` |
| `ix_face_gallery_list` | `listEnrollments` |
| `ix_face_gallery_remove` | `removeEnrollment` |
| `ix_face_gallery_delete` | `deleteGallery` |
| `ix_face_run_workflow` | `runWorkflow` |

`ix_face_start_session`, `ix_face_submit_frame`, `ix_face_read_events`, `ix_face_best_shot`, `ix_face_finish_session`, and `ix_face_cancel_session` are the capture-session calls, on the server, Android, and iOS libraries. `ix_face_best_shot` takes `{"sessionId": ..., "trackId": ...}` and copies that track's best face crop as RGB; called with a null buffer it returns `IX_FACE_ERR_BUFFER` and the size. On mobile, leaving out `trackId` copies the whole frame with the session's best score.

Images are packed RGB. `stride` is at least `width * 3`.

```c
#include "identixia_face.h"
#include <stdio.h>
#include <string.h>

int inspect(const char *models, const char *grant, const char *license,
            const ix_face_image *photo) {
    char json[65536];
    if (ix_face_open(models, grant, "server") != IX_FACE_OK) return 1;
    if (ix_face_activate(license) != IX_FACE_OK) return 1;
    int st = ix_face_detect(photo, "{\"maxFaces\":1}", json, sizeof json);
    if (st == IX_FACE_OK) puts(json);
    ix_face_close();
    return st == IX_FACE_OK ? 0 : 1;
}
```

A buffer that is too small returns `IX_FACE_ERR_BUFFER` and leaves the buffer unchanged. Status `0` includes an empty face list and a failed match.
