# Cockpit: the CLI and dashboard

On the desk and on the server, OSWIN is also a command-line tool with about 80 verbs. Plain `oswin` opens a
full-screen terminal dashboard; every other verb is a scriptable command that agents use as well as people.

![The dashboard, split view (fixture data)](../../media/neutral/cli-split.png)

## The dashboard

A full-screen terminal cockpit built with a terminal UI toolkit:

- a header with the brain's uptime, conversation state, auto mode and both usage windows;
- the **job tree** with rank marks, step bars, run time, quiet time, the last tool used and files changed, helpers
  folded under their parent and held steps flagged;
- **plan usage** with reset times, **awaiting you** (held steps, held reports, pull requests waiting), the **VPN exit**,
  **desk and links**, the **world state**, scheduled jobs and the batch queue;
- a conversation pane to type to OSWIN, and three views (split, dashboard, terminal).

It renders headlessly with synthetic data for previews and tests (which is how the images here were made), and all
times are 12-hour.

![Dashboard view](../../media/neutral/cli-dash.png)

## The verbs, by area

| Area | Verbs (selection) |
|---|---|
| **Conversation and voice** | mute, unmute, talk, say, stop, end, restart (waits until idle), replies (pin to desk, phone, watch or follow), away and back, call mode, words (teach, preview, forget pronunciations), voice (speaker scoring) |
| **Jobs and agents** | dispatch (desk or server, read-only, model override, list, cancel, resume, message, report), detach (long-running programs as their own units), progress, status, jobs, resume registry |
| **Scheduling and cost** | schedule (list, add, remove, run, calendar), settings (guard marks; changes need approval), usage (per day, per kind, baselines and comparisons), limit override |
| **Approvals and devices** | rootrun (submit, status, cancel, with a follow-on), secret (ask through the desk box or the phone panel), phone (enroll, keys, revoke, update, handover), watch, tenant and guest join keys, field stick |
| **Desk, files and network** | clipboard (desk or phone), notify, send (share, app or peer-to-peer file routes), desk logs (allow-listed), exit (VPN city, country, server, on, off), health (disk, temperature, SMART, failed units) |
| **Reminders and records** | remind (yourself, or an approved text to someone; list, stop, read answers), talks (list, read, restore, forget private talk records) |
| **Knowledge and improvement** | fetch (the web ladder), world, subconscious, today (digest), history (full-text search), proposals, learn, audit, doctor, forge and mod install or rollback, batch, checks, codex |

## Design choices

- **One path for people and agents.** Agents running on the server use the same verbs (for example, `progress`,
  `send`, `rootrun`, `secret ask`), so the rules (approval, routing, scrubbing) apply the same way to both.
- **Typed exit codes** for anything an agent might branch on (a secret not given, a refused dispatch), rather than
  parsing messages.
- **Themed, not hard-coded.** The console's marks, bars and colors come from the active theme pack; the same
  dashboard under the personal theme is on the [Theming](theming.md) page.

## On film

[![The desk: the dashboard and job tree, with a ticker of the CLI's verbs](../../media/reels/posters/f-cockpit.jpg)](../../media/reels/ecosystem-dense.mp4)

- [dense cut](../../media/reels/ecosystem-dense.mp4), chapter 2 at 1:04: the dashboard, job tree and schedule, and a ticker of the verbs.
- [dense cut](../../media/reels/ecosystem-dense.mp4), chapter 10 at 7:38: `oswin doctor` and history search.

All reels and their chapters: [Reels](../reels.md).
