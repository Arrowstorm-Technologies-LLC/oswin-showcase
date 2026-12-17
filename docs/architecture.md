# Architecture, in broad strokes

This page shows how OSWIN is put together and, more to the point, why. It is a map of the thinking, not a blueprint:
no file names, endpoints or policy details.

![Architecture overview](../media/architecture.png)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
  DEV["<b>Devices</b><br/>desk terminal · phone app · watch app"]
  VOICE["<b>Voice side</b> (always on, restartable)<br/>wake word and voice gate · on-device speech to text and text to speech<br/>fast talker: one short line in about a second"]
  BRAIN["<b>Brain</b> (long-lived, owns the conversation)<br/>Claude as the reasoning layer · approval gate · live job ledger"]
  Q["<b>Approval queue</b><br/>fingerprint on phone or watch<br/>signs the exact bytes that will run"]
  AG["<b>Ranked background agents</b><br/>cost and risk classes · helpers sit below their parent<br/>code changes only in isolated worktrees"]
  TOOLS["<b>Capabilities</b><br/>fetch ladder (read-only web) · forge (build, check, install, roll back)<br/>local GPU models"]
  DEV <-->|"speech and state"| VOICE
  VOICE <-->|"text and replies"| BRAIN
  BRAIN -->|"risky step"| Q
  Q -->|"signed approval"| BRAIN
  BRAIN -->|"delegates"| AG
  AG --> TOOLS
  AG -.->|"progress and reports"| BRAIN
  BRAIN -.->|"one state stream drives every surface"| DEV
```
</details>

## The decisions that shape it

**1. Claude reasons; everything else is deliberately small.** Speech recognition, the wake word, the voice and a few
tiny classifiers run on local hardware. Only the text of a request leaves the machine, and only to Claude. The
reasoning layer is the one thing that is not replaceable by a small model, so it is the only thing sent off-box.

**2. Two halves, so restarts never lose work.** The *voice side* (microphone, wake word, speech, devices) is separate
from the *brain* (the Claude session and its background agents). The voice side can be restarted, upgraded or crash
without touching a running job; what happens meanwhile waits in the brain and is delivered when the voice side
returns. A version handshake between the halves refuses to run mismatched code instead of misbehaving.

**3. A front desk that never blocks.** A fast, tool-less "talker" gives a one-line spoken reaction in about a second
while the heavy model works. It is fenced hard: it cannot plan, promise, use tools or approve anything, and its lines
are checked by fixed rules before they are spoken. Real work goes to background agents so the conversation stays free.

**4. Agents have ranks, and ranks are a safety and cost model.** Each rank maps to a model class and a risk class
(from cheap single-pass researchers up to a heavy, Opus-enforced builder). A helper may only be ranked strictly below
its parent, nesting depth and count are capped, and routing is audited. This keeps cost predictable and keeps a
delicate job from silently running on a weaker model.

**5. Approval is a cryptographic act, not a chat reply.** Reading is free; changing anything needs a go-ahead. For
anything consequential (a root-level step, a signed deploy) the go-ahead is a fingerprint on the phone or watch,
signing the exact bytes that will run. Requests wait in a persistent queue with no expiry, and a batch approval signs
one line per item shown. Verifiers on the receiving side check the signature independently of the server that
carried it.

**6. Everything outward-facing is read-only and honest about failure.** Web pages are read through a ladder that
climbs from official APIs to progressively heavier fetch techniques and stops at the first real content; it never
pushes past a login or paywall and reports *why* a page was unreachable.

**7. Code changes happen in isolation.** Agents write in their own git worktrees and open pull requests; the live
system is never edited in place. Tests run before anything merges, and the result is posted on the commit as a CI
check.

**8. The same state, drawn on every surface.** One server-side state stream drives the desk overlay, the phone avatar
and the watch. A shared token set (colors, rank letters and names) keeps them consistent, and a re-theme is a data
change, not a rewrite.
