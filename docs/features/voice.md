# Voice

OSWIN is a wake-word voice agent. You say its name and talk; it answers in a British-butler voice as the "Master
Control Engram" of a Necron tomb (the current theme). Claude is the reasoning layer; almost everything else on the
audio path runs locally.

## The audio path

```
mic -> voice-activity gate -> small always-on spotter -> larger speech model confirms the wake word
    -> speech model transcribes the request -> Claude -> reply text -> on-device voice -> speakers
```

- **Audio never touches disk and never leaves the machine.** Until the wake word is confirmed, audio lives in a short
  RAM ring buffer that is constantly overwritten. The only thing sent to a cloud model is the transcribed text of a
  request.
- **Two-stage wake detection.** A tiny always-on spotter is deliberately over-eager; a stronger local model confirms
  before anything wakes. Names that speech models mis-hear are handled with a confirmation stage rather than by
  loosening the first one.
- **Long requests are fine.** A request can run up to ten minutes. Long turns are transcribed in pieces while the
  speaker is still talking, so a ten-minute ramble costs well under a second after the last word. An optional local
  turn-taking model hears whether a pause sounds finished, so a thinking pause is not cut off.
- **Active listening.** The avatar nods and leans in while you talk. During long turns OSWIN gives a short spoken
  acknowledgement now and then, never inside a short request and never while the mic is gated.
- **Conversation window.** After two quick exchanges it keeps listening without the wake word for a short time. Words
  that arrive after the usual follow-up period pass through a "was that meant for OSWIN?" gate (local rules, then a
  small local model), so a conversation in the room does not trigger it.
- **Soft cut-in.** Talking over a reply pauses it at once; the new words are judged, then it either takes them or
  resumes where it paused.

## The fast talker

A separate, tool-less fast model gives a one-line spoken reaction in about a second while the reasoning model works.
It has no tools, cannot plan, promise or approve, and every line it produces is checked by fixed rules before it is
spoken; a line that fails is dropped, not repaired. It stays silent whenever a plan or step is waiting on approval.
The rule behind this design: the fast voice may make the system feel alive, but only the reasoning layer decides.

## Voice quality work

- **Paced delivery.** Breaths between sentences, beats at pauses, slower delivery for key lines, and short sentences of
  one thought read together so intonation carries. The first sentence is spoken alone so the voice starts as early as
  it can.
- **A vox-caster effect** (band-pass, light drive, a quiet hiss only while speaking) is level-matched to the dry voice
  and adds about 8 ms.
- **Pronunciation pipeline.** A seed dictionary, heteronym handling and a narrow learning path for unknown words keep
  names and jargon correct. Only a single word and its phonemes are ever learned, never the user's sentences.
- **Question contour.** A GPU voice model produces natural rising intonation for questions.

## Talk, then act

OSWIN separates thinking aloud from commissioning work. It reads what each message is *for*, every turn, with no modes
or trigger words, and only offers a plan once the conversation has become something to do. Reading and looking things
up happen at once; changes need one approval per task (see [Approvals](approvals.md)). Bigger work goes to ranked
background agents so the conversation stays free: ask how a job is going, add to it, cancel it, or talk about
something else. When a job finishes, a chime plays and the report is delivered, but never into the middle of a
conversation. Reports that would interrupt are held and delivered afterwards, and rewritten if the conversation has
moved on, so they never ask again for something already answered.

## Away mode and resilience

An away mode holds reports and step confirmations in silence until the owner is back. The voice side and the brain are
separate processes, so restarting the voice side never interrupts running work, and a restart waits until nothing is
being spoken, played or awaiting a fingerprint.

## Live demo

See the placeholder in the [README](../../README.md#live-voice-demo).
