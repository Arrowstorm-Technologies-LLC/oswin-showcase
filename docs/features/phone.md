# Phone app

A native Android client for OSWIN, written in Kotlin with Jetpack Compose. It is a full voice, chat, dashboard and
approval surface, not a thin remote, and it speaks a documented phone protocol (a complete wire spec exists so that
another client could be written from the document alone). One connection carries enrollment, sign-in, chat, audio,
confirmations and step-ups.

| Dashboard | Jobs | Terminal | Desk view |
|---|---|---|---|
| ![](../../media/neutral/phone-dashboard.png) | ![](../../media/neutral/phone-dashboard-jobs.png) | ![](../../media/neutral/phone-terminal.png) | ![](../../media/neutral/phone-avatar-jobs.png) |

The same screens follow the system's light setting:

| Dashboard | Jobs | Terminal | Desk view |
|---|---|---|---|
| ![](../../media/neutral/phone-dashboard-light.png) | ![](../../media/neutral/phone-dashboard-jobs-light.png) | ![](../../media/neutral/phone-terminal-light.png) | ![](../../media/neutral/phone-avatar-jobs-light.png) |

## Voice and conversation

- **Push-to-talk** from the screen, a slide-up mic panel, the notification (including the lock screen), the
  lock-screen media controls and a Quick Settings tile. The microphone opens only on a press and closes after
  sending; it is never left open.
- **The terminal** is a chat transcript with attachments and boxes for plans, confirmations, questions and steps,
  rendered by a small hand-written Markdown renderer. Typed and spoken turns mix freely.
- **Replies keep playing** in the background and with the screen locked, via a foreground service and media session;
  barge-in, stop and "hear again" work from the app or the lock screen.
- **Reply routing.** "Replies play on" the desk or the phone (the watch pin is held on the server).
- **Desk mode.** On a wireless charger the phone becomes a full-screen avatar. It can act as the room's microphone
  with echo cancellation when the server asks, and with **pad voice** it runs its own wake word while the desk is off
  (see [Voice](voice.md)).
- **Digital assistant role** (opt-in): the system's assistant gesture opens an OSWIN session, optionally with the
  foreground app's text as context.
- **Camera answers.** Take a photo and ask a spoken question (up to 15 s, kept in memory only); location metadata is
  stripped on the server.
- **Assistant choice.** The reasoning engine can be Claude or ChatGPT.

## Dashboard, jobs and usage

- **Dashboard home**: the avatar, status plates, what is waiting for the owner, jobs, usage, server state and controls.
- **Jobs tree**: every background agent with its rank mark, steps, helpers folded under their parent, an attention
  mark when one needs the owner, and the batch queue (next window, waiting and finished jobs).
- **Usage**: the plan's five-hour and weekly windows, with fingerprint-gated sliders for the guard marks that pause
  heavy work near a limit (see [Operations](operations.md)).
- **Schedule**: pause, resume, reschedule and add scheduled jobs, one fingerprint per change.
- **VPN exit picker**: country, city or server search with starred spots; it survives link drops (see
  [Network](network.md)).
- **Notifications**: a quiet "N reports waiting" count, an in-app tray, deep links straight to a dashboard section.
- **Fold-aware layout** that splits at a hinge, and crash reports and voice-service diagnostics sent to the server
  (never screen content or speech).

## Home screen and quick surfaces

| Widget | Desk view |
|---|---|
| ![](../../media/neutral/phone-widget.png) | ![](../../media/neutral/phone-avatar-jobs.png) |

- **A resizable home-screen widget**: job count with rank marks, five-hour and weekly usage, VPN state, and controls;
  refreshed every 30 minutes and on change.
- **Quick tiles** for Talk and Camera; lock-screen media controls with custom Talk and Stop.

## Approvals, secrets and devices

The phone is the owner's strongest approval device. See [Approvals](approvals.md) for the full chain.

- A hardware-backed P-256 key (StrongBox where available) signs only after a strong biometric, once per signature,
  and is invalidated if a new fingerprint is enrolled.
- **Root script approval** shows the full script with its own hash, highlights dangerous lines, keeps Approve locked
  until the last line has been seen and blocks screenshots.
- **Deploy approval** verifies the commit itself and shows its subject, author, parents and risk flags.
- **The approval queue** with Approve all, step-ups, and a **secret paste panel**: an empty, no-autofill box whose
  contents are sealed to the requesting key and wiped.
- Approval screens are never shown on the lock screen. Key management, device handover and lost-phone flows are
  guided.

## Files, clipboard and sharing

- **File offers** download with a SHA-256 check into a dedicated folder, with no storage permission.
- **Share notices** and a peer-to-peer file inbox; attachments go with a message.
- **Clipboard push**: the server can set the phone's clipboard through the keyboard (see [Keyboard](keyboard.md));
  when the desk is off, pending privileged commands are shown with a Copy button.

## Guests

Merged and awaiting release: a role chooser at first launch, a guest onboarding flow (scan a QR invite, accept the
agreement, join the private network, create a guest key, sign in to the guest's own engine) and a guest home with
chat, persona, memory and games. The owner's "Add a guest" is fingerprint-approved; the invite is signed, short-lived
and cleared from the clipboard after ten minutes. Guests get their own isolated space on the server (see
[Network](network.md)).

## Watch companion and extras

- The phone enrolls and hands over the watch (one fingerprint moves settings to a new watch), relays the watch
  face's numbers, home snapshot and tile controls, and has a watch screen with a guided wireless-debugging setup.
- Optional sleep-data sync from the phone's health store for the [sleep pipeline](pipelines.md); the app shows counts
  only.
- An offline hobby quiz bundled as a web view, with no network access.

## Updates and releases

- An in-app updater (check, download, verify, install) with a **stable** and an **experimental** channel; test builds
  slot between stable releases by the version scheme. The server can trigger a check.
- Release tooling for stable, morning and experimental builds with a pinned signing certificate; third-party updaters
  are supported.

## Engineering notes

- The protocol layer is pure Kotlin with JVM tests that run against vectors produced by the server's own code, so the
  two sides cannot drift unnoticed.
- Behavior-critical rules (when the mic may be open, when pad voice may listen, which avatar state plays, desk-mode
  eligibility) are small pure functions with unit tests.
- Around 1,860 JVM unit tests plus lint and screenshot suites, run under every theme (see [Rigor](rigor.md)).
- Debug builds expose scripted demo states (phase, jobs, progress, usage, chat), which is how every screenshot in
  this repository was produced on an emulator with demo data and no server.

## On film

[![The phone chapter: push-to-talk, with its desk and watch counterparts](../../media/reels/posters/f-phone.jpg)](../../media/reels/ecosystem-dense.mp4)

- [dense cut](../../media/reels/ecosystem-dense.mp4), chapter 3 at 1:35: dashboard, push-to-talk, conversation, schedule, usage limits, desk view, widget and light mode, each beside its counterpart; the camera at 6:35.
- [first cut](../../media/reels/ecosystem-first-cut.mp4) at 1:08: also the secret paste panel and the VPN exit picker.
- [conversation reel](../../media/reels/conversation-b-captions.mp4) ([stand-in voice cut](../../media/reels/conversation-a-voice.mp4)) at 0:40: the plan approval on the phone.

All reels and their chapters: [Reels](../reels.md).
