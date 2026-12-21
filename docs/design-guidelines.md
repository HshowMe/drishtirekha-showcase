# Design guidelines

DrishtiRekha is a communication tool for people who can only move their eyes, so every design choice aims at accessibility, reliability and low fatigue. This page summarizes the design specification the app was built against. [Back to README](../README.md)

## Principles

- **Calm and clear.** Medical-grade clarity with a warm tone. Not sterile, not busy.
- **Large targets.** Minimum 200 dp for main buttons, so a slightly wrong gaze still lands on the right one.
- **Stack-only navigation.** No tabs or drawers. One screen, one decision.
- **Always an exit.** The emergency button is reachable from the home and phrase screens.

## Screens

| Screen | Purpose | Layout notes |
| --- | --- | --- |
| Calibration | Adapt tracking to the user | Center dot, countdown, skip option |
| Home | Choose a category | 2×3 grid of category cards (about 280×200 dp each), settings icon top-right, emergency button bottom-right |
| Phrases | Choose what to say | 4 to 6 full-width phrase buttons (180 dp or taller), back button, replay-last button |
| Emergency | Quick urgent phrases | Full-width buttons, large close button, dimmed background |
| Settings | Adjust and recalibrate | Large controls: tracking mode, language, dwell time slider, speak on select, haptics, recalibrate |

## Color

| Role | Value |
| --- | --- |
| Primary (selection, active) | `#00A86B` medical green |
| Background | `#FAFAFA` |
| Surface | `#FFFFFF` |
| Emergency | `#D32F2F` |
| Text primary / secondary | `#1A1A1A` / `#616161` |
| Gaze cursor | `#FFB74D` amber |
| Disabled | `#E0E0E0` |

Text and icon contrast aims for WCAG AAA (7:1).

## Category colors

Needs `#00A86B` · Pain `#FFB74D` · Emotions `#4FC3F7` · Requests `#9575CD` · Free Speech `#64B5F6` · Emergency `#D32F2F`

## Motion and feedback

- Selection feedback uses a circular progress ring around the target while the user dwells.
- Animations are short (about 300 ms, ease-out) so they do not tire the eye.
- The gaze cursor ignores the system reduce-motion setting so it never disappears.
- Shadows are used only on the floating emergency button.

## Icons

Flat, high-contrast icons, at least 256 px, readable at a distance: the app icon (a green eye in a circle) and one icon per category.

<p align="center">
  <img src="../assets/category-needs.png" width="72" alt="Needs">
  <img src="../assets/category-pain.png" width="72" alt="Pain">
  <img src="../assets/category-emotions.png" width="72" alt="Emotions">
  <img src="../assets/category-requests.png" width="72" alt="Requests">
  <img src="../assets/category-speech.png" width="72" alt="Free Speech">
  <img src="../assets/category-emergency.png" width="72" alt="Emergency">
</p>
