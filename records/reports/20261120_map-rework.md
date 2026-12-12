# Map rework

_Migrated from `ignore/claude/history.md` on 2026-12-11._

Session 3: the map-block translation bug fix, the full map rework and the approved review.

## Session 3

- The user committed the conversion on `crystal` (`96290981`), so the commit-permission question is closed. Note: `tools/lzcomp` (a binary) is included in that commit.
- Decided: leave the title screen as Gold for now (the Suicune idea stays under Ideas); keep gold's male preset names; `RED_LV100` off keeps Crystal's original Red party. The user will review the translated maps.
- Map review was broken: `blk.py` resolved every tileset one entry early (`Tileset0` vs `const_def 1`), so the review renders and 50 translated maps used the wrong tileset. Fixed, plus `parse_maps` dropping shared `.blk` labels. Redid map blocks ([Map blocks on DMG](../research/20261120_crystalize-map-blocks.md)):
  - Exact Crystal layouts where possible; gold layouts for retiled-only maps (Ice Path, Lance's room with gold events/movements, Celadon Mansion roof with the fisher moved).
  - Crystal metatiles appended to gold Ruins (chamber hidden walls, item rooms), Tower (Burned Tower hole) and Cave/Dark Cave; `changeblock` ids remapped.
  - New tilesets extracted from Crystal: Dragon Shrine, Goldenrod Dept. Store roof, Wise Trio's room, Radio Tower 2F, four Unown word rooms (`TILESET_*_WORD_ROOM` are real tilesets now).
  - Cerulean Cave (hack) retranslated exactly from the first 135 bytes of the hack's `.blk` (its 2F/B1 files are 400 bytes, but the headers say 15x9).
  - New tools: `merge_blk.py`, `crystal_ts.py`, `metasheet.py`, `event_check.py`, `review_maps.py`. Build + smoke OK, map tour 383/383, new review in `ignore/map_review/`.
- Celadon Dept Store 1F/6F: restored Crystal's second (top-left) flowerbox, which had been replaced with gold floor (`--force-approx` at (0,1)).
- Map review: final panel tints blocks that differ from Crystal's pixels in yellow (skipped when >20% differ).
- Ecruteak City reverted to gold's layout (user preferred gold's Burned Tower exterior; only blocks (2,0),(3,0) had differed).
- The user approved the map review.
- Wrap-up: the game is ready for the user's full playtest. The map rework is uncommitted in the main repo (backup in `patches/crystal.diff`).
