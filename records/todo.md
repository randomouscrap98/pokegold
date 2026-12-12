# TODO

Open work only. Completed work is in [history.md](history.md) and [reports/](reports/);
facts and measurements are in [research/](research/), and deferred ideas are in
[discussions/](discussions/). Loose structure is intentional; this is a working snapshot.

## Now: full playtest

The Crystal/Perfect Crystal content is ported and the map rework was approved. The main
repo's `crystal` branch is at `9214a7f4`; fix what the playtest reports.

- Phone calls, trainer battles and story events past Route 29. The intro, Mom, Elm's lab and
  a wild battle have been checked by script (`tools/*_smoke.py`).
- The reworked maps: Lance's room walk-in (gold coordinates/movements restored), the Ruins
  hidden walls into the item rooms, the Burned Tower hole, the Goldenrod rooftop stairs and
  the Dragon Shrine entry.
- Unown word walls: reworked for DMG but unverified in the emulator (they need a solved
  puzzle). Check them when playtesting the Ruins.
- CGB polish: map sign window attributes and word-room palettes.

## Tooling and test gaps

- Smoke scripts drifted: `story_smoke.py` stalls at Mom, and `lab_smoke.py` no longer picks
  a starter (timing, not a game bug as far as checked). See
  [conversion and test tools](research/20261120_conversion-tools.md).
- After changing any pic, rerun `python3 ignore/claude/tools/port/pack_pics.py
  gfx/pics_gold.asm` if a Pics section overflows.

## Working rules for autonomous runs

- Work in the main repo on a local branch `crystal`. Commit small steps that build. Never
  push, never touch master. Merging upstream pret/pokegold into `crystal` is allowed.
- Every step must pass `make` (gold). A headless smoke test (PyBoy via uv, kept in
  `ignore/`) boots the ROM, and screenshots go to `ignore/smoke/` for the user.
- Don't stop for checkpoints. Keep going as long as possible. When a decision is needed, do
  work that doesn't depend on it and add the question below.
- Log progress in [history.md](history.md) and remove finished items from this file.

## Decided

- **Scope in:** the Crystal content and Perfect Crystal changes in the completed phases.
  **Out:** Battle Tower, the Crystal intro and all mobile features.
- **Front pics:** static everywhere (Crystal's frame 0). CGB-only animation is a possible
  later idea.
- **Tilesets:** keep gold's; Crystal-only maps get small tilesets extracted from Crystal.
  See [map blocks on DMG](research/20261120_crystalize-map-blocks.md).
- **Wild data:** the hack's tables (including Crystal swarms and headbutt sets), with
  `EASY_ENCOUNTERS` variants. See [wild data](research/20261120_wild-data.md).
- **Build flags:** Makefile vars become rgbasm `-D` flags, following the `_GOLD`/`_DEBUG`
  pattern (`Makefile:116-121`). A stamp file forces a rebuild when flags change.
  - `EASY_ENCOUNTERS` (default on): off = the hack's original rates. On = every
    non-legendary 1% mon raised to at least 5%; legendaries stay at 1%. Covers the hack's
    1% mons too.
  - `RED_LV100` (default off): off = Red's original G/S levels.
- **Presentation:** the title screen stays Gold for now, gold's male preset names are kept,
  and `RED_LV100` off keeps Crystal's original Red party.

## Ideas (not scheduled)

- **Suicune title:** replace gold's Ho-Oh/Lugia OBJ sprite with Suicune. Measured, but
  deferred; see [Suicune title](discussions/20261120_suicune-title.md).
- **CGB-only animated front pics:** possible later; static everywhere for now.

## Questions for the user

None open.
