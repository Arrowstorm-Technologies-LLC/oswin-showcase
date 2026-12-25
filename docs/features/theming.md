# Theming: one system, any look

Everything you see in this showcase is drawn in the **Neutral (Graphite)** theme: calm graphite surfaces, one blue
accent, plain system type, and the "Field" avatar. That is a deliberate choice, and also the demonstration: OSWIN was
built and is used day to day under a very different theme, and switching between them is a configuration change, not
a rewrite. This page shows how that works, with two personal themes (**Necron** and **Grey Knights**) as alternates.

> The Necron and Grey Knights themes are personal, non-commercial skins inspired by a tabletop setting. Anything meant
> for other people ships neutral. They stay here because they show the theming system doing real work: looks as far apart
> as a product UI, a hologram tomb and an armored helm in a chapel window, driven by the same code.

![The theming pipeline](../../media/diagrams/theming-pipeline.png)

## The rule that makes it possible

**On a re-theme, structure and behavior stay identical; only values change.** Layout, navigation, protocol ids,
job states, timings, accessibility and every safety rule belong to the system. Palette, type, shapes, motion curves,
iconography, the avatar, sounds, the persona's wording and the rank display names belong to the theme.

That rule was written down first, in a master design document, before any second theme existed. The document
catalogs every surface (desktop, desk overlay, terminal console, phone, watch, tiles, watch face, widget, voice and
sound), the full token set, every place a theme name was baked in, and a ranked list of the refactoring debt that
stood between "a theme" and "a configuration". The debt was paid down before the second pack was written.

## What a theme pack carries

| Group | Examples |
|---|---|
| Color | the core palette and every derived role: canvas, cards, hairlines, text tiers, one accent, warn and danger families |
| Type and shape | font families and sizes, corner radii, hairline weights, whether corners are rounded or chamfered |
| Motion | curves and flicker styles inside fixed durations (durations are structure) |
| Avatar | which avatar each surface draws and its colors in each state |
| Rank display | per role: display name, spoken form, letter, color and mark style |
| Persona | the theme paragraphs of the assistant's character: manner, address, titles, canned lines |
| Console | the terminal marks, bar glyphs and code style of the CLI cockpit |
| Sound and voice | chimes, audio effect preset, word lists |

A **theme map** is the record of every value for one theme. The server reads a run-time pack built from it; the
Android apps are built with one flag per theme, which selects shared color tokens, rank art and resource overlays.
A single vector file holding the rank table is **byte-identical in both repositories**, and tests on both sides
fail if either drifts.

## Four packs today

| Pack | Status | Character |
|---|---|---|
| **Neutral (Graphite)** | the showcase default | graphite #0E1014, one accent #5B8CFF, system sans, the Field avatar, plain role names, a plain professional persona |
| **Necron** | personal | black-green and brass, a hologram "engram" glyph, faction-style rank glyphs, an in-character persona and voice effect |
| **Grey Knights** | personal, the newest | steel, gold and pale blue, a 3D armored helm, engraved rank emblems, blackletter headings, its own persona, voice and sounds |
| **Mechanicus** | the first theme, kept restorable | red and brass, a 3D servo-skull avatar; extracted as "pack one" so the pipeline could be proven against a theme that already existed |

The extraction of the first theme was the pipeline's own regression test: re-theming from Mechanicus to Mechanicus
had to produce an empty diff before a second theme was worth writing.

## Role ids: the layer that never changes

Agents have ranks (see [Agents](agents.md)). Early on, a rank's id *was* its display name, which meant renaming a rank
was a wire-protocol change. The fix was a stable **role id** per rank, used on the wire, in the job ledger, in
dispatch records, in config and in tests. Display names come only from the active pack.

| Role id | Letter | Tier | Neutral | Necron | Mechanicus | Grey Knights |
|---|---|---|---|---|---|---|
| `chore` | S | 0 | Runner | Scarab | Servitor | Servo-cherub |
| `research` | L | 1 | Analyst | Spyder | Logis | Acolyte |
| `fix` | E | 1 | Engineer | Tomb Crawler | Enginseer | Techmarine |
| `deep_research` | X | 2 | Researcher | Pathfinder Wraith | Explorator | Librarian |
| `art` | A | 2 | Designer | Glyphwright | Artisan | Artificer |
| `data_parse` | K | 3 | Data Engineer | Lexmechanic | Lexmechanic | Scribe |
| `security` | M | 3 | Security | Lychguard | Tech Marine | Paladin |
| `offensive` | I | 3 | Red Team | Deathmark | Skiitari | Purifier |
| `build` | T | 4 | Staff Engineer | Cryptek | Transmechanic | Justicar |
| `research_head` | R | 5 | Research Lead | (neutral name) | (neutral name) | Master Librarian |
| `security_head` | C | 5 | Security Lead | (neutral name) | (neutral name) | Castellan |
| `tech_head` | F | 5 | Engineering Lead | (neutral name) | (neutral name) | Forge Master |
| `heavy_build` | O | 5 | Principal | Monolith | Ordinatus | Grand Master |
| `health` | B | lane | Health | Biomancer | Biologis | Apothecary |

Two details show the layer is real rather than cosmetic:

- **Old records keep their meaning.** The ids used before the change live on as alias data that is never trimmed.
  Every reader of a stored or received rank maps through it, so years-old ledger rows, sealed schedules and older
  app builds still resolve to the right role. The wire can keep sending the old ids until every client is updated.
- **Plain words are not ranks by accident.** The neutral names are ordinary words: "Security:", "Engineer:",
  "Health:". If they were always parsed as rank labels, a job titled "Health: weekly summary" would silently get a
  rank. So a pack can declare that its names parse only while it is active; the personal packs' names always parse.

## Rank marks: glyphs versus tiers

The personal theme tells ranks apart by **glyph and color**. The neutral theme deliberately does not: every rank is
the same silver, and rank is told by **tier**, as a cluster of light points that grows denser, brighter and trails
longer with tier. Ranks of the same tier share a mark; the name beside it tells them apart. The health lane is a
hollow ring and an unassigned job a dashed one.

At small sizes density stops being visible, so the mark was **measured** rather than judged by eye: below about
26 px the apps fall back to a solid disc whose diameter and lightness still step with tier (the luminance steps per
tier were sampled at 16, 19, 24, 32, 48 and 96 px). The terminal cockpit draws the same idea as braille cells that
fill with the tier.

| Neutral: tier marks, every size | Necron: rank glyphs |
|---|---|
| ![Tier marks](../../media/neutral/tier-marks.png) | ![Rank glyphs](../../media/necron/rank-glyphs.png) |

## Side by side: the same screens, two packs

All captured from Android and Wear OS emulators on demo data. The desk overlay and the CLI are rendered headlessly from
the server's own code. Both columns began as one commit built once per theme; the neutral dashboard, jobs and chat
screens were taken again in late December 2026 from a newer build, where the conversation screen is called Chat.

**Phone: dashboard, jobs and chat**

| Neutral | Necron |
|---|---|
| ![](../../media/neutral/phone-dashboard.png) | ![](../../media/necron/phone-dashboard.png) |
| ![](../../media/neutral/phone-dashboard-jobs.png) | ![](../../media/necron/phone-dashboard-jobs.png) |
| ![](../../media/neutral/phone-chat.png) | ![](../../media/necron/phone-terminal.png) |

**Phone: desk view and the home-screen widget**

| Neutral | Necron |
|---|---|
| ![](../../media/neutral/phone-avatar-jobs.png) | ![](../../media/necron/phone-avatar-jobs.png) |
| ![](../../media/neutral/phone-widget.png) | ![](../../media/necron/phone-widget.png) |

**The avatar's states on the phone** (idle, listening, thinking, speaking, with eight jobs in orbit)

![Neutral states](../../media/neutral/phone-states.png)
![Necron states](../../media/necron/phone-states.png)

**Watch: home with jobs, tiles and the watch face**

| Neutral | Necron |
|---|---|
| ![](../../media/neutral/watch-main-jobs.png) | ![](../../media/necron/watch-main-jobs.png) |
| ![](../../media/neutral/watch-tile-jobs.png) | ![](../../media/necron/watch-tile-jobs.png) |
| ![](../../media/neutral/watch-face.png) | ![](../../media/necron/watch-face.png) |
| ![](../../media/neutral/watch-face-ambient.png) | ![](../../media/necron/watch-face-ambient.png) |

![Neutral watch states](../../media/neutral/watch-states.png)
![Necron watch states](../../media/necron/watch-states.png)

| Neutral server tile | Necron server tile |
|---|---|
| ![](../../media/neutral/watch-tile-server.png) | ![](../../media/necron/watch-tile-server.png) |

**Desk overlay** (idle, listening, thinking, speaking, seven jobs, usage near the limit)

![Neutral desk overlay](../../media/neutral/desk-overlay.png)
![Necron desk overlay](../../media/necron/desk-overlay.png)

The personal theme's hologram glyph, rendered in its states for the design document:

![Necron engram renders](../../media/necron/engram-states-render.png)

**CLI cockpit** (fixture data)

![Neutral CLI](../../media/neutral/cli-split.png)
![Necron CLI](../../media/necron/cli-split.png)
![Necron CLI, dashboard view](../../media/necron/cli-dash.png)

## Grey Knights: a second personal pack

This is the fourth pack, personal and non-commercial like Necron. It also bends the rule at the top of this page: some
screens are laid out differently here. The jobs become a list of engraved ranks, chat loses its box, and settings gain
tiles. The navigation, safety rules, protocol and job states are still the system's own.

| Dashboard | Jobs | Chat | Settings |
|---|---|---|---|
| ![](../../media/grey-knights/phone-dashboard.png) | ![](../../media/grey-knights/phone-dashboard-jobs.png) | ![](../../media/grey-knights/phone-chat.png) | ![](../../media/grey-knights/phone-settings.png) |

**The desk view unfolds.** At rest it shows the three jobs that matter most, with one that waits for an answer first. A
tap unfolds every running job. A job on the strongest model is lit from behind like a lamp. Only this pack has the
unfolding list and the lamplight today.

| Desk view | Unfolded |
|---|---|
| ![](../../media/grey-knights/phone-desk.png) | ![](../../media/grey-knights/phone-desk-list.png) |

**On the watch**: the helm in its states, the home screen, the jobs tile, and a face that changes from day to night.

![Grey Knights watch states: idle, listening, thinking, speaking](../../media/grey-knights/watch-states.png)

| Home with jobs | Jobs tile | Face, day | Face, night |
|---|---|---|---|
| ![](../../media/grey-knights/watch-main-jobs.png) | ![](../../media/grey-knights/watch-tile-jobs.png) | ![](../../media/grey-knights/watch-face-day.png) | ![](../../media/grey-knights/watch-face-night.png) |

*Emulator captures with made-up jobs and usage. Zero steps and the dashes are the emulator's empty placeholders, not
readings.*

**The desk spirit** (opt-in, see [Avatar](avatar.md)): a broken helm in cold fire, rendered from the overlay's own code.

![The desk spirit: at rest, listening, thinking, speaking, needs an answer, no link](../../media/grey-knights/desk-spirit.png)

Adding this pack left the neutral and Necron screenshot tests pixel-identical.

## Light mode, a neutral-only feature

The neutral phone app follows the system's light or dark setting at run time, without a restart. Additive light needs
a dark ground, so in light mode the Field is drawn as ink on a paper pool rather than as glowing points. The desk
overlay has the same light look (light, dark, or following the desktop). The watch, tiles, face, widget and alert
dialogs stay dark in every theme by design.

| Dashboard | Jobs | Chat | Desk view |
|---|---|---|---|
| ![](../../media/neutral/phone-dashboard-light.png) | ![](../../media/neutral/phone-dashboard-jobs-light.png) | ![](../../media/neutral/phone-chat-light.png) | ![](../../media/neutral/phone-avatar-jobs-light.png) |

![Light states](../../media/neutral/phone-states-light.png)
![Desk overlay, light](../../media/neutral/desk-overlay-light.png)

## How the neutral pack was built

- **One spec, every surface.** A single shared spec fixed every value (palette, type, shapes, rank names, the tier
  mark, the avatar's states) before any surface was touched. Agents working on the server, the apps and the watch
  face each built from it, and any value that could not work on a surface had to be changed in the open, with the
  reason, rather than silently diverging.
- **Contrast checked, not assumed.** Body text is 15.6:1 on the canvas and secondary text 7.2:1. The spec's hairline
  turned out to be 1.4:1 and vanished at terminal cell size, so the terminal borders take a stronger gray; the status
  badge's accent was deepened so text on it holds 4.9:1.
- **The avatar was auditioned.** Three neutral avatar concepts were rendered on every surface (states, busy jobs,
  tiles, widget, watch, CLI); the owner picked "Field", a sphere of light points with agents as point clusters that
  draw their own fading orbits.
- **The old look was proven untouched.** The personal theme's screenshot tests stayed pixel-identical (46 of 46 app
  shots); the neutral and personal-theme suites passed, and the first theme's suite matched main (two known art-test
  failures there, unchanged).

## What is not themed yet

The neutral pack uses the existing synthesized chimes and the configured voice, and a few server-side lines that
brief background agents still name ranks in code. The persona text for the neutral pack ("the Coordinator") is a
working draft.

## On film

Both ecosystem reels end on the same move: desk, phone and watch together in Graphite, then a single wipe re-skins
all three into the personal pack on the score's big drop. App themes are build variants, so each wipe joins two
identical takes recorded once per theme; the claim is one theme pack for every surface, not a live switch.

| Dense cut finale (0:35) | First cut finale (0:21) |
|---|---|
| [![Dense cut finale](../../media/reels/posters/ecosystem-dense-finale.jpg)](../../media/reels/ecosystem-dense-finale.mp4) | [![First cut finale](../../media/reels/posters/ecosystem-first-cut-finale.jpg)](../../media/reels/ecosystem-first-cut-finale.mp4) |

The three earlier per-device reels each wipe from Graphite to the personal pack midway through the same take:

| Terminal (0:41) | Phone (0:46) | Watch (0:48) |
|---|---|---|
| [![Terminal reel](../../media/reels/posters/early-terminal.jpg)](../../media/reels/early-terminal.mp4) | [![Phone reel](../../media/reels/posters/early-phone.jpg)](../../media/reels/early-phone.mp4) | [![Watch reel](../../media/reels/posters/early-watch.jpg)](../../media/reels/early-watch.mp4) |

All reels and their chapters: [Reels](../reels.md).
