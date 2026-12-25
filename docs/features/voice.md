# Voice and conversation

OSWIN is a wake-word voice agent. You say its name and talk; it answers in a steady, concise voice. Claude is the
reasoning layer; almost everything else on the audio path runs locally. The persona (its manner, address and canned
lines) is part of the theme pack: in the neutral theme it is a plain professional assistant, "the Coordinator"
(still a working draft); the personal theme carries an in-character persona and an audio effect (see
[Theming](theming.md)).

## The audio path

```
mic -> voice-activity gate -> small always-on spotter -> larger speech model confirms the wake word
    -> speech model transcribes the request -> Claude -> reply text -> on-device voice -> speakers
```

- **Audio never touches disk and never leaves the machine.** Until the wake word is confirmed, audio lives in a short
  RAM ring buffer that is constantly overwritten. The only thing sent to a cloud model is the transcribed text of a
  request.
- **Two-stage wake detection.** A tiny always-on spotter is deliberately over-eager; a stronger local model (about
  290 ms on the GPU) confirms before anything wakes. Names that speech models mis-hear are handled with a
  confirmation stage rather than by loosening the first one, and a shadow mode compares candidate detectors on live
  audio without acting on them.
- **Long requests are fine.** A request can run up to ten minutes. Long turns are transcribed in pieces while the
  speaker is still talking, so a ten-minute ramble costs well under a second after the last word. An optional local
  turn-taking model hears whether a pause sounds finished, so a thinking pause is not cut off.
- **A cough is not an answer.** A cough, laugh or sneeze in the middle of a request does not end the turn.
- **Active listening.** The avatar leans in while you talk. During long turns OSWIN gives a short spoken
  acknowledgement now and then, never inside a short request and never while the mic is gated.
- **Conversation window.** After two quick exchanges it keeps listening without the wake word for a short time. Words
  that arrive after the usual follow-up period pass through a "was that meant for OSWIN?" gate (local rules, then a
  small local model), so a conversation in the room does not trigger it.
- **Soft cut-in** (opt-in). Talking over a reply pauses it at once; the new words are judged, then it either takes
  them or resumes where it paused.
- **Audio ducking.** Games and media are turned down while OSWIN listens or speaks, and restored after.
- **A tone layer** compares how something was said with the speaker's usual delivery and keeps only numbers, never
  audio or words.

## Where the voice lives

The speech stack runs on the server's GPU; the desk is a **thin audio terminal** (a microphone, speakers and the
overlay), so the phone and watch keep working with the desk switched off. Replies can be pinned to the desk, the
phone or the watch, or follow whichever device spoke last, with a short grace period.

**Pad voice.** When the desk is off or the owner is away, a phone resting on its wireless charging pad becomes
the room's ear: the phone runs its own wake-word spotter in a 1.8 s RAM ring, cuts one clip after a wake (wake word
included, ended at a pause), and sends only that clip. Nothing is sent without a wake, nothing while a reply plays, and
the mic never opens while another capture is running. One setting widens where it listens: on the pad, on any charger,
or anywhere while the app is connected, still only while the server asks for it. When the wake word is off, the phone
says why.

**Spoken go-aheads on phone and watch.** A yes said into the phone or watch, after the question was spoken on that same
device within the last few minutes, can approve an ordinary step by voice. The clip is scored by a local
speaker-verification model on that device's own channel:

1. A strong match over enough speech approves the step.
2. A very short yes is too brief to score well by itself. It passes only if the *request* a few minutes earlier, on the
   same device, was a strong match, and the yes does not sound like someone else.
3. Anything else goes straight to the phone's fingerprint prompt. So does a high-risk step, a locked phone, or a clip
   identical to an earlier one, which could be a recording.

An earlier version asked for a weak yes to be repeated; that step has been removed.

A spoken "no" is taken at once. This deliberately covers only spoken go-aheads on the owner's own devices: privileged
scripts, the approval queue, signed deploys, secrets, device enrollment and the desk are untouched and still need the
hardware-key path described in [Approvals](approvals.md). One switch returns every phone go-ahead to the fingerprint.

**Speaker scoring** elsewhere is a convenience and a bystander filter (is this the owner, or someone in the room?),
run in shadow first and scored per device channel. It is never used to unlock anything else.

## The fast talker

A separate, tool-less fast model gives a one-line spoken reaction in about a second while the reasoning model works.
It has no tools, cannot plan, promise or approve, and every line it produces is checked by fixed rules before it is
spoken; a line that fails is dropped, not repaired. It stays silent whenever a plan or step is waiting on approval.
The rule behind this design: the fast voice may make the system feel alive, but only the reasoning layer decides.

## Voice quality work

- **Speech comes first.** The voice shares a machine with background agents, builds and tests, and now has priority over
  all of them for processor time. In a synthetic test with every core kept busy, the time to produce a sentence fell
  from 465 to 306 ms on average and from 1,451 to 426 ms at worst, and late sentences went from 5 in 90 to none in 72.
  On an idle machine the average is 182 ms.
- **Paced delivery.** Breaths between sentences, beats at pauses, slower delivery for key lines, and short sentences of
  one thought read together so intonation carries. The first sentence is spoken alone so the voice starts as early as
  it can.
- **A theme audio effect** (in the personal theme, a radio-style band-pass with light drive and a quiet hiss only
  while speaking) is level-matched to the dry voice and adds about 8 ms. The neutral theme speaks dry.
- **Pronunciation pipeline.** A seed dictionary, context-aware heteronyms (for example, "résumé" the document versus
  "resume" the verb) and a narrow learning path for unknown words keep names and jargon correct. Only a single word
  and its phonemes are ever learned, never the user's sentences. The phone app has a dictionary screen to teach a word
  by saying it and preview it.
- **Question contour.** A GPU voice model produces natural rising intonation for questions; a director layer picks
  pace and prosody by mood.
- **Guided voice sign-up** enrolls a speaker for the desk, phone or watch, driven from the phone.

## Talk, then act

OSWIN separates thinking aloud from commissioning work. It reads what each message is *for*, every turn, with no modes
or trigger words, and only offers a plan once the conversation has become something to do. Reading and looking things
up happen at once; changes need one approval per task (see [Approvals](approvals.md)). Bigger work goes to ranked
background agents so the conversation stays free (see [Agents](agents.md)): ask how a job is going, add to it, cancel
it, or talk about something else. When a job finishes, a chime plays and the report is delivered, but never into the
middle of a conversation. Reports that would interrupt are held and delivered afterwards, and rewritten if the
conversation has moved on, so they never ask again for something already answered.

## Away mode, call mode and resilience

- **Away mode** holds reports and step confirmations in silence until the owner is back.
- **Call mode** lets OSWIN take part in a call with other people: callers can talk to it, but a caller can never
  approve anything.
- **Restart safety.** The voice side and the brain are separate processes, so restarting the voice side never
  interrupts running work, and a restart waits until nothing is being spoken, played or awaiting a fingerprint.
- **Hardware controls.** A Stream Deck plugin gives push-to-talk and controls on the desk; the CLI has the same verbs
  (mute, talk, stop, replies, away, call; see [Cockpit](cockpit.md)).

## Live demo

See the placeholder in the [README](../../README.md#live-voice-demo).

## On film

[![Hands-free: the wake word at the desk or on the phone's charging pad](../../media/reels/posters/f-voice.jpg)](../../media/reels/ecosystem-dense.mp4)

- [conversation reel](../../media/reels/conversation-b-captions.mp4) ([stand-in voice cut](../../media/reels/conversation-a-voice.mp4)), all of it: a spoken ask, the plan read back, a spoken go-ahead on the phone, and the report spoken on the watch. In cut A the user's side is a stock synthetic stand-in voice; the assistant is OSWIN's live voice.
- [dense cut](../../media/reels/ecosystem-dense.mp4), chapter 5 at 3:42: the wake word, call mode and away mode.
- The recorded live voice demo is still to come (see the [README](../../README.md#live-voice-demo)).

All reels and their chapters: [Reels](../reels.md).
