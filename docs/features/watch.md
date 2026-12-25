# Watch app

A Wear OS app, its tiles and a watch face that make the wrist a first-class OSWIN surface: the whole fleet at a
glance, push-to-talk that survives a slow link, and approvals on the wrist.

![Watch: idle, listening, thinking, jobs](../../media/neutral/watch-states.png)

## Home screen

- **The avatar** in every state (idle, listening, thinking, speaking) with a live status line: "Listening",
  "Sending when connected", "Thinking", or "Not sent" with the reason and Try again.
- **The jobs scene**: each running agent as a cluster on the orbit with its rank mark and a step ring, a finish flash,
  a composite progress arc on the upper half and the five-hour usage ring on the lower half. Turbo jobs and agents on
  a second model provider carry their own marks.
- **Always-on**: stays up in ambient with the status word, and holds the display awake only during an exchange plus
  a short grace period.
- **A settings menu** (bezel or swipe): reply route, back-button talk, auto sleep, system assistant, update channel,
  battery exemption, network and key status.

| Jobs | Wrist approval |
|---|---|
| ![](../../media/neutral/watch-main-jobs.png) | ![](../../media/neutral/watch-approval-open.png) |

## The watch face is the dashboard

A Watch Face Format face (resources only, no code) shows OSWIN without opening an app: 12-hour time and date, the
weekly plan-usage strip, battery, steps and heart rate, a **jobs complication** with a progress ramp, a **lamp** that
lights while a step waits for a yes, and the **five-hour usage** arc. Ambient variants keep about 4 percent of pixels
lit. The jobs badge opens the app. The phone relays only counts and fractions, re-stamped every ten minutes, and a
value older than its window shows a dash rather than a stale number.

| Active | Ambient |
|---|---|
| ![](../../media/neutral/watch-face.png) | ![](../../media/neutral/watch-face-ambient.png) |

## Tiles

| Jobs tile | Server tile |
|---|---|
| ![](../../media/neutral/watch-tile-jobs.png) | ![](../../media/neutral/watch-tile-server.png) |

- **Jobs tile**: job count, a waiting-step plate, up to four agents with their steps, five-hour and weekly gauges.
- **Server tile**: server state, CPU temperature, root disk, VPN exit city, sleep-pipeline status, and quick controls
  for the reply route (desk, phone, watch) and sound.
- Tiles show staleness honestly (no data, offline dimmed, live), use a compact layout under 225 dp, and deep-link to
  the matching section of the phone dashboard.

## Voice on the wrist

- **Push-to-talk**: press to record, press to send; never an open mic. A second launcher entry can be bound to a
  double-press of the Home button, and the back button can start a talk.
- **Early capture**: the mic opens before the link is up and frames are held in memory, so the first word is not lost
  to a cold connection; sends queue as "Sending when connected".
- **System assistant** (opt-in): OSWIN as the watch's assistant, with its own session screen and a haptic buzz when
  the mic opens. Off-wrist, talk is refused, with one narrowly scoped exception backed by a single-use signed server
  challenge.
- **Spoken replies** on the watch speaker or Bluetooth headphones, and spoken go-aheads through the voice ladder (see
  [Voice](voice.md)).

## Reminders on the wrist

A [reminder](reminders.md) arrives on the watch as the phone's own notice, with Done and Snooze on it.

![](../../media/neutral/watch-reminder-notice.png)

*The phone app's notice posted on a Wear OS emulator, standing in for a paired phone.*

## Approvals and security

- **Hold to approve**: a 1.2 s hold ring; releasing early does nothing. Hold-to-approve takes ordinary-risk steps
  only; a high-risk one says "Needs your phone". (A spoken go-ahead goes through the voice ladder instead, which
  checks the voiceprint and falls back to the phone's fingerprint; see [Voice](voice.md).)
- **The watch key**: P-256 in StrongBox where available, usable only while the watch is unlocked, with attestation.
  Step-up signatures cover the host, the server challenge and the action text.
- **A read-only view of the approval queue** ("N steps waiting").
- **New-watch enrollment**: a matching number on the watch and the phone, then the phone's fingerprint. The phone
  seals the watch's network key to it.

## Connectivity and updates

- **Its own network identity.** The watch runs an embedded private-network node in-process, with its own session and
  key, so it does not depend on the phone being nearby. The link is held warm while in use plus three minutes and
  rebinds after network changes.
- **Self-updater** over the private network with package, class, version and signature checks and one confirm; builds
  for the wrong device class are never installed. Stable and experimental channels; big downloads prefer fast
  networks; when the network is down the phone can push an update over Bluetooth.
- **Telemetry** covers battery, CPU, memory, bytes and link path, never audio, words or keys.

## Sleep recording (experimental)

An optional auto-sleep mode records overnight sensor chunks within a night window (eager start, conservative end,
short sessions dropped) and uploads them over the watch's own link with backoff. Alarms re-arm after reboots and clock
changes, and the menu says why a night was silent. The data feeds the [sleep pipeline](pipelines.md); none of it is
shown here.

## Engineering notes

- The watch art is drawn natively and kept in step with the phone through a shared token set (colors, rank letters
  and names) and a rank table that both repositories test against (see [Theming](theming.md)).
- The watch app is packaged as an official Wear OS companion of the phone app, with a store-ready build type and
  version-code bands, while sideloaded builds and their self-update stay unchanged.
- Wear OS emulators are used for layout and state checks; real-device-only behavior (gestures, sensors) is called out
  separately in the repository notes rather than assumed.

## On film

[![The watch face as the dashboard](../../media/reels/posters/f-watch.jpg)](../../media/reels/ecosystem-dense.mp4)

- [dense cut](../../media/reels/ecosystem-dense.mp4), chapter 4 at 2:56: the face as a dashboard, tiles, push-to-talk and hold to approve.
- [first cut](../../media/reels/ecosystem-first-cut.mp4) at 2:03.
- [conversation reel](../../media/reels/conversation-b-captions.mp4) ([stand-in voice cut](../../media/reels/conversation-a-voice.mp4)) at 1:40: the report spoken on the wrist.

All reels and their chapters: [Reels](../reels.md).
