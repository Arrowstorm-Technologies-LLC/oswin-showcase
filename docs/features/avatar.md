# The avatar

OSWIN has a face on every surface, and it is the same character driven by the same state stream: idle, listening,
thinking, speaking, with one satellite per running background job, a progress arc for the work in flight and a ring
for plan usage.

In the neutral theme that face is **the Field**: a sphere of light points turning slowly. Background agents are point
clusters on an orbit around it, each drawing its own path as a fading trail; there is no drawn orbit line. A job's
rank shows as the cluster's density, brightness and trail length.

![The Field on the phone: idle, listening, thinking, speaking](../../media/neutral/phone-states.png)

## One character, four surfaces

| Surface | How it is drawn |
|---|---|
| **Phone** | a native painter in the app, in the dashboard header and full screen in the desk view; light and dark |
| **Watch** | the same painter sized for a 1.5-inch round screen, plus a jobs scene with steps per agent |
| **Desk overlay** | a port of the phone painter on the desktop's always-on-top overlay, on the same stage and job feed as every other avatar |
| **Terminal** | braille cells: the orb as a full cell, rank as a cell that fills with the tier, dotted bars for progress and usage |

![Desk overlay: idle, listening, thinking, speaking, seven jobs, usage near the limit](../../media/neutral/desk-overlay.png)

| Watch: jobs in orbit | Phone: desk view |
|---|---|
| ![](../../media/neutral/watch-main-jobs.png) | ![](../../media/neutral/phone-avatar-jobs.png) |

## What the avatar tells you

- **State.** Idle is a dim, slow breath. Listening brightens and lifts the points. Thinking sweeps a band of light
  round the sphere. Speaking follows the loudness of the voice, so the sphere moves with the words.
- **Jobs.** Seven seats on the orbit, three smaller "moons" for helpers of a job, and a "+N" when there are more.
  A finishing job flashes once before it leaves.
- **Rank.** A cluster's density, light and trail grow with the agent's tier (see [Agents](agents.md)). Below about
  26 px density stops being visible, so the mark falls back to a solid disc stepped in size and lightness; this was
  measured per size, not judged by eye.
- **Lanes.** Agents on a second model provider wear a distinct field color; jobs on a stronger model than their rank
  normally uses ("turbo") wear an amber ring; desk-side jobs carry a small base line.
- **Usage.** The ring around the sphere turns amber near the plan's usage limit and red at it.

![Tier marks at every size](../../media/neutral/tier-marks.png)

## Design process

- A master design document covers the look across every surface, the rank registry and the re-theme pipeline (see
  [Theming](theming.md)), so the avatar is a theme value, not a hard-coded asset.
- Three neutral avatar concepts were auditioned on every surface before one was picked. The other two stay on file.
- Each surface is rendered from its own real code (desk overlay headless, phone and watch on emulators), never from
  a stand-in, and checked by pixel sampling against the palette. The phone's light look draws the same scene as ink
  on a paper pool, because additive light needs a dark ground.

## Earlier generations

Under the personal themes the same slot holds a 3D skull rendered with Filament from a glTF asset (its jaw and
vents follow the voice; built and rigged headlessly with Blender scripts so builds are reproducible) and, later, a
hologram glyph with per-rank glyph badges. Both are shown on the [Theming](theming.md) page; the state stream, seats,
moons and rules they draw are the same.

## On film

[![The phone as a desk display: the Field avatar, with the desk overlay and watch beside it](../../media/reels/posters/f-avatar.jpg)](../../media/reels/ecosystem-first-cut.mp4)

- [dense cut](../../media/reels/ecosystem-dense.mp4), chapter 2 at 1:04: the desk overlay cycling through listening, thinking, speaking and jobs in orbit; the phone's desk view in chapter 3.
- [first cut](../../media/reels/ecosystem-first-cut.mp4) at 1:08: the phone's desk view next to the desk overlay and the watch.

All reels and their chapters: [Reels](../reels.md).
