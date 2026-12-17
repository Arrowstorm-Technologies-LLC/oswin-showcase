# Phone app

A native Android client for OSWIN, written in Kotlin with Jetpack Compose. It is a thin client for a documented
phone protocol (a complete wire spec exists so that another client could be written from the document alone).

![Phone app, main screen](../../media/phone-main.png)
![Phone app, jobs view](../../media/phone-jobs.png)

## What it does

- **Push-to-talk** from the screen, the notification (including the lock screen), the lock-screen media controls and
  a Quick Settings tile. The microphone opens only on a press and closes after sending; it is never left open.
- **Replies keep playing** in the background and with the screen locked, via a foreground service and media session.
- **Approvals with the phone's own biometrics.** A hardware-backed P-256 key (StrongBox where available) signs only
  after a strong biometric, once per signature, and is invalidated if a new fingerprint is enrolled. Every signature
  covers a fresh server challenge bound to exactly what is being approved. See [Approvals](approvals.md).
- **The 3D avatar** (see [Avatar](avatar.md)) mirrors OSWIN's live state: listening, working, speaking, waiting, with
  one orbiting skull per running job.
- **Desk mode.** When the phone sits on a wireless charger it becomes a full-screen avatar; replies can play on the
  phone, and the phone can act as the room's microphone with echo cancellation.
- **Jobs and usage.** A live view of background agents with rank glyphs, progress bars and plan-usage meters.
- **A keyboard.** A custom input method with OSWIN dictation and translation.
- **Guests.** The owner can invite a guest with a fingerprint-approved flow and a short-lived QR invite; guests get
  their own isolated space.
- **Self-update** from signed releases with an experimental channel for test builds.

## Engineering notes

- The protocol layer is pure Kotlin with JVM tests that run against vectors produced by the server's own code, so the
  two sides cannot drift unnoticed.
- Debug builds expose scripted demo states (phase, jobs, progress, usage), which is how the screenshots in this repo
  were produced on an emulator with demo data and no server.
- Behavior-critical rules (when the mic may be open, which avatar clip plays, desk-mode eligibility) are small pure
  functions with unit tests.
