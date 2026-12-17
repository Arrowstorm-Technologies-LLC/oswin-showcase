# The avatar and the hologram engram

OSWIN has a face on every surface, and it is the same character driven by the same state stream: listening, thinking,
speaking, waiting, with one satellite per running background job.

![Engram and states](../../media/engram-states.png)

## Two generations

- **A 3D servo-skull** (the first theme) rendered natively on the phone with Filament from a glTF asset; its jaw and
  vents follow the loudness of the voice. Built and rigged headlessly in Blender scripts so builds are reproducible.
- **A hologram engram** (the current theme): a light, talking glyph rather than a 3D head, with a rank-glyph system
  for agents, orbiting job marks, progress rings and a usage fill. Drawn natively on desk, phone and watch from shared
  design tokens.

![Rank glyphs](../../media/rank-glyphs.png)

## Design process

- A master design document covers the look across every surface, the rank registry, and a re-theme pipeline in which
  a theme is a data file, so changing the whole visual and verbal identity is a configuration change.
- Each surface is rendered from its own real code (desk overlay, phone app and watch app on emulators), never from a
  stand-in, and checked by pixel sampling against the palette.
- Rank glyphs are checked against the final set; the colors encode an agent's lane (for example, a
  distinct field color for agents running on a second model provider).

## Ranks

Background agents wear ranks in the Necron theme: Scarab (cheap menial chores), Spyder (single-pass research),
Tomb Crawler (ordinary fixes), Glyphwright (art and 3D), Cryptek (heavy builds), Lychguard (security), Pathfinder Wraith
(deep research), Deathmark (authorized offensive security) and Monolith (the top rank, a model-enforced heavy lane).
A helper is always ranked strictly below its parent.
