# Knowledge and domain pipelines

The control plane is general; these are the pipelines built on it. Each one is a mix of plain code (fetching,
parsing, filing, checking) and Claude where judgment is needed, scheduled and usage-guarded like everything else.

## The fetch ladder: reading the web without breaking rules

A single read-only page reader used by OSWIN and every agent. It climbs from the cheapest honest route to heavier
ones and stops at the first real content:

1. official APIs and structured routes (including wiki and video-site routes that return facts, chapters and a
   timestamped transcript);
2. a plain request with ordinary headers;
3. browser-impersonating HTTP clients;
4. real headless browsers;
5. a challenge solver and proxies.

It never goes past a login or a paywall, records per site which rung works, and when a page stays unreachable it says
*why* (blocked, login, paywall, not found) rather than returning an empty page. Text can be filtered to the main
content, a section or a pattern, and statistics show the ladder's hit rate per host.

A trimmed, runnable miniature of the ladder is published here as a puzzle, written in an invented rune script:
[the rune file](../rune-puzzle/README.md). On film: the [dense cut](../../media/reels/ecosystem-dense.mp4) at 6:05.

## The modding forge

A server-side pipeline that designs, builds, checks, installs and rolls back game mods across machines: a mirror of
the mod setup, recipes, a build and check stage, an outbox, an approval step, install on the gaming desktop, and
one-command rollback. It runs for two large PC games today, and an automatic sync keeps the mirror current after any
change.

## News digest

A topic digest morning and evening, pulled from a configured list of topics with a guarded search, and a "told"
ledger so the same headline is never delivered twice.

## Daily job-search pipeline

A daily batch search for open roles, fit scoring against a profile with a fixed bar, tailored resume documents for
the strongest matches, an empty-run summary when nothing clears the bar, and a weekly report of skill gaps that the
listings keep asking for.

## Hobby compendium keeper

A scheduled sweep three times a week that collects new material on a hobby subject and files it into a structured
library by code, falling back to a reading backlog when nothing new appears.

## Sleep pipeline (opt-in)

Overnight sensor chunks from the watch and, optionally, the phone's health store are ingested, folded into one night
even when the night was broken into several sessions, staged by a local model running on the CPU, and kept in an
encrypted store. Reports are numbers only, a separate upload key can post health data and nothing else, and agents
are refused access to the store. No health values appear in this showcase.

## Smaller pieces

- **Camera answers.** A photo plus a spoken question from the phone goes to a vision model; image metadata is
  stripped first.
- **Translation** for the keyboard (see [Keyboard](keyboard.md)), served by the server.
- **File sharing.** A private network share with a quiet notice on the phone, and a peer-to-peer file route between
  devices (see [Network](network.md)).

## On film

[![The fetch ladder, a real run: the plain request hits a challenge and the next rung reads the page](../../media/reels/posters/f-pipelines.jpg)](../../media/reels/ecosystem-dense.mp4)

- [dense cut](../../media/reels/ecosystem-dense.mp4) at 6:05: the fetch ladder, a real run against a public page.
- [dense cut](../../media/reels/ecosystem-dense.mp4) at 5:20: the modding forge (build, checks, approve, install, rollback point); 5:35: research batches.
- [dense cut](../../media/reels/ecosystem-dense.mp4), chapter 9 at 7:12: the news digest and the job hunt (sample data only).
- Not filmed: the compendium keeper and the opt-in sleep pipeline (left out on purpose).
- The [rune puzzle](../rune-puzzle/README.md) is a trimmed, runnable piece of the fetch ladder written in an invented script.

All reels and their chapters: [Reels](../reels.md).
