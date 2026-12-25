# OSWIN

**A voice-run control plane for a team of AI agents.** You speak or tap from a desk, a phone or a watch; OSWIN plans
the work, dispatches ranked Claude agents onto a private home server, tracks every job and its cost, and reports
back, while a hardware-backed fingerprint approval chain guarantees the assistant can never approve its own actions.

> This is a **portfolio showcase**: documentation and media only. It contains no source code, and the system itself is
> private and not reproducible from this repository. It describes a system I designed and direct end to end, built
> with Claude Code agents as the implementation workforce (the ranked-agent machinery below is how that work is run).

![Phone, watch and desk view in the neutral theme](media/neutral/hero.png)

## What OSWIN is

You say its name and talk. OSWIN answers in about a second, and when the request is real work (research, builds,
edits, tests, system administration) it delegates to background agents while the conversation stays free. Most of
what surrounds Claude runs locally: wake-word detection, speech recognition, the voice, turn-taking and small
classifiers. Only the text of a request goes to Claude.

Voice is the front door, not the product. The product is the control plane behind it: agents that do real work under
provable human control, at a measured cost, reachable from any device.

| Piece | What it is |
|---|---|
| **Approval chain** | Fingerprint-signed approvals over the exact bytes that will run: privileged scripts, deploys, secrets, new devices; a no-expiry queue with Approve all; follow-on jobs after approval. [Details](docs/features/approvals.md) |
| **Ranked agents** | Background agents whose rank encodes cost and risk, a strict helper ceiling, detached server jobs, worktree-only code changes, resume files, a second provider's read-only lanes. [Details](docs/features/agents.md) |
| **Voice and conversation** | Always-on mic gate, two-stage wake word, on-device speech to text and text to speech, a fast "talker" that reacts in about a second, talk-then-act, held reports, phone pad voice. [Details](docs/features/voice.md) |
| **Reminders and texts** | One list for reminders to yourself (phone and watch) and approved texts to other people; numbers stay on the phone, and replies are read by per-person permission and treated as untrusted data. [Details](docs/features/reminders.md) |
| **Brain** | A long-lived Claude session that owns the conversation, the approval gate and a live ledger of jobs; separate from the voice side so restarts never lose work. [Architecture](docs/architecture.md) |
| **Phone app** | Native Android (Kotlin, Compose): push-to-talk, the avatar, dashboard, jobs, usage, schedule, biometric approvals, secrets panel, a real terminal, widget, guests; light and dark. [Details](docs/features/phone.md) |
| **Watch app** | Wear OS: the fleet at a glance, a watch face that is a dashboard, tiles, wrist approvals, its own private-network node. [Details](docs/features/watch.md) |
| **Keyboard** | An input method with server-side dictation and translation, including translated chat notifications. [Details](docs/features/keyboard.md) |
| **Cockpit** | A terminal dashboard and about 80 CLI verbs used by people and agents alike. [Details](docs/features/cockpit.md) |
| **Operations** | Usage ledger and guard marks, scheduler, zero-token world state, a rule watcher, doctor, private talk records, self-learning, weekly self-audit. [Details](docs/features/operations.md) |
| **Pipelines** | A read-only web fetch ladder, a modding forge, a news digest, a job-search pipeline, a compendium keeper, an opt-in sleep pipeline. [Details](docs/features/pipelines.md) |
| **Network** | Every device on a private mesh network; guest tenancy with QR onboarding; VPN exit node; game host; a field stick. [Details](docs/features/network.md) |
| **Avatar** | One character, drawn natively on desk, phone, watch and terminal from shared tokens. [Details](docs/features/avatar.md) |
| **Theming** | The whole look, persona and rank names are a theme pack; this showcase is drawn in the neutral pack, and two personal packs are shown beside it. [Details](docs/features/theming.md) |

See the [architecture overview](docs/architecture.md) for how the pieces fit and why.

For the curious: a runnable piece of the fetch ladder, written in an invented rune script, is waiting to be decoded
in [the rune file](docs/rune-puzzle/README.md).

![Architecture](media/diagrams/architecture.png)

## Reels

[![One request on desk, phone and watch: the ecosystem reel](media/reels/posters/ecosystem-dense.jpg)](media/reels/ecosystem-dense.mp4)

- **[The ecosystem reel](media/reels/ecosystem-dense.mp4)** (8:06, dense cut): one request followed across desk, phone
  and watch, then ten chapters covering the desk, phone, watch, hands-free voice, approvals with the real fingerprint
  prompt, the agent fleet, the fetch ladder, the keyboard and self-maintenance.
- **[OSWIN in conversation](media/reels/conversation-b-captions.mp4)** (2:27): the spoken loop. A question asked aloud,
  a plan read back, a spoken go-ahead and a fingerprint on the phone, a lead job that brings in helpers mid-job, and
  one report spoken on the watch ([stand-in voice cut](media/reels/conversation-a-voice.mp4)).
- All reels, their chapters and which feature appears where: **[Reels](docs/reels.md)**.

## Screens

Captured from Android and Wear OS **emulators** with demo data (debug builds expose scripted states); the desk
overlay and the CLI are rendered headlessly from the server's own code with fixture data.

| Phone dashboard | Jobs | Chat | Reminders |
|---|---|---|---|
| ![](media/neutral/phone-dashboard.png) | ![](media/neutral/phone-dashboard-jobs.png) | ![](media/neutral/phone-chat.png) | ![](media/neutral/phone-reminders.png) |

| Watch | Watch face | Jobs tile | Wrist approval |
|---|---|---|---|
| ![](media/neutral/watch-main-jobs.png) | ![](media/neutral/watch-face.png) | ![](media/neutral/watch-tile-jobs.png) | ![](media/neutral/watch-approval-open.png) |

The avatar, "the Field", in its states (idle, listening, thinking, speaking) with eight jobs in orbit, and the same
character on the desk overlay:

![Phone avatar states](media/neutral/phone-states.png)
![Desk overlay](media/neutral/desk-overlay.png)

The CLI cockpit:

![CLI cockpit](media/neutral/cli-split.png)

## Two looks, one system

Everything above is the **neutral (Graphite)** theme. OSWIN is used day to day under personal themes with a
completely different palette, avatar, rank names and persona, and the [Theming](docs/features/theming.md) page shows
the same screens side by side, along with how it works: theme packs, a rank table with stable role ids tested
byte-for-byte across both repositories, and a re-theme pipeline that treats a new look as data.

| Neutral | Personal theme |
|---|---|
| ![](media/neutral/phone-avatar-jobs.png) | ![](media/necron/phone-avatar-jobs.png) |

## Live voice demo

> **Placeholder.** A recorded demo of the voice interaction will go here.
>
> `[ video: wake word -> request -> spoken reply -> background job -> report ]`
>
> Until then, [OSWIN in conversation](media/reels/conversation-a-voice.mp4) shows the same loop with a synthetic
> stand-in for the user's voice and OSWIN's live voice.

## What was hard, and how it was solved

**Making a voice assistant feel instant when the reasoning model is slow.** The reasoning layer takes seconds; a
conversation needs a response in about one. A separate, tool-less fast model reacts in one short line while the real
model works. It is boxed in: it cannot plan, promise, call tools or approve anything, and fixed rules check every
line before it is spoken. The speed comes from a model that is not trusted with anything.

**Never letting the assistant approve its own actions.** Approving by chat text or by an unverified voice is
spoofable and ambiguous. So approvals are layered: free reads, a rule-based yes with a small no-tools judge as a
tiebreaker, a per-step gate (where a go-ahead spoken into the owner's own phone or watch must pass a local voiceprint
check, with a fingerprint fallback), and for the consequential a hardware-backed key signing exactly the bytes that
will run after a biometric; voice never approves those. The receiving side verifies the signature itself; the server only carries bytes. A persistent queue with
batch approval and follow-on jobs makes this usable without weakening it. [Details](docs/features/approvals.md)

**Texting other people without becoming a liability.** An assistant that can text your contacts can embarrass you, leak
your address book, or be steered by whoever texts back. So the approval covers the person, the exact words and every
send time; the phone does the sending and the server never learns a number; a send is written down before it happens and
is never repeated; and an incoming answer is read out by plain code, with no model in the path, so it cannot become an
instruction. [Details](docs/features/reminders.md)

**Keeping long work alive across restarts and limits.** The voice side and the brain are separate processes with a
versioned protocol. Background jobs are service units with resume files, so they survive the conversation ending,
the brain restarting or a usage limit. Restarts wait until nothing is being spoken, played or awaiting a fingerprint,
and held reports are delivered afterwards, rewritten if the conversation moved on.

**Running a fleet of agents safely and cheaply.** Ranks map to model class and risk. A helper is always ranked below
its parent, depth and count are capped, heavy ranks are pinned to the strongest model, routing is audited, and guard
marks pause heavy work near a plan limit; changing a mark needs approval. Agents never edit the live system: they
work in isolated git worktrees and open pull requests. [Details](docs/features/agents.md)

**Knowing the state without spending tokens.** A world-state snapshot every two minutes, a fixed-rule watcher, a
doctor and one scheduler keep the system aware of itself; Claude is called for judgment, not for bookkeeping.
[Details](docs/features/operations.md)

**Reading the web without breaking rules.** The fetch ladder prefers official APIs, then plain requests, then
browser-impersonating clients, then real browsers, then proxies, and stops at the first real content. It never goes
past a login or paywall and records, per site, which rung works. [Details](docs/features/pipelines.md)

**Voice that sounds intentional.** Paced delivery, a pronunciation pipeline with a narrow learning path and
context-aware heteronyms, and turn-taking that can hold a thinking pause open. Long requests are transcribed in pieces
while the speaker is still talking. [Details](docs/features/voice.md)

**One identity on every screen, in any theme.** A shared token set and a rank table with stable role ids, tested
against a common vector file in both the server and Android repositories, mean a re-theme is data, not a rewrite. The
neutral theme was added across server, desk, phone, watch, tiles, widget and face while the existing theme's
screenshots stayed pixel-identical. [Details](docs/features/theming.md)

## Engineering rigor

- **18,874 automated server tests passing** (67 skipped) in a check run posted on 2026-12-24, across 487 test modules;
  the Android apps carry about 2,060 test functions plus lint, run under every theme.
- **CI results on every pull request** are posted as GitHub check runs on the PR's head commit via the GitHub Checks
  API, authored by a dedicated GitHub App identity rather than a personal login.
- **Pull-request workflow for agents:** every change in its own worktree and branch, tests before merge, merges by
  the agent that owns the PR, the machinery's guard rails held for the owner, fingerprint approval as the final
  failsafe at deploy.
- **Signed deploys:** the phone verifies the raw commit it is asked to approve; hosts verify the record themselves
  and only move forward.
- **Weekly self-audit:** a scheduled, read-only inspection using Claude on an evidence bundle with no transcripts.
- **Scale** (measured 2026-12-24): 1,025 server commits in about seven weeks; about 145,000 lines of Python in the
  server package; about 93,000 lines of Kotlin in the phone and watch apps, tests included.

More in [Rigor](docs/features/rigor.md).

## Technology

Python (asyncio, local speech and TTS models, GPU workers), Claude via the Agent SDK, Kotlin with Jetpack Compose,
Wear OS and the Watch Face Format, Qt Quick for the desk overlay, a terminal UI toolkit for the cockpit, Android
Keystore/StrongBox and biometrics, Go-based mobile networking on a private mesh network, systemd, Git worktrees,
GitHub Apps and the Checks API, MCP, Filament 3D rendering and Blender-scripted asset pipelines (personal themes).

## Repository contents

- [`docs/architecture.md`](docs/architecture.md): the architecture and the decisions behind it
- [`docs/features/`](docs/features): [approvals](docs/features/approvals.md), [agents](docs/features/agents.md),
  [voice](docs/features/voice.md), [reminders](docs/features/reminders.md), [phone](docs/features/phone.md),
  [watch](docs/features/watch.md),
  [keyboard](docs/features/keyboard.md), [avatar](docs/features/avatar.md), [cockpit](docs/features/cockpit.md),
  [operations](docs/features/operations.md), [pipelines](docs/features/pipelines.md),
  [network](docs/features/network.md), [rigor](docs/features/rigor.md), [theming](docs/features/theming.md)
- [`docs/reels.md`](docs/reels.md): every demo reel, its chapters, and a map from feature to footage
- [`docs/rune-puzzle/`](docs/rune-puzzle/README.md): the rune file, a fetch-ladder puzzle
- [`docs/diagrams/`](docs/diagrams): Mermaid sources for the diagrams, with the neutral render config
- [`media/neutral/`](media/neutral): the primary screenshots and renders (neutral theme)
- [`media/necron/`](media/necron) and [`media/grey-knights/`](media/grey-knights): the same screens in two personal
  themes, for the theming page
- [`media/diagrams/`](media/diagrams): rendered diagrams
- [`media/reels/`](media/reels): the reels as 720p MP4, with poster stills
