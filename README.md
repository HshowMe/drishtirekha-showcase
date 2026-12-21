<div align="center">

<img src="assets/hero.png" alt="DrishtiRekha: eye-controlled communication for people who can only move their eyes. Camera gaze, dwell or blink to select, spoken aloud in Bangla and English." width="100%">

<br>

<img alt="Status: active research and development" src="https://img.shields.io/badge/status-active%20development-00A86B?style=for-the-badge&labelColor=E6EAEE&color=00A86B">
<img alt="Not a medical device" src="https://img.shields.io/badge/not%20a-medical%20device-D32F2F?style=for-the-badge&labelColor=E6EAEE">
<img alt="Platforms: iOS, Android, Web" src="https://img.shields.io/badge/platforms-iOS%20%C2%B7%20Android%20%C2%B7%20Web-00A86B?style=for-the-badge&labelColor=E6EAEE">
<img alt="Languages: English and Bangla" src="https://img.shields.io/badge/languages-English%20%C2%B7%20Bangla-9575CD?style=for-the-badge&labelColor=E6EAEE">

<h3>Look at a button. Hold your gaze or blink on purpose.<br>The phone says the phrase for you.</h3>

[How it works](#how-it-works) · [Screens](#screens) · [Phrases](#phrases--languages) · [Architecture](#architecture--stack) · [Status & roadmap](#status--roadmap) · [Docs](#documentation)

</div>

> [!IMPORTANT]
> **DrishtiRekha is an ongoing research and development project. It is not a medical device and has not been validated for clinical use.**
> The project explores accessible, computer vision-based communication technologies. It is intended to support communication, not replace a caregiver, a call button or emergency services. Gaze accuracy depends on lighting, camera and head position, and formal performance evaluation remains an important research objective.

---

## What DrishtiRekha is

DrishtiRekha is a communication app for people who are paralysed and can only move their eyes, for example because of motor neuron disease. The front camera of an ordinary phone follows the user's gaze, a cursor shows where they are looking, and large buttons hold everyday phrases. When a phrase is selected, the phone speaks it. It runs in **Bangla** and **English**, and it was built to be tried first in Bangladesh.

It follows four rules:

- **Build for tired eyes.** Targets are at least 200 dp, contrast aims for WCAG AAA (7:1), navigation is a plain stack with no tabs, and nothing needs a drag or a small tap.
- **Use the phone you already have.** Front camera only, no eye-tracker hardware. On iPhone it can hand over to Apple's built-in Eye Tracking instead.
- **Two forgiving ways to select.** Hold the gaze until the ring fills (2 s by default), or blink on purpose while on a target. Natural blinks are filtered out.
- **Say it out loud, and say it again.** Speech uses the device voice at a slowed rate, and the last phrase can be replayed.

## Key capabilities

<table>
<tr>
<td width="33%" valign="top">

### 👁️ Three tracking modes
Apple Eye Tracking (hover + dwell), camera tracking with MediaPipe Face Mesh, or off. The choice is saved in settings.

</td>
<td width="33%" valign="top">

### 🎯 3D gaze
478 face landmarks with iris refinement, head pose from a PCA of nose landmarks, a locked eye-sphere model, then yaw and pitch mapped to the screen.

</td>
<td width="33%" valign="top">

### ⏱️ Dwell selection
A progress ring fills while the user looks at a button. Dwell time is configurable from 1 to 4 s, 2 s by default.

</td>
</tr>
<tr>
<td valign="top">

### 😉 Intentional blink
Eye aspect ratio below 0.21 for 2 to 8 frames counts as a deliberate blink, followed by a 12-frame cooldown.

</td>
<td valign="top">

### 🗣️ Bilingual speech
34 starter phrases in 6 categories, each with an English and a Bangla text, spoken with `expo-speech`.

</td>
<td valign="top">

### 🚨 Emergency access
A red button on the home and phrase screens opens four urgent phrases, such as "Help me now!" and "Call ambulance!".

</td>
</tr>
</table>

## Screens

<p align="center">
  <img src="assets/screen-calibration.png" alt="Illustrative mock-up of the calibration screen: one green centre dot inside a 3-second countdown ring." width="30%">
  <img src="assets/screen-home.png" alt="Illustrative mock-up of the home screen: six large category cards and a red emergency button." width="30%">
  <img src="assets/screen-phrases.png" alt="Illustrative mock-up of the phrase screen: large phrase buttons with a dwell ring filling on one of them." width="30%">
</p>

<p align="center"><sub><b>Calibration · Home · Phrases.</b> These are illustrative mock-ups of the layouts, not screenshots. Real screenshots will replace them. Calibration is automatic: the user looks at the centre dot for about 3 seconds.</sub></p>

## How it works

<p align="center">
  <img src="assets/pipeline.png" alt="DrishtiRekha pipeline: camera, face landmarks, 3D gaze, screen point, select by dwell or blink, speak." width="100%">
</p>

| Stage | What happens |
| --- | --- |
| **1 · Capture** | The Expo app loads a tracker page from its Express server (`/eyetracker`) into a hidden WebView and grants it camera access. |
| **2 · Landmarks** | MediaPipe Face Mesh with `refineLandmarks: true` returns 478 points. Iris centers are landmarks 468 and 473. If MediaPipe cannot load, a tracking.js (Viola-Jones) fallback takes over. |
| **3 · Gaze** | Head rotation comes from a PCA of the 3D nose landmarks. During the 3-second automatic calibration the user looks at the center dot, and the iris position is stored in the head's local frame as an eye-sphere offset. Each frame, iris minus sphere center gives a gaze vector per eye, averaged over 10 frames and converted to yaw and pitch. |
| **4 · Mapping** | Yaw and pitch are offset by the center angle captured at calibration, then mapped linearly over a fixed range of ±15° yaw and ±5° pitch to screen X and Y (clamped to 0.02–0.98). An exponential moving average (α = 0.22) steadies the cursor. The result is posted to React Native as `{type:'gaze', x, y, ear, eyesOpen}`. |
| **5 · Selection** | A dwell timer fills a ring on the target. A blink with EAR < 0.21 lasting 2 to 8 frames while on a target also selects it. |
| **6 · Speech** | `expo-speech` speaks the phrase with language `en-US` or `bn-BD` at rate 0.85. The last phrase can be replayed. |

```mermaid
flowchart LR
    A[Look at a button] --> B[Cursor follows gaze]
    B --> C{Select how?}
    C -- hold gaze --> D[Dwell ring fills<br>2 s default]
    C -- blink on purpose --> E[Intentional blink<br>EAR &lt; 0.21, 2-8 frames]
    D --> F[Phrase selected]
    E --> F
    F --> G[Spoken aloud]
    G --> H[Replay last phrase]
```

More detail: [docs/eye-tracking.md](docs/eye-tracking.md), [docs/selection-and-blink.md](docs/selection-and-blink.md).

## Phrases & languages

Six categories, 34 phrases, each stored with an English and a Bangla text. Phrases and the last-spoken phrase are kept on the device.

| Category | Count | Examples (English / বাংলা) |
| --- | --- | --- |
| <img src="assets/category-needs.png" width="22" alt=""> Needs | 6 | I need water / আমার জল দরকার · I need my medicine / আমার ওষুধ দরকার |
| <img src="assets/category-pain.png" width="22" alt=""> Pain | 6 | My head hurts / আমার মাথা ব্যথা · I feel dizzy / আমার মাথা ঘুরছে |
| <img src="assets/category-emotions.png" width="22" alt=""> Emotions | 6 | I am tired / আমি ক্লান্ত · Thank you / ধন্যবাদ |
| <img src="assets/category-requests.png" width="22" alt=""> Requests | 6 | Please call the doctor / ডাক্তার ডাকুন · Please wait / অপেক্ষা করুন |
| <img src="assets/category-speech.png" width="22" alt=""> Free Speech | 6 | Yes / হ্যাঁ · No / না · Please repeat / আবার বলুন |
| <img src="assets/category-emergency.png" width="22" alt=""> Emergency | 4 | Help me now! / এখনই সাহায্য করুন! · Call ambulance! / অ্যাম্বুলেন্স ডাকুন! |

More detail: [docs/phrases-and-languages.md](docs/phrases-and-languages.md).

## Architecture & stack

Camera mode follows one path, in this order. Apple Eye Tracking mode does not use it.

<p align="center">
  <img src="assets/architecture.png" alt="DrishtiRekha camera-mode path: the Expo app requests the tracker page over HTTPS from the Express server, loads it into a hidden WebView, which loads MediaPipe and tracking.js from the jsDelivr CDN and posts gaze data back to the app." width="100%">
</p>

| Layer | Technology |
| --- | --- |
| App | Expo 54 · React Native 0.81 · React 19 · React Navigation (stack) · Reanimated · react-native-svg |
| Eye tracking | MediaPipe Face Mesh in `react-native-webview` · tracking.js fallback · Apple Eye Tracking on iOS (hover + dwell) |
| Speech & storage | `expo-speech` (`en-US`, `bn-BD`) · `@react-native-async-storage/async-storage` |
| Server | Express 5 (tracker page at `/eyetracker`, static host) · Drizzle ORM + `pg` present for later use |

More detail: [docs/architecture.md](docs/architecture.md).

### Defaults & tuning

| Setting | Default | Setting | Default |
| --- | --- | --- | --- |
| Dwell time | 2000 ms (1000–4000 ms slider) | Blink threshold (EAR) | 0.21 in the tracker |
| Intentional blink | 2 to 8 frames | Blink cooldown | 12 frames |
| Gaze smoothing | 10-frame average, EMA α 0.22 | Tracking mode | Off until chosen |
| Language | English (Bangla in settings) | Speech rate | 0.85 |

## Development Status & Research Roadmap

| ✅ Current Implementation | 🧭 Ongoing Development & Research Directions |
| --- | --- |
| Three tracking modes: Apple, camera, off | Editable phrases, favorites and most-used first |
| MediaPipe 3D gaze with automatic calibration | Offline Bangla and English speech (Coqui TTS was planned) |
| Dwell ring and intentional-blink selection | Run camera mode fully offline: inline the tracker page into the WebView and bundle MediaPipe and tracking.js locally (today it needs the server and the CDN) |
| 6 categories, 34 bilingual phrases, speech and replay | Head-shake cancel gesture |
| Emergency screen reachable from home and phrase screens | Native Android pipeline (CameraX + MediaPipe) |
| Settings: language, dwell time, tracking mode, recalibration, speak on select, haptics | Testing with real users across lighting conditions, with measured accuracy |
| Web mode: mouse as gaze | |

**Current technical considerations.** Camera-based tracking currently requires a reachable HTTPS server for the tracker page and the jsDelivr CDN for MediaPipe and tracking.js. Offline operation and local model integration are ongoing development objectives. Apple Eye Tracking mode and speech do not depend on this camera-tracking infrastructure. Formal gaze accuracy evaluation across different lighting conditions, camera configurations and user characteristics remains an important research direction. Bangla voice quality depends on the `bn-BD` voices available on the device. Full development roadmap: [docs/roadmap.md](docs/roadmap.md).

## Documentation

| Doc | What's inside |
| --- | --- |
| [Architecture](docs/architecture.md) | App, tracker page, hidden WebView and server, message format |
| [Eye tracking](docs/eye-tracking.md) | Face Mesh landmarks, head pose, eye-sphere model, calibration, smoothing, fallback |
| [Selection & blink](docs/selection-and-blink.md) | Dwell timer, EAR, natural vs intentional blinks, Apple Eye Tracking mode |
| [Design guidelines](docs/design-guidelines.md) | Target sizes, palette, screen-by-screen layout |
| [Phrases & languages](docs/phrases-and-languages.md) | Categories, phrase format, Bangla text, speech settings |
| [Roadmap](docs/roadmap.md) | Status, open work, known limits |

## Project Origin, Development Team & Academic Supervision
## Project Origin

DrishtiRekha originated as an initiative to explore accessible, computer vision-based communication technologies for individuals with severe motor impairments. The project focuses on developing an affordable, eye-controlled communication system using readily available smartphone hardware, with particular consideration for accessibility and bilingual communication in the Bangladeshi context.

The initiative brings together research and development in artificial intelligence, computer vision, mathematical methods, and software engineering to advance accessible human-computer interaction.

Founders & Development Team

**Md Mashrur Islam** — Co-Founder, Technical Lead & AI Researcher.

Research and technical leadership in computer vision, gaze estimation, machine learning, and accessible AI systems, alongside the development of the project's technical direction and architecture.

**Hashem Bin Sumait M.A.** — Co-Founder & Lead Software Developer.

Software architecture, application development, system integration, and implementation of the DrishtiRekha platform.

Academic Supervision

**Yuri Ivanskiy** — Candidate of Physical and Mathematical Sciences, Associate Professor, Department of Economic Cybernetics.

Contact

For academic collaboration, research inquiries, technical discussions, or project-related correspondence:

**Md Mashrur Islam**

Email: **m.mashrur.islam@gmail.com**

Institutional affiliation: Saint Petersburg State University, Faculty of Mathematics and Mechanics, Saint Petersburg, Russia.


## Disclaimer

DrishtiRekha is research software. It is **not** a medical device, it has **not** been cleared or approved by any regulator, and it is **not** a substitute for care, monitoring or emergency services. Tracking can fail in poor light, with movement, or when the face is partly hidden, so a caregiver should always be able to hear and respond.

---

<p align="center"><sub>© DrishtiRekha. All rights reserved. This repository is documentation only.</sub></p>
