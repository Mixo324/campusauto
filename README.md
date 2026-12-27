# CampusAuto 1.5

An Android helper for **Campus.life** that runs your daily Check-In and Check-Out at the times you set.

## Download

Go to the latest release: **[CampusAuto 1.5](https://github.com/Mixo656/campusauto/releases/latest)**

- `CampusAuto-1.5.apk` — signed installable APK (Android 8.0+)
- `CampusAuto-1.5-demo.mp4` — full demo video (2 min 29 s, with sound)
- `02-setup-annotated.png` — annotated home screen
- `01-home.png` — raw home screen screenshot

## Demo video

[![CampusAuto demo: install, enable Accessibility, set times, save and test check-in](demo/demo-preview.gif)](https://github.com/Mixo656/campusauto/releases/download/v1.5/CampusAuto-1.5-demo.mp4)

**▶ [Watch the full demo video with sound (2 min 29 s)](https://github.com/Mixo656/campusauto/releases/download/v1.5/CampusAuto-1.5-demo.mp4)**

The recording shows a real install and setup on the realme phone: installing the APK, allowing the restricted Accessibility setting, turning on **CampusAuto Check-In Service**, changing the check-in time to 07:35 AM, saving the schedule, and testing a check-in in Campus.life with manual QR entry (`152092`).

The preview above loops the key moments without sound. The full video has the original audio.

## Setup guide

**→ [CampusAuto 1.5 — Install and Setup Guide](guide/SETUP.md)**

The guide covers install, enabling the Accessibility service, times and details, scheduling, testing, and keeping the app alive in the background. It includes screenshots.

## Quick start

1. Uninstall any older CampusAuto (v1.5 uses a new signing key).
2. Install `CampusAuto-1.5.apk`. Keep Play Protect on; if it warns, tap **More details → Install anyway**.
3. Open the app, tap **Step 1 · Enable Accessibility Service**, and turn on **CampusAuto Check-In Service**.
4. Set your times and details, switch on **Enable Daily Auto Schedule**, then tap **Step 2 · Save & Schedule Alarms**.
5. Run **Test Check-In Now** once and check **Recent Log**.

## What's new in 1.5

- Clearer layout and text, fixed broken dash in the status line.
- Fallback alarm when exact alarms are not allowed, plus a prompt to allow **Alarms & reminders**.
- Test buttons open Accessibility settings when the service is off.

## Notes

- The release signing keystore and password are **not** stored in this repository.
- Only the APK and this guide are published here.
