# OSWIN

**A wake-word voice agent with Claude as its reasoning layer, a server brain, a desk terminal, a phone app, a watch
app, and a fleet of ranked background agents, all gated by a fingerprint approval queue.**

> This is a **private portfolio showcase**: documentation and media only. It contains no source code, and the system
> is not published or reproducible from this repository. It describes a system I designed and direct end to end, built
> with Claude Code agents as the implementation workforce (the ranked-agent machinery below is how that work is run).

![Phone and engram](media/phone-jobs.png)

## What OSWIN is

You say its name and talk. OSWIN answers in a character voice, and when the request is real work (research, builds,
edits, tests) it delegates to background Claude agents while the conversation stays free. Most of what surrounds
Claude runs locally: wake-word detection, speech recognition, the voice, turn-taking and small classifiers. Only the
text of a request goes to Claude.

| Piece | What it is |
|---|---|
| **Voice side** | Always-on microphone gate, two-stage wake word, on-device speech to text and text to speech, a fast "talker" that reacts in about a second. [Details](docs/features/voice.md) |
| **Brain** | A long-lived Claude session that owns the conversation, the approval gate and a live ledger of jobs. Separate from the voice side so restarts never lose work. |
| **Desk terminal** | The room's audio endpoint and an on-screen overlay and dashboard. |
| **Phone app** | Native Android (Kotlin, Compose): push-to-talk, 3D/hologram avatar, jobs and usage views, biometric approvals, keyboard, guest onboarding. [Details](docs/features/phone.md) |
| **Watch app** | Wear OS: assistant, tiles and face, wrist approvals, its own secure link. [Details](docs/features/watch.md) |
| **Approval queue** | Fingerprint-signed approvals for anything consequential, with batch approval and no-expiry queueing. [Details](docs/features/approvals.md) |
| **Ranked agents** | Background agents with ranks that encode cost and risk, a ceiling rule for helpers, and isolated worktrees. |
| **Fetch ladder** | A read-only web reader that climbs from official APIs to heavier techniques and says why a page was unreachable. |
| **Forge** | A server-side pipeline that designs, builds, checks, installs and rolls back game mods across machines. |
| **Avatar** | One character, drawn natively on desk, phone and watch from shared tokens. [Details](docs/features/avatar.md) |

See the [architecture overview](docs/architecture.md) for how the pieces fit and why.

![Architecture](media/architecture.png)

## Screens

Captured from Android and Wear OS **emulators** with demo data (debug builds expose scripted states).

| Phone, idle | Phone, jobs running | Desk view |
|---|---|---|
| ![](media/phone-main.png) | ![](media/phone-jobs.png) | ![](media/phone-desk-view.png) |

![Watch: idle, jobs, speaking, approval](media/watch-main.png)

The avatar shown in its states (idle, listening, working, speaking, waiting) and with a full set of agent rank
glyphs:

![Engram states](media/engram-states.png)
![Rank glyphs](media/rank-glyphs.png)

## Live voice demo

> **Placeholder.** A recorded demo of the voice interaction will go here.
>
> `[ video: wake word -> request -> spoken reply -> background job -> report ]`

## What was hard, and how it was solved

**Making a voice assistant feel instant when the reasoning model is slow.** The reasoning layer takes seconds; a
conversation needs a response in about one. A separate, tool-less fast model reacts in one short line while the real
model works. It is boxed in: it cannot plan, promise, call tools or approve anything, and fixed rules check every
line before it is spoken. The speed comes from a model that is not trusted with anything.

**Never letting the assistant approve its own actions.** Approving by voice or by chat text is spoofable and
ambiguous. So approvals are layered: free reads, a rule-based yes with a small no-tools judge as a tiebreaker, a
per-step gate, and for the consequential a hardware-backed key signing exactly the bytes that will run after a
biometric. The receiving side verifies the signature itself; the server only carries bytes. A persistent queue with
batch approval makes this usable without weakening it. [Details](docs/features/approvals.md)

**Keeping long work alive across restarts.** The voice side and the brain are separate processes with a versioned
protocol. Restarts wait until nothing is being spoken, played or awaiting a fingerprint, and held reports are
delivered afterwards, rewritten if the conversation moved on.

**Running a fleet of agents safely and cheaply.** Ranks map to model class and risk. A helper is always ranked below
its parent, depth and count are capped, heavy ranks are pinned to the strongest model, and routing is audited.
Agents never edit the live system: they work in isolated git worktrees and open pull requests.

**Reading the web without breaking rules.** The fetch ladder prefers official APIs, then plain requests, then
browser-impersonating clients, then real browsers, then proxies, and stops at the first real content. It never goes
past a login or paywall and records, per site, which rung works.

**Voice that sounds intentional.** Paced delivery, an in-character audio effect, a pronunciation pipeline with a
narrow learning path, and turn-taking that can hold a thinking pause open. Long requests are transcribed in pieces
while the speaker is still talking.

**One identity on three screens.** A shared token set and rank table, tested against a common vector file in both
the server and Android repositories, means a re-theme is data, not a rewrite. Visual work is rendered from each
surface's own code and verified by pixel sampling rather than by eye alone.

## Engineering rigor

- **10,307 automated tests passing** (9 skipped) as of 2026-12-16, across roughly 280 test modules. The Android
  apps carry their own JVM unit, lint and screenshot suites.
- **CI results on every pull request** are posted as GitHub check runs on the PR's head commit via the GitHub Checks
  API (check name "oswin tests", with pass/fail counts and the names of any failing tests), authored by a dedicated
  GitHub App identity rather than a personal login. The latest run reported `10307 passed, 9 skipped` with a
  success conclusion.
- **Pull-request workflow for agents:** every change in its own worktree and branch, tests before merge, merges by
  the agent that owns the PR, fingerprint approval as the final failsafe at deploy.
- **Signed deploys:** the phone verifies the raw commit it is asked to approve; hosts verify the record themselves
  and only move forward.
- **Weekly self-audit:** a scheduled, read-only inspection using Claude on an evidence bundle with no transcripts.
- **Scale:** roughly 800 commits in about six weeks; the server package is on the order of 110,000 lines of Python,
  and the phone and watch are native Kotlin.

## Technology

Python (asyncio, local speech and TTS models, GPU workers), Claude via the Agent SDK, Kotlin with Jetpack Compose,
Wear OS, Filament 3D rendering, Android Keystore/StrongBox and biometrics, Go-based mobile networking, systemd,
Git worktrees, GitHub Apps and the Checks API, Blender-scripted asset pipelines.

## Repository contents

- [`docs/architecture.md`](docs/architecture.md): the architecture and the decisions behind it
- [`docs/features/`](docs/features): [voice](docs/features/voice.md), [phone](docs/features/phone.md),
  [watch](docs/features/watch.md), [approvals](docs/features/approvals.md), [avatar](docs/features/avatar.md)
- [`media/`](media): emulator screenshots and avatar renders
