# Raksha

> An on-device AI emergency companion for people who cannot freely use their phone when they feel unsafe.

Built by team ARC Syndicate for the iQOO Builders Cup 2026.

![Status: Concept stage](https://img.shields.io/badge/Status-Concept%20stage-lightgrey)

**Status:** Concept stage. This project is an idea submission for the **iQOO Builders Cup 2026 (India)** under the **Open Innovation** track. The prototype has not been built yet, and none of the features described below are implemented or tested. There are no benchmark numbers, user figures, accuracy claims, or live demos yet.

*Note: "Raksha" is a placeholder name for this submission and can be renamed later.*

## Table of contents

- [The problem](#the-problem)
- [Our solution](#our-solution)
- [How it works](#how-it-works)
- [Role of the smartphone](#role-of-the-smartphone)
- [On-device AI features (planned)](#on-device-ai-features-planned)
- [Privacy and safety by design](#privacy-and-safety-by-design)
- [Known limitations](#known-limitations)
- [Planned tech stack](#planned-tech-stack)
- [Business model](#business-model)
- [Roadmap](#roadmap)
- [Team](#team)
- [License](#license)

## The problem

When someone feels unsafe during a late-night cab ride, on an isolated road, or around a threatening person, they often cannot unlock their phone, open an app, or place a call.

Even if they start recording, evidence saved only on the phone is lost if the device is snatched, switched off, or damaged. In many cases, family members find out about an incident far too late to help.

This affects many people in everyday situations, including:

- Women travelling alone
- Students commuting early or late
- Night-shift workers
- Elderly people living alone

## Our solution

Raksha is a planned Android safety app designed around minimal interaction under stress. The proposed design works like this:

1. **Discreet trigger:** One discreet trigger starts security mode, such as a hardware-button or gesture shortcut. The exact trigger depends on Android platform limits and is still being decided and tested during prototyping.
2. **Silent recording and tracking:** Once started, the phone silently records video and audio and tracks location using GPS, falling back to network or IP location as an approximate estimate if location is off.
3. **Continuous encrypted upload:** Recordings are broken into short encrypted chunks and uploaded continuously, so evidence can survive even if the phone is lost or damaged.
4. **Periodic check-in:** The phone gives a gentle vibration at regular intervals. The user confirms they are safe with a double tap. If they tap in time, recording continues and the check-in repeats.
5. **Relative alert:** If there is no response to the check-in, trusted relatives receive an alert with live location, audio, and video.
6. **Optional 112 escalation:** If no relative responds within 5 minutes, the app escalates to emergency services through the official 112 channel. This only happens if the user opted in during setup.
7. **Duress mode:** If an attacker forces the user to turn the app off, it shows a fake shutdown screen while continuing to run in the background and alerting relatives.

None of these steps are implemented yet; they describe the architecture we plan to prototype.

## How it works

```mermaid
flowchart TD
  A[Discreet trigger] --> B[Security mode on]
  B --> C[Record video and audio]
  B --> D[Track location: GPS, else network or IP]
  C --> E[Check-in prompt: double-tap to confirm]
  D --> E
  E -->|Tapped in time| F[Keep recording]
  F --> E
  E -->|No response| G[Alert relatives: live GPS, audio, video]
  C -.->|Attacker forces app off| H[Fake shutdown: looks off, runs on]
  H --> G
  G --> I{Relative responds within 5 min?}
  I -->|Yes| J[Relative takes over]
  I -->|No| K[Escalate to police via 112]
```

Step by step:

1. The user fires the discreet trigger, turning on security mode.
2. Video and audio recording start alongside location tracking (GPS when available, network or IP location as an approximate fallback).
3. The app sends a periodic vibration check-in asking for a double tap.
4. A timely double tap keeps security mode running and schedules the next check-in.
5. A missed check-in sends an alert with live location, audio, and video to trusted relatives.
6. If someone forces the app to close during recording, duress mode shows a fake shutdown screen, keeps running in the background, and alerts relatives.
7. If a relative responds within 5 minutes, they take over monitoring.
8. If no relative responds within 5 minutes, and the user opted in during setup, the app escalates via India's official 112 emergency channel.

## Role of the smartphone

The planned design relies on hardware already present in a typical Android phone, without requiring extra accessories:

- **Camera:** Records video evidence once security mode starts and supports planned on-device number plate reading.
- **Microphone:** Records audio evidence during an active emergency and feeds planned distress sound and safe-word detection.
- **GPS:** Provides primary location tracking, with network or IP-based location used as an approximate fallback when GPS is unavailable or switched off.
- **Sensors:** Uses the accelerometer for planned fall and struggle detection.
- **Vibration:** Delivers discreet check-in prompts without waking the screen or playing a sound.
- **On-device AI:** Runs detection, OCR, and incident summarization locally on the phone so core checks do not depend on a fast or stable internet connection.

## On-device AI features (planned)

All AI features below are planned and have not been built, trained, or evaluated yet:

- **Distress sound detection:** Detect screams, the word "help", and a user-chosen safe word in Tamil, Hindi, and English.
- **Motion analysis:** Detect potential falls or struggles from accelerometer patterns.
- **Vehicle number plate reading:** Read vehicle number plates from the camera feed using on-device OCR.
- **Incident summary:** Generate a short text summary of the event using a small local model so relatives and police can review key details quickly.

**Why run AI on the phone?**

- **Works with weak internet:** Local detection continues even in low-signal areas such as basements, highways, or crowded transit routes.
- **Faster response:** Checks happen on the device without waiting for a server round trip.
- **Better privacy:** Raw audio, video, and sensor data stay on the phone until an emergency alert is actually active.

## Privacy and safety by design

These are the design rules we plan to follow from the start:

- **Nothing records until triggered:** The app does not record audio or video in the background before the user starts security mode.
- **Clear setup screen:** During onboarding, the app shows exactly who will be notified and when.
- **Encrypted data and expiring links:** Uploaded chunks are planned to be encrypted, and shared access links will expire automatically.
- **No data selling:** User data will not be sold or shared for advertising.
- **Opt-in police escalation:** Escalation to 112 is turned off unless the user explicitly enables it during setup.

**Disclaimer:** Raksha is planned as an additional safety aid and does not replace emergency services, personal safety judgment, or official helpline channels. A real public launch would require formal legal review covering recording consent laws and data protection obligations, including India's Digital Personal Data Protection (DPDP) Act, 2023.

## Known limitations

We want to be upfront about practical constraints in this concept:

- **Power-button access on Android:** Stock Android generally does not allow a normal third-party app to intercept the power button, so the final trigger may need to use an alternative shortcut or gesture.
- **Location fallback accuracy:** If location services are turned off, network or IP fallback can only give an approximate area, not precise GPS coordinates.
- **Background recording visibility and battery:** Modern Android versions require a visible foreground notification during background recording, and continuous camera, mic, GPS, and AI processing will consume significant battery.
- **Direct police integration:** Sending alerts directly into police dispatch systems requires official partnerships and approvals. The planned prototype will rely on the standard 112 channel instead.

## Planned tech stack

The stack below is **planned** and may change during the prototype build:

- **Mobile app (planned):** Native Android app written in Kotlin.
- **On-device AI (planned):** TensorFlow Lite models for distress audio, motion analysis, OCR, and lightweight summarization.
- **Backend (planned):** A small encrypted backend to store uploaded media chunks, send relative alerts, and serve expiring links. Specific hosting and database choices are TBD.

## Business model

These are early, unvalidated ideas for sustaining the project after the hackathon (no pricing, customers, or partnerships exist yet):

- **Family subscription:** A paid subscription plan for families.
- **B2B licences:** Licences for cab and ride-hailing operators, hostels, colleges, and employers supporting night-shift staff.
- **Long-term partnerships:** Future collaboration with emergency-response systems and smartphone manufacturers.

## Roadmap

- **Round 1 (Idea submission):** Completed in this repository as concept documentation.
- **Dec 16-20, 2026 (Prototype, if selected):**
  - Dec 16: Android project and trigger (Tharanipathi); screens and test audio (Gokul)
  - Dec 17: recording and location (Tharanipathi); SMS alert and contacts screen (Gokul)
  - Dec 18: check-in loop and keyword model (Tharanipathi); testing and bug log (Gokul)
  - Dec 19: join both parts and test the full flow on a real phone together
  - Dec 20: demo video and README polish (Gokul); final bug fixes and APK (Tharanipathi)
- **Dec 26-27, 2026 (Grand finale):** Final build and demo for the hackathon finale.
- **After the hackathon:** Field testing, regional-language expansion, and seeking a pilot with a cab or hostel partner.

## Team

**Team ARC Syndicate**

| Name | Role |
|---|---|
| Tharanipathi | Core app and on-device AI: trigger, background recording, location, check-in loop, fake-shutdown mode, distress detection, encryption and integration |
| Gokul | UI, testing, demo and documentation: screens, SMS alert, test audio, daily phone testing, demo video, slides and README upkeep |

## License

This project is licensed under the MIT License. See [LICENSE](./LICENSE) for details.
