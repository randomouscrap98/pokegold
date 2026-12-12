# Suicune title screen

_Deferred 2026-11-20; migrated from `ignore/claude/plan.md` and history on 2026-12-11._

## Proposal

Replace gold's Ho-Oh/Lugia OBJ sprite (`engine/movie/title.asm`,
`SPRITE_ANIM_OBJ_GS_INTRO_HO_OH_LUGIA`, `data/sprite_anims/oam.asm`) with Suicune.

## Measurements

- 17-23 8x16 objects per frame (Ho-Oh is 19).
- All 4 frames, deduplicated, take 154 tiles against 128 in vTiles0, plus probably about 60
  free in vTiles1 (unverified).
- Logo choice is open.

## Decision

Leave the title screen as Gold for now (2026-11-20, session 3). The idea stays under
[Ideas in the TODO](../todo.md#ideas-not-scheduled).
