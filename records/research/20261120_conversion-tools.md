# Conversion and test tools

_Migrated from `ignore/claude/tools/index.md` on 2026-12-11._

Scripts for building and testing the conversion. The scripts themselves remain under
`ignore/claude/tools/` in the project tree; a local, uncommitted copy is kept in
`records/private/tools/`.

- `check.sh`: builds gold and runs the smoke test. Run it as `sh ignore/claude/tools/check.sh`
  (the container has no bash).
- `smoke.py`: a headless PyBoy boot in DMG and CGB modes (intro → title → new game). Screenshots go to `ignore/smoke/shots/`, and the vanilla reference shots are in `ignore/smoke/baseline/`.
- `smoke_play.py`: a longer run: new game as Kris or Chris, mash through the intro into the bedroom and open the start menu. Writes a contact sheet.
- `map_tour.py`: warps to every map from a fresh overworld state and screenshots each one (`ignore/smoke/maptour/`). Flags maps that fail to load.
- `checkpoint.sh`: saves the main repo's uncommitted work as `patches/crystal.diff` and commits the notes repo.
- `port/`: conversion scripts.
  - `trainers.py`: hack parties → modern parties.asm.
  - `wild.py`: hack wild tables, with `EASY_ENCOUNTERS` variants. `best_rates.py` checks the result.
- `wild_compare.py`: compares a build's wild data (built with `EASY_ENCOUNTERS=0`) against the Perfect Crystal ROM byte for byte, matching tables by map name. `uv run python wild_compare.py <built tree>`.
  - `lz.py`: Gen 2 LZ decompressor. `pic2png.py`/`raw2png.py`: 2bpp → PNG.
  - `pack_pics.py`: repacks the Pics sections.
  - Map blocks ([details](20261120_crystalize-map-blocks.md)): `blk.py` (translator, shared helpers), `merge_blk.py` (per-block merge with overrides), `crystal_ts.py` (extract/append Crystal metatiles into gold tilesets), `metasheet.py` (metatile sheet), `event_check.py` (events on blocking collision), `review_maps.py` (gold | Crystal | final review sheets in `ignore/map_review/`).
- `story_smoke.py`: new game → bedroom → Mom → New Bark. As of 2026-11-23 it stalls in Mom's dialog (input timing).
- `lab_smoke.py`: warps into Elm's lab and mashes through to receiving a starter (verified: Totodile received). As of 2026-11-23 it no longer gets a starter on the current or the previous build (party 0 after the ball step), probably input timing; the scene itself completes.
- `battle_smoke.py` (+ `path.py`, a BFS over map collision): from Elm's lab, walks into Route 29 grass and fights a wild Pidgey. Verified: pics, backpics, HUD and move menu are fine.

Research helper scripts (`rare_grass.py`, `stats.py`, `rom.py`, `diffsym.py`) remain under
`ignore/claude/research/`; local copies are in `records/private/research/`.
