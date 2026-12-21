# Selection and blink

How a look becomes a choice. [Back to README](../README.md)

## Two ways to select

| Way | How it works |
| --- | --- |
| **Dwell** | The user holds their gaze on a button. A progress ring fills around it, and when it completes the button is selected. Default 2000 ms, adjustable from 1000 to 4000 ms in Settings. |
| **Intentional blink** | While the gaze is on a button, a deliberate blink selects it without waiting for the ring to fill. |

```mermaid
flowchart LR
    A[Gaze on a button] --> B[Dwell ring fills]
    A --> C[Blink on purpose]
    B -- ring completes --> D[Selected]
    C --> D
    D --> E[Phrase spoken, haptic tap]
```

## Blink detection

Blinks are detected with the eye aspect ratio (EAR), computed from the eye-contour landmarks:

```
EAR = (|p2 - p6| + |p3 - p5|) / (2 * |p1 - p4|)
```

EAR drops sharply when the eye closes. In the tracker page:

| Parameter | Value |
| --- | --- |
| Closed-eye threshold | EAR < 0.21 |
| Intentional blink length | 2 to 8 consecutive frames |
| Cooldown after a blink | 12 frames |

- A closure shorter than 2 frames is treated as noise.
- A closure longer than 8 frames is treated as the eyes resting closed, not a selection.
- The cooldown stops one blink from selecting twice.

When the tracker detects an intentional blink it posts `intentionalBlink` to the app. The app selects the target the gaze is currently on, and does nothing if there is none.

## Apple Eye Tracking mode

On iPhone the user can switch to Apple's built-in Eye Tracking (Settings → Accessibility → Eye Tracking). In this mode the system moves the pointer, the app's components receive hover events, and the `useDwellHover` hook runs the same dwell ring. The camera pipeline and server are not used.

## Feedback

- A progress ring around the target shows the dwell.
- The amber gaze cursor follows the gaze and ignores the system reduce-motion setting.
- A selection plays a haptic tap (can be turned off) and, if "Speak on select" is on, speaks the phrase.

## Settings that affect selection

| Setting | Options |
| --- | --- |
| Tracking mode | Apple, camera, off |
| Dwell time | 1.0 to 4.0 s |
| Speak on select | on / off |
| Haptic feedback | on / off |
| Recalibrate | restarts automatic calibration |
