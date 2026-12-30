# Image and capture guidelines

Accuracy depends more on the photo than on anything else. These guidelines apply to every platform.

## Photos

| Item | Recommendation |
|---|---|
| Format | JPEG or PNG, 8-bit color |
| Face size | At least 80 pixels between the ears for recognition; 40 pixels is the detection minimum (`minFaceSize`) |
| Resolution | 640 × 480 to 1920 × 1080. Larger photos are slower to decode and are not more accurate |
| Pose | Yaw and pitch within ±25° for recognition and liveness; detection works to about ±60° |
| Light | Even light on the face; no strong backlight or hard shadows |
| Sharpness | No motion blur. `assessFaceQuality` reports `blurriness` (server) or a best-shot score |
| Occlusion | Eyes, nose, and mouth visible. Sunglasses, masks, and hands lower similarity and liveness scores |
| Compression | JPEG quality 85 or higher. Heavy compression lowers liveness and deepfake scores |
| Orientation | Upright faces are best. With `autoOrient` (default), a photo with no upright face is turned and searched again |

For an ID document photo, crop the document's portrait with some margin rather than sending the whole document.

## Camera capture

- Use the front camera at 640 × 480 or 1280 × 720.
- Ask the user to fill about a third to a half of the frame with their face, look at the camera, and remove sunglasses or masks.
- Use auto capture: the kits' `BestShotCapture` (web) and capture screens (Android, iOS) watch the best-shot score and take the frame when it reaches 0.6, or the best frame after 8 seconds. Settings: `identity.autoCaptureQuality` and `identity.autoCaptureSeconds`.
- Enroll only photos with a best-shot score of 0.4 or more (`identity.minEnrollQuality`).

## Liveness

- Passive liveness is tuned for live selfies from a phone or laptop camera. A photo that is not a fresh camera capture (a downloaded image, a scan, a re-saved web picture) often scores below 0.5 even when it shows a real person, so do not use stock photos to test it.
- Keep the whole face and some background in the frame: the check looks at the face, its surroundings, and the full image.
- Active liveness checks that the face follows random prompts and needs a steady stream of camera frames. The server-verified flow refuses frames closer than 60 ms apart (`liveness.minFrameIntervalMs`).
- For the strongest protection, combine passive liveness with active liveness and, on a server, deepfake detection.

## Video and tracking

Send every frame, or every second frame at 30 frames per second, to `submitFrame`. A face keeps its `trackId` while its box overlaps the previous frame's by 0.3 or more; it is dropped after 10 frames without it (`tracker.maxMissedFrames`). Lower frame rates break tracks on fast movement.

A broken track is not a lost person. With re-identification on (Recognition and Full), a face that comes back after leaving the view, or after its track ended, gets its earlier `personId` and a `personReturned` event. Re-identification reads a template from the track's first frames, so a returning person is recognized most reliably when they face the camera within a second of re-entering; a face seen only in profile may be counted as a new person. Raise `tracker.reidentifyThreshold` above 0.7 when look-alikes are merged, lower it when one person is split in two.
