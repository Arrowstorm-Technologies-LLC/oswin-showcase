# Operations: cost, autonomy and self-maintenance

A system that runs agents all day has to know what it is spending, notice when something is wrong, and improve
without being asked, ideally without spending model tokens to do any of that. Most of what is on this page runs on
fixed rules and plain code; Claude is called only where judgment is needed.

## Cost and usage

- **A usage ledger** records every job's cost per day, per kind of work and per rank.
- **Plan usage on every device.** The five-hour and weekly windows of the subscription are shown on the desk, the
  CLI, the phone, the widget, the tiles and the watch face, with reset times.
- **Guard marks.** Thresholds hold heavy work back as a window fills (weekly, five-hour, the daily digest, the second
  provider's lanes). Changing a mark needs an approval, so an agent cannot raise its own budget.
- **Baselines and comparisons.** Usage can be compared between two windows (before and after a change), and a
  routing audit finds jobs that ran on a costlier model than their rank calls for.
- **Limit resume.** Work stopped by a usage limit is paused cleanly and resumed when the window opens again.

## Zero-token awareness

- **World state.** Every two minutes a plain snapshot of the household of machines is written: what is running, what
  is waiting, conversation state, open resume files. The brain reads it instead of spending tokens finding out.
- **A rule watcher** ("subconscious") runs fixed rules over the world state and logs what it would raise. It is
  deliberately log-only until its rules have earned trust.
- **Doctor**: a read-only health look over service units, timers, pending upgrades, budgets and stale worktrees.
- **A health timer** checks disk, temperatures, SMART and failed units.

## Scheduling

One scheduler runs every timed job (digests, sweeps, audits), usage-guarded, with sealed job specs so a scheduled
job cannot be quietly rewritten. Schedules can be paused, rescheduled and added from the phone with a fingerprint per
change, and mirrored one way to a calendar.

## Self-improvement, with the owner in the loop

- **Self-learning** collects friction (where the owner had to repeat or correct something), error signatures and
  lessons, and runs a regression watch so a fixed problem that comes back is noticed.
- **Proposals.** Reviewer notes and suggested changes wait as proposals the owner approves or rejects; nothing is
  applied on its own.
- **A weekly self-audit** runs Claude read-only on an evidence bundle (logs, metrics and configuration, no
  transcripts) and files what it finds. A lead agent now runs it with ranked helpers. Stages that repair a finding and
  check it again are built, and only observe until the owner turns them on. A security review runs the same way.
- **History search**: one full-text index over the journal, handoff notes and memory.
- **Handoff notes.** Every repository has a "current state" note plus a dated archive, kept up to date by every agent
  that changes something, so the next session starts from facts rather than from memory.

## Talk records

Not every good conversation is a task. When one worth keeping ends, OSWIN can write **a short private record per topic**:
what was discussed and where it landed, in its own words, never a transcript. A later talk on the same subject revises
the record instead of adding another.

- **Personal is the default when unsure.** Personal records are kept apart from the rest, and the daily journal says
  only that a personal talk took place.
- **"Off the record" writes nothing.**
- **You stay in charge.** The last ten versions of a record can be restored, and forgetting one also removes its
  versions, its journal lines and its search entries. An encrypted backup may keep a copy until it expires.
- **Only the front-desk conversation can read them.** Background agents, other model providers and callers are refused.
  Passwords and keys are masked before anything is written.
- **The honest limit:** this is enforced by OSWIN's own guards, not by the operating system, because it all runs under
  one user account.

The feature is on by default. This showcase describes how it works and never shows a record.

## Keeping the live system safe

- **Self-deploy.** The desk follows the main branch every few minutes, but only when it is idle.
- **A frozen prompt surface.** The assembled system prompts are snapshot-tested, so a change to the assistant's
  instructions shows up as a reviewed diff rather than a surprise.
- **Durable writes.** State files are written crash-safe.
- **Restart safety.** Restarts wait until nothing is being spoken, played or awaiting a fingerprint (see
  [Voice](voice.md)).

## Parked on purpose

The multi-provider router is built and [off by default](agents.md#the-compute-pool-built-off-by-default). A nightly
reflection pass is designed but not running, and the weekly audit's own repairs wait for the owner to switch them on.

## On film

[![One read-only health check: oswin doctor](../../media/reels/posters/f-operations.jpg)](../../media/reels/ecosystem-dense.mp4)

- [dense cut](../../media/reels/ecosystem-dense.mp4), chapter 10 at 7:38: `oswin doctor` (7:45) and history search (7:55).
- [dense cut](../../media/reels/ecosystem-dense.mp4) at 5:45: the weekly audit's research pass (finds sorted by impact; proposals only).
- [dense cut](../../media/reels/ecosystem-dense.mp4), chapter 3: usage limits on the phone.

All reels and their chapters: [Reels](../reels.md).
