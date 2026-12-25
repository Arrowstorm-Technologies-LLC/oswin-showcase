# Architecture, in broad strokes

This page shows how OSWIN is put together and, more to the point, why. It is a map of the thinking, not a blueprint:
no file names, endpoints or policy details.

![Architecture overview](../media/diagrams/architecture.png)

<details><summary>Diagram source (Mermaid)</summary>

The diagrams are kept as Mermaid source in [`docs/diagrams/`](diagrams) and rendered in the neutral palette
(`mermaid-neutral.json`): [architecture](diagrams/architecture.mmd), [approval chain](diagrams/approval-chain.mmd),
[agent ranks](diagrams/agent-fleet.mmd), [theming pipeline](diagrams/theming-pipeline.mmd).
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
(from cheap single-pass analysts up to a heavy builder pinned to the strongest model). A helper may only be ranked
strictly below its parent and inside its own branch, nesting depth and count are capped, and routing is audited. This keeps cost predictable
and keeps a delicate job from silently running on a weaker model. See [Agents](features/agents.md).

**5. Approval is a cryptographic act, not a chat reply.** Reading is free; changing anything needs a go-ahead. For
anything consequential (a root-level step, a signed deploy, a secret, a new device) the go-ahead is a fingerprint on
the phone or watch, signing the exact bytes that will run. Requests wait in a persistent queue with no expiry, a batch
approval signs one line per item shown, and an agent that needs one hands off a follow-on brief instead of waiting.
Verifiers on the receiving side check the signature independently of the server that carried it. See
[Approvals](features/approvals.md).

**6. Long work is a service, not a session.** Background jobs run as their own service units on the server with
resume files, milestones and parent links, so a job survives the conversation ending, the brain restarting or a usage
limit, and resumes where it stopped.

**7. Know the state without asking a model.** A zero-token world-state snapshot, a fixed-rule watcher, a doctor and a
scheduler keep the system aware of itself; Claude is called for judgment, not for bookkeeping. See
[Operations](features/operations.md).

**8. Everything outward-facing is read-only and honest about failure.** Web pages are read through a ladder that
climbs from official APIs to progressively heavier fetch techniques and stops at the first real content; it never
pushes past a login or paywall and reports *why* a page was unreachable. See [Pipelines](features/pipelines.md).

**9. Code changes happen in isolation.** Agents write in their own git worktrees and open pull requests; the live
system is never edited in place. Tests run before anything merges, and the result is posted on the commit as a CI
check. See [Rigor](features/rigor.md).

**10. The same state, drawn on every surface, in any theme.** One server-side state stream drives the desk overlay,
the CLI, the phone and the watch. A shared token set and a rank table with stable role ids keep them consistent, and a
re-theme is a data change, not a rewrite: this showcase is drawn in the neutral pack, and the personal packs are
one switch away. See [Theming](features/theming.md).

**11. Private data stays on the device that owns it.** Phone numbers, contacts, message permissions and walk data live on
the phone, and the phone enforces the rules about them. The server gets a name, an outcome or an on/off, not the data.
Anything that comes from other people is treated as untrusted content, never as an instruction. See
[Reminders](features/reminders.md).

## Where things run

| Machine | What runs there |
|---|---|
| **Server** (a home server with a GPU) | the brain, the voice stack, background agents, the scheduler and operations, the forge, hosting (VPN exit, game host) |
| **Desk** (a desktop PC) | a thin audio terminal: microphone, speakers, the overlay, a Stream Deck; games and mod installs |
| **Phone and watch** | native apps, each with its own private-network identity and hardware-backed key |
| **Cloud** | Claude (reasoning and agents), optionally a second provider's read-only lanes, and a scheduled routine for batch research |
