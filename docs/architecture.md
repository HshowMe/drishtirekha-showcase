# Architecture

DrishtiRekha has three parts: the Expo app, a hidden WebView that does the eye tracking, and a small Express server that serves the tracker page. [Back to README](../README.md)

<p align="center">
  <img src="../assets/architecture.png" alt="Camera-mode path: app to Express over HTTPS, tracker HTML into hidden WebView, scripts from the jsDelivr CDN, gaze data posted back." width="100%">
</p>

## Camera-mode path

Camera mode runs in this order. Apple Eye Tracking mode does not use it.

1. **App → server.** The app builds `https://<EXPO_PUBLIC_DOMAIN>/eyetracker` (falling back to `https://localhost:5000/eyetracker`) and points a hidden `react-native-webview` at it. HTTPS is required for camera access.
2. **Server → WebView.** The Express route `GET /eyetracker` returns the tracker HTML and sets camera permissions headers. The WebView is granted camera access (`mediaCapturePermissionGrantType="grant"`).
3. **WebView → CDN.** The tracker page loads MediaPipe Face Mesh (and, if that fails, tracking.js) from the jsDelivr CDN.
4. **WebView → app.** The page runs continuously and posts messages to React Native with `postMessage`.

Because of steps 1 and 3, camera mode needs a reachable server and the CDN every time it starts. It does not work offline today.

## Messages from the tracker page

| Message `type` | Meaning |
| --- | --- |
| `ready` | Camera and model are up |
| `calibrationStarted` / `calibrationComplete` | Automatic calibration progress |
| `gaze` | `{x, y, ear, eyesOpen}`: smoothed screen position (0–1), eye aspect ratio, eyes open flag |
| `intentionalBlink` | A deliberate blink was detected |
| `error` | The tracker could not start (camera denied, model failed) |

The app sends `recalibrate` back to restart calibration.

## App structure

| Part | Role |
| --- | --- |
| `EyeTrackingContext` | App-wide tracking state: gaze position, blink status, dwell progress and target, enable/disable/recalibrate, dwell and blink callbacks |
| `EyeTrackingCamera` | Hosts the hidden WebView and forwards its messages into the context |
| `GazeIndicator` | Amber cursor that follows the gaze, with a dwell progress animation. It ignores the system reduce-motion setting so the cursor stays visible |
| Gaze-aware components | Category cards, phrase buttons, the emergency button, language toggle and replay button show a dwell ring and select on dwell or blink |
| `useDwellHover` | Hover-based dwell for Apple Eye Tracking mode |
| Screens | Calibration, home (categories), phrases, emergency, settings. Navigation is a plain stack |
| Storage | Settings, calibration values, phrases and the last phrase are kept in AsyncStorage on the device |

## Server

Express 5 serves `/eyetracker`. Drizzle ORM and `pg` are in the dependencies for later use; the current app does not store data on the server.
