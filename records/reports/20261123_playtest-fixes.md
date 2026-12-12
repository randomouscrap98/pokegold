# Playtest fixes

_Migrated from `ignore/claude/history.md` on 2026-12-11._

Playtest-driven fixes after the map rework: Kris palettes, wild-data verification, Elm's lab and block-0 handling.

## 2026-11-23

- Playtest: Kris was red on CGB. Ported Crystal's `SpawnPlayer` palette override (PAL_NPC_BLUE when female) into `engine/overworld/player_object.asm`. Verified blue with `smoke_play.py girl cgb`.
- Checked Perfect Crystal's title screen: no extra menu options; its only change (password-free clock reset, Down+B+Select) was already ported.
- Intro shrink sprite also used red for Kris: `Intro_PlaceChrisSprite` now picks PAL_OW_BLUE when female (as Crystal's `Intro_PlacePlayerSprite`). Frames during the shrink match Crystal pixel for pixel on CGB.
- Wild data verified against the Perfect Crystal ROM (`tools/wild_compare.py`, build with `EASY_ENCOUNTERS=0`): grass (94), water (64), swarms, fishing groups, trees/rocks, Bug Contest all byte-identical. Only mismatch: Cerulean City's map-header fishing group is NONE, the hack has LAKE (`data/maps/maps.asm:229`). With `EASY_ENCOUNTERS=1`, 42 slots differ, as expected.
- Elm's lab: Crystal's computer (block $21) was missing, so Elm stared at the floor during the email scene. The lab now has its own tileset extracted from Crystal (`TILESET_ELMS_LAB`, 67 tiles, Crystal's blk). Gold's lab tileset had 1 free tile slot; the computer needs 14.
- Found a `crystal_ts.py extract` bug: it renumbered blocks from 0, but `GetCoordTileCollision` treats block 0 as "no block" (collision $ff, impassable). Now numbering starts at 1. Elm's lab verified walkable (`lab_smoke.py`). Fixed in Wise Trio's room and the four Unown word rooms too: blk ids +1, dummy metatile 0 prepended. Room visuals checked unchanged and no block 0 left; Dragon Shrine left as is (its block 0 is a wall).
- Cerulean City fishing group set to FISHGROUP_LAKE, as in the hack.
- Playtest notes: the title screen has no extra Perfect Crystal options (menu grows with a save; clock reset is Down+B+Select). Saves persist in PyBoy; mednafen names save files by ROM MD5, so each rebuild looks like a new game (`filesys.fname_sav %f%x` avoids that).
- Wrap-up: notes updated, main-repo work checkpointed to `patches/crystal.diff`.
- Elm's lab showed floor out to infinity on the right and bottom. The map border is block $00, and the extractor's dummy slot 0 copied the first used block (floor). Slot 0 is now Crystal's block 0 (a wall). Re-extracted Elm's lab, Wise Trio's room and the four word rooms: blk files and the other collision entries are unchanged. Lab verified black outside (`lab_smoke.py`).
- Wrap-up: notes up to date, main-repo work checkpointed to `patches/crystal.diff`, mkdocs builds strict.
