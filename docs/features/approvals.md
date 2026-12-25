# Approvals

The central safety idea: **an assistant that can act should not be able to approve its own actions.** In OSWIN a
meaningful action ends in a human, physical gesture on a device the human holds.

![The approval chain](../../media/diagrams/approval-chain.png)

## Layers

1. **Reading is free, changing is gated.** Read-only lookups run immediately. Before a change, OSWIN states what it
   understood and what it plans, then asks. A yes switches the task into a runs-to-completion mode for that task only.
2. **Hard rules first, a small judge second.** A go-ahead is recognized by fixed rules. Where the rules cannot tell,
   a separate small model with no tools reads only the question and the reply and rules on it; an error or timeout
   approves nothing.
3. **Per-step gate for risky actions.** Even inside an approved task, a single risky step is held and asked about on
   its own. Steps carry risk tiers, and the policy decides which device and which check each tier needs.
4. **Fingerprint for the consequential.** Anything with real blast radius (a privileged script, a signed deploy, a
   secret, a new device) needs a signature from a hardware-backed key after a biometric, on the phone or the watch.

Spoken go-aheads on the owner's own phone or watch can pass an ordinary step 3 by a local voiceprint check. Anything
short of a strong match, and any high-risk step, goes straight to the fingerprint (see [Voice](voice.md)); step 4 never
accepts voice.

A text to another person is an ordinary change under these layers, and its go-ahead covers the person, the exact words
and every send time (see [Reminders](reminders.md)).

## What gets signed

| Action | What the device shows and checks |
|---|---|
| **Privileged script** | the full script with its own computed hash, dangerous lines highlighted; Approve stays locked until the last line has been seen; screenshots blocked |
| **Signed deploy** | the commit itself, verified on the phone: subject, author, parents, risk flags |
| **Secret** | an empty, no-autofill paste box; the value is sealed to the requester's key, kept in memory-backed storage with a time limit, and wiped |
| **New device or guest** | a matching number on both screens, or a signed, short-lived invite |
| **Settings that spend** | usage guard marks and schedule changes, one fingerprint per change |

## The approval queue

Fingerprint requests that are not part of a live exchange wait in one persistent queue:

- The phone shows a panel with each item readable in full; each has its own Approve and Decline.
- **Approve all** takes one fingerprint and signs one line per item shown. Only items the owner has opened and read to
  the end are eligible, and an item that joined after the owner opened the confirmation is not in the signed bytes.
- Nothing in the queue expires, and it survives restarts of every component.
- **Follow-on jobs.** A background agent that needs a privileged step does all its other work first, puts the step in
  one reviewed script, submits it last with a written brief for what comes after, and finishes. Whenever the owner
  approves (minutes or days later), the step runs and a fresh agent of the same rank starts with the brief and the
  step's outcome. A decline starts nothing. Nothing waits on a timeout, and no agent sits idle holding a session open.

## Properties worth noting

- **Exact content.** The phone recomputes every hash and size from the bytes it displays and signs only what it
  computed, not what the server claims.
- **Independent verification.** The privileged runner and the deploy targets verify signatures themselves against
  pinned keys. The server only carries bytes.
- **Replay protection.** An item is burned on first approval, persisted before the check so a crash cannot resurrect
  it; a deploy can only move a host forward.
- **What you see is what you sign.** A held step shows its whole signed text before the fingerprint, and hidden
  characters are shown as codes.
- **Domain separation.** Batch signatures carry their own tag that no single-item verifier accepts.
- **No approval without a fresh biometric.** Not from the app, not from a notification, not from a stale session. A held
  step may be shown over the lock screen, but the fingerprint is still needed, and screenshots of it are blocked.
- **A snapshot before every package run.** Privileged package operations take a filesystem snapshot first, so a bad
  upgrade can be rolled back.

Short-lived "step-ups" (a held step's yes, enrolling a watch) stay live-only on purpose: each confirms something the
owner is doing at that moment on that device.

## Around the chain

- **Refusals do not teach a way around.** When a guard stops an agent, the log records a fixed reason and never the
  command, and the agent is told not to try another route.
- **The same guards for every provider.** Read-only helpers on a second provider's model are judged by the same rules as
  Claude's.
- **Silence is opt-in.** A job may switch OSWIN to away mode only if the plan the owner confirmed said so.
- **Owner-merge list.** Changes to the approval machinery itself, the guard rails and the deploy path wait for the
  owner's merge, even though agents merge their own ordinary pull requests.
- **Guest tenancy.** Guests reach OSWIN through a gateway into an engine that runs as its own system user, deny by
  default, revocable and wipeable. A caller in call mode can talk to OSWIN but never approve.
- **Read-only security checks** look for exposure (for example, remote root login) and report without changing
  anything; a weekly read-only security review runs on an evidence bundle (see [Operations](operations.md)).

## On film

[![The root step on the phone: one touch on the real fingerprint prompt signs those exact bytes](../../media/reels/posters/f-approvals.jpg)](../../media/reels/ecosystem-dense.mp4)

- [dense cut](../../media/reels/ecosystem-dense.mp4), chapter 6 at 4:24: the root script review on the phone, the real system fingerprint prompt, the terminal waiting and then running; then the secret paste panel with its prefix check.
- [dense cut](../../media/reels/ecosystem-dense.mp4), chapter 1 at 0:08: one root step waiting on desk, phone and watch at once, cleared once.
- [conversation reel](../../media/reels/conversation-b-captions.mp4) ([stand-in voice cut](../../media/reels/conversation-a-voice.mp4)) at 0:40: a spoken go-ahead, then the real "Approve the plan" fingerprint prompt.
- [first cut](../../media/reels/ecosystem-first-cut.mp4) at 0:06: the same root step across all three screens.

All reels and their chapters: [Reels](../reels.md).
