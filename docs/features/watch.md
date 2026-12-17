# Watch app

A Wear OS app that makes the wrist a first-class OSWIN surface.

![Watch app](../../media/watch-main.png)

## What it does

- **Assistant and push-to-talk.** The watch can be registered as the system assistant, so the system's assistant gesture
  opens OSWIN; the request is streamed and the reply is heard on the watch or wherever replies are routed.
- **Its own secure link.** The watch holds its own network identity, with its own session and key. A new watch is
  enrolled from the phone with a fingerprint.
- **Approvals on the wrist.** Pending approvals appear in a list; each is approved with the watch's own check, signed
  with a key held on the watch. See [Approvals](approvals.md).
- **Tiles and a watch face.** Glanceable job status, plan usage and the engram, in the same theme as the phone.
- **Job view.** The same ranked agents with glyphs and progress, redrawn for a 1.5-inch screen.
- **Update channels** (stable and experimental) from the watch menu.

## Engineering notes

- The watch art is drawn natively and kept in step with the phone through a shared token set (colors, rank letters
  and names) and a vector file both repos test against.
- Wear OS emulators are used for layout and state checks; real-device-only behavior (gestures, sensors) is called out
  separately in the repo's notes rather than assumed.
