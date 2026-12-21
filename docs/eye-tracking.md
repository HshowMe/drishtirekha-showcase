# Eye tracking

How camera mode turns a front-camera image into a point on the screen. [Back to README](../README.md)

<p align="center">
  <img src="../assets/pipeline.png" alt="Pipeline: camera, landmarks, 3D gaze, screen point, select, speak." width="100%">
</p>

## 1. Landmarks

MediaPipe Face Mesh runs with `refineLandmarks: true`, which returns 478 points including the irises. The iris centers are landmark 468 (right) and 473 (left). The front camera is mirrored, so X is flipped before use.

If MediaPipe cannot load, a tracking.js (Viola-Jones) face and eye detector is loaded as a fallback. It gives a coarser result and no blink-duration signal beyond eyes open or closed.

## 2. Head pose

The 3D positions of the nose landmarks are fitted with a PCA (a Jacobi eigen-decomposition of the 3×3 covariance matrix). The principal axes form a rotation matrix for the head, so the gaze can be computed in the head's own frame instead of the camera's.

## 3. Eye-sphere gaze

- **Lock.** At the end of calibration, each iris's 3D position is stored as an offset in the head-local frame. That offset is the eyeball center, with a fixed backward depth offset.
- **Per frame.** The current iris position minus the locked sphere center gives a gaze vector for each eye. The two are averaged and normalized.
- **Smoothing.** The gaze vector is averaged over the last 10 frames.
- **Angles.** The vector is converted to yaw and pitch in degrees, with the front-camera mirror taken into account.

## 4. Calibration

Calibration is automatic and needs no helper:

1. A center dot appears and the tracker waits until a face is found.
2. A 3-second countdown runs while the user looks at the dot.
3. The eye spheres are locked, and the current yaw and pitch are stored as the center offset, so looking at the center dot maps to the middle of the screen.
4. If the face is lost during the countdown, calibration restarts after one second.

The user can recalibrate from Settings at any time.

> Earlier versions used a 9-point tap calibration with a helper tapping each dot. That flow was replaced by the automatic one.

## 5. Screen mapping

Yaw and pitch, shifted by the stored center offset, are mapped linearly over a fixed range of **±15° yaw** and **±5° pitch** to screen X and Y, clamped to 0.02–0.98. The range is tuned for phone-sized screens.

An exponential moving average (α = 0.22) is applied last, and the result is posted to the app as `{type:'gaze', x, y, ear, eyesOpen}`.

## Debug panel

The tracker page has a debug overlay that shows camera size, model status, face found, EAR, iris position, gaze, eyes open or closed, frames per second and calibration state. It is used to check tracking during development.

## Limits

- The fixed ±15° / ±5° range is not personalized, so users who sit very close or far from the screen may see an offset.
- Accuracy depends on lighting, camera quality and head position, and has not been measured in a formal study.
- Camera mode needs the Express server and the jsDelivr CDN to be reachable. See [architecture](architecture.md).
