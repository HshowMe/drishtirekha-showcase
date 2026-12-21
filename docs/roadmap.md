# Roadmap

Status as of the current prototype. [Back to README](../README.md)

## Available today

| Area | What works |
| --- | --- |
| Tracking modes | Apple Eye Tracking, camera (MediaPipe Face Mesh), off |
| Gaze | 3D head-pose and eye-sphere gaze, automatic 3-second calibration, fixed-range mapping, smoothing |
| Selection | Dwell ring (1–4 s) and intentional-blink selection |
| Phrases | 6 categories, 34 bilingual phrases, speech, replay of the last phrase |
| Emergency | Emergency screen reachable from the home and phrase screens |
| Settings | Language, dwell time, tracking mode, recalibration, speak on select, haptics |
| Web | Mouse used as the gaze pointer for development |

## Planned (from the project plan)

| Item | Why |
| --- | --- |
| Editable phrases, favorites, most-used first | Make the phrase list personal and faster to use |
| Offline Bangla and English speech (Coqui TTS was planned) | Speech that does not depend on device voices |
| Camera mode fully offline | Inline the tracker page into the WebView and bundle MediaPipe and tracking.js locally. Today it needs the server and the CDN |
| Head-shake cancel gesture | A second way to cancel a selection |
| Native Android pipeline (CameraX + MediaPipe) | Tracking without a WebView and server |
| Testing with real users in different lighting | Measure accuracy, false blinks and fatigue |

## Known limits

- **Not offline.** Camera mode needs a reachable HTTPS server for the tracker page and the jsDelivr CDN for MediaPipe and tracking.js. Apple Eye Tracking mode and speech do not use that path.
- **No accuracy figures.** Gaze accuracy has not been measured in a formal study.
- **Fixed gaze range.** The mapping uses a fixed ±15° yaw and ±5° pitch range rather than a per-user fit.
- **Device voices.** Bangla speech quality depends on the voices installed on the device.
- **Fallback is coarse.** The tracking.js fallback only reports eyes open or closed and is less accurate than MediaPipe.
- **Not a medical device.** The app has not been clinically validated and must not be the only way a person can call for help.
