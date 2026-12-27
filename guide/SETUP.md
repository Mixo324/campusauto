# CampusAuto 1.5 — Install and Setup Guide

CampusAuto is an Android helper for **Campus.life**. At the times you choose, it opens Campus.life, taps Check-In or Check-Out, and fills the QR / manual code for you.

Latest APK: [CampusAuto-1.5.apk](https://github.com/Mixo656/campusauto/releases/download/v1.5/CampusAuto-1.5.apk)

Video walkthrough: [CampusAuto 1.5 demo (2 min 29 s, with sound)](https://github.com/Mixo656/campusauto/releases/download/v1.5/CampusAuto-1.5-demo.mp4)

> **Good to know:** v1.5 is tested on a realme RMX3241 (Android 14). It installs and opens correctly.
>
> v1.5 is signed with a **new key**. If CampusAuto 1.4 or older is on the phone, uninstall it first. You will need to turn the service on again and re-enter your details.

---

## 1. Install the app

1. Download **CampusAuto-1.5.apk** to the phone:
   - Tap the APK link above on the phone, **or**
   - Copy the APK to the phone's **Download** folder.
2. **Old version?** Uninstall it first: **Settings → Apps → CampusAuto → Uninstall**. (Android will refuse to update over v1.4 because the signing key is different.)
3. Open **Files** (File Manager) → **Downloads** → tap **CampusAuto-1.5.apk**.
4. If Android asks *"Allow installs from this source?"*, tap **Allow** for the Files app only.
5. If Play Protect shows *"Unsafe app blocked"* or *"Scan app?"*, tap **More details → Install anyway**. Keep Play Protect **on** — do not turn it off.
6. Tap **Install**, wait, then tap **Open**.

---

## 2. What the main screen looks like

![CampusAuto 1.5 home screen with numbered setup steps](02-setup-annotated.png)

Raw screenshot: [01-home.png](01-home.png)

The five numbered boxes match the steps below.

---

## 3. Enable the Accessibility Service (Step 1)

CampusAuto needs Accessibility to tap buttons inside Campus.life.

1. Open **CampusAuto**. The top line says *"Service status: OFF - tap button below to enable"*.
2. Tap **Step 1 · Enable Accessibility Service**. The phone's Accessibility settings open.
3. Find **CampusAuto** in the list (it is usually under **Downloaded apps**).
4. Tap it, turn on **CampusAuto Check-In Service**, then confirm **Allow**.
5. Go back to CampusAuto. The status line should now say **Service status: CONNECTED (Ready)**.

If you tap a Test button while the service is off, v1.5 opens these Accessibility settings for you.

---

## 4. Set your times (Step 2)

1. Tap the **Check-In Time (tap to change)** button (default **09:00 AM**).
2. Pick your check-in time and tap **OK**.
3. Tap the **Check-Out Time (tap to change)** button (default **05:00 PM**).
4. Pick your check-out time and tap **OK**.

---

## 5. Check your details (Step 3)

1. Confirm **Campus Name** and **Event Name**. Tap the field and type if you need to change it.
2. Enter the **QR Code (for Manual Entry, optional)** number. This number is typed only when Campus.life opens the manual-entry screen instead of the QR scanner.

---

## 6. Turn on the schedule (Step 4) and save (Step 5)

1. Scroll to **Enable Daily Auto Schedule** and switch it **on**.
2. Scroll down and tap **Step 2 · Save & Schedule Alarms**.
3. If Android opens **Alarms & reminders** (or asks *"Allow alarms & reminders?"*), turn it on for CampusAuto, then go back to the app.
4. Tap **Step 2 · Save & Schedule Alarms** again if the app asks you to retry.
5. Check the **Recent Log** at the bottom. It shows the next check-in and check-out times.

> On phones where "Alarms & reminders" is not allowed, v1.5 still schedules a normal alarm so the run is not lost. Allowing exact alarms makes it more punctual.

---

## 7. Test it once

1. Keep the phone **unlocked** and make sure you are logged in to **Campus.life**.
2. Tap **Test Check-In Now** (or **Test Check-Out Now**).
3. CampusAuto switches to Campus.life, taps the check-in / check-out button, and fills the QR / manual code.
4. Come back to CampusAuto and read **Recent Log**.

If the test fails:

- Check that the status says **CONNECTED (Ready)**.
- Check that Campus.life is logged in and shows the Check-In / Check-Out screen.
- Re-enable the Accessibility Service if it was turned off.

---

## 8. Keep it running in the background

1. **Settings → Apps → CampusAuto → Battery** → choose **Allow background activity** / **Unrestricted** (wording depends on the phone).
2. **Settings → Apps → CampusAuto → Alarms & reminders** → allow.
3. Do **not** force-stop or "deep clear" CampusAuto. That can turn off its Accessibility Service.
4. After a phone restart, open CampusAuto and check that the status still says **CONNECTED (Ready)**.
5. Scheduled runs need the phone **unlocked**, because Accessibility has to tap on screen.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| *"App not installed"* or *"signatures do not match"* | Uninstall the old CampusAuto, then install v1.5 again. |
| **CampusAuto Check-In Service** is greyed out or shows *"Restricted setting"* | Android blocks Accessibility for apps installed outside the Play Store until you allow it. Open **Settings → Apps → CampusAuto → three-dot menu (top right) → Allow restricted settings**, then turn the service on again. |
| Status still says **OFF** | Open Accessibility settings and turn on **CampusAuto Check-In Service**. |
| Nothing happens at the scheduled time | Allow **Alarms & reminders**, set battery to **Unrestricted**, keep the phone unlocked, and check **Recent Log**. |
| Play Protect warns about the APK | Tap **More details → Install anyway**. Keep Play Protect on. This is normal for apps installed outside the Play Store. |
| Details look wrong after uninstalling v1.4 | Uninstalling cleared the saved details. Enter them again and tap **Step 2 · Save & Schedule Alarms**. |

---

## What changed in 1.5

- New, clearer screen layout and wording (fixed the broken dash in the status line).
- If exact alarms are not allowed, the app now falls back to a normal alarm instead of failing silently.
- The Save button asks for **Alarms & reminders** permission when it is needed.
- **Test Check-In / Check-Out** buttons open Accessibility settings when the service is off.
- Version 1.5 (versionCode 5).

---

## File details

| | |
|---|---|
| File | `CampusAuto-1.5.apk` |
| Size | 132,819 bytes |
| Package | `com.campusauto.app` |
| Version | 1.5 (versionCode 5) |
| Min Android | 8.0 (API 26) |
| Target Android | 14 (API 34) |
| Signing | APK Signature Scheme v2 + v3 |
| SHA-256 | `b270cb52bd3594628b3f568632c19663475c41de6b8dfb3ff3d244c5fa7c0aff` |

To check the file on a computer: `sha256sum CampusAuto-1.5.apk` (Linux) or `certutil -hashfile CampusAuto-1.5.apk SHA256` (Windows).
