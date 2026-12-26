# Glossary

Terms used in this guide and in face recognition and liveness detection generally.

| Term | Meaning |
|---|---|
| 1:1 verification | Comparing one face with one claimed identity, such as a selfie with an ID photo. `verifyFace` and `compareFaces` |
| 1:N identification | Searching one face in a gallery of N enrolled people. `identifyFace` and the gallery operations |
| Active liveness | A liveness check where the user follows random challenges, such as turning the head or blinking |
| APCER | Attack presentation classification error rate: the share of attacks wrongly accepted as live |
| AUC | Area under the ROC curve; 1.0 means genuine and impostor scores never overlap |
| Best shot | The sharpest, most frontal frame of a face in a video, chosen for recognition |
| BPCER | Bona fide presentation classification error rate: the share of real people wrongly rejected as attacks |
| Deepfake detection | Detecting faces that were generated or swapped by software, such as in injected camera streams or uploaded photos |
| EER | Equal error rate: the error at the threshold where false accepts equal false rejects |
| eKYC | Electronic know your customer: remote identity verification during onboarding |
| FAR and FMR | False accept rate and false match rate: the share of different-person pairs wrongly accepted. Threshold choices are quoted at an FMR, such as 0.1% |
| FRR and FNMR | False reject rate and false non-match rate: the share of same-person pairs wrongly rejected |
| Gallery | A set of enrolled templates searched in 1:N identification |
| Head pose | The yaw (left and right), pitch (up and down), and roll (tilt) angles of the head |
| IoU | Intersection over union: the overlap of a detected box with the true box, from 0 to 1 |
| Landmarks | Points on the face, such as eye corners and the tip of the nose, used for alignment |
| MAE | Mean absolute error, for example the average difference in years between estimated and true age |
| Passive liveness | A liveness check on one or a few images with no user action |
| PAD | Presentation attack detection: detecting printed photos, screens, masks, and replays held to the camera |
| Pipeline | A set of models opened together for one group of operations, such as `face.identity.method3.v1` |
| Rank-1 | In 1:N identification, the share of searches whose first candidate is the right person |
| ROC curve | The trade-off between accepting genuine pairs and rejecting impostors as the threshold changes |
| TAR | True accept rate: the share of same-person pairs accepted, quoted at a given FMR |
| Template | A compact list of numbers describing a face, compared to decide if two faces match; it is not an image |
| Threshold | The score above which two faces match or a face is judged live |
| Tracking | Following each face across video frames with a stable id |
