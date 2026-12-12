# Map blocks on DMG

_Migrated from `ignore/claude/research/crystalize/maps.md` on 2026-12-11._

How Crystal's map layouts (`.blk`) were brought onto gold's tilesets (redone 2026-11-20, session 3).

## The problem
Crystal tilesets use VRAM bank 1 (tiles `$80-$DF`), which DMG lacks, and they renumber many metatiles. A Crystal `.blk` therefore can't be copied as is unless it's byte-identical to gold's and uses the same tileset.

## First attempt (broken)
`tools/port/blk.py` matched each Crystal metatile to a gold metatile with identical pixels and collision. It had an off-by-one: `data/tilesets.asm` starts with `Tileset0` while `const_def 1` starts at `TILESET_JOHTO`, so every tileset resolved to the previous entry. Johto worked by luck (`Tileset0` = Johto). The 50 translated maps were matched against the wrong graphics, and the review renders were nonsense. Also, `parse_maps` registered only the last label of a shared `.blk`.

## Current approach
After fixing both bugs:
- **198 maps** are byte-identical to Crystal on the same tileset and are copied directly.
- **Exact translations** (every metatile has a pixel+collision-identical gold metatile): Cianwood, Ecruteak, Violet, Olivine, Routes 17/26/27/36/40/43, Union Cave, Slowpoke Well, Mt. Mortar, Silver Cave, Burned Tower, Ruins chambers and item rooms, Cerulean Cave (the hack's maps).
- **Gold layout kept** where Crystal only retiled the map: Ecruteak City (the user preferred gold's Burned Tower exterior), Ice Path 1F/B1F/B3F (events identical except one hidden item), Lance's room (Crystal shifted the room down a row; gold's coordinates and movements are restored in `maps/LancesRoom.asm`), Celadon Mansion roof (the fisher moved to (6,5)), Pokecenter2F.
- **Gold block instead of an approximation** in a few cosmetic spots: National Park, Celadon Dept Store 1F/6F (except the top-left flowerbox), Radio Tower 5F, Goldenrod Game Corner.
- **Approximated** (closest gold metatile with the same collision): the Dragon Shrine door in Dragon's Den B1F, the cut tree by Goldenrod Gym, the 6F→roof stairs and the top-left flowerbox at block (0,1) in `DeptStore1F.blk`/`DeptStore6F.blk`.
- **Crystal metatiles appended to gold tilesets** (missing tiles go into unreferenced tile slots):
  - Ruins `$40-$46` (Crystal `$2e,$30,$08,$31,$32,$34,$35`): chamber hidden wall closed/open, item room pieces. The chamber `changeblock`s use `$40`/`$41`.
  - Tower `$40` (Crystal `$25`, the Burned Tower hole). `changeblock 10, 8, $40`.
  - Cave/Dark Cave `$40` (Crystal `$30`). Both tilesets share metatiles, and the needed tiles already existed in both PNGs.
- **New tilesets extracted from Crystal** (only the tiles the map uses, ≤96): Dragon Shrine, Goldenrod Dept. Store roof, Wise Trio's room, Radio Tower 2F (Buena's booth), the four Unown word rooms, and Elm's lab (Crystal added Elm's computer, block `$21`, which the email scene faces; gold's lab tileset had no room for its 14 tiles). These are exact Crystal visuals. The roof and Radio Tower 2F keep Crystal's metatile numbering, so Crystal `changeblock` ids stay valid.
- **Block 0 is impassable**: `GetCoordTileCollision` (`home/map.asm`) returns collision `$ff` for block id 0, so a map must never use block 0 for walkable ground. `crystal_ts.py extract` numbers blocks from 1; slot 0 is Crystal's block 0 (a wall), because maps draw block $00 outside their bounds (border block). Tilesets extracted before this fix were shifted by +1.

## Tools (in `tools/port/`)
- `blk.py`: tileset resolution, metatile signatures, the original translator.
- `merge_blk.py`: per-block merge (exact → gold block if same collision → approximate), with `--gold`, `--gold-approx`, `--force-approx`, `--skip` and 3-panel `--review` renders.
- `crystal_ts.py`: `extract` builds a new tileset from a map's Crystal metatiles; `append` adds Crystal metatiles to a gold tileset.
- `metasheet.py`: renders a tileset's metatiles with ids and collision.
- `event_check.py`: flags objects and warps standing on blocking collision.
- `review_maps.py`: writes `ignore/map_review/<Map>.png` (gold | Crystal | final) for every map that differs from gold master, plus `index.txt`.

The commands used are in [history](../history.md) (session 3). Gold master's maps are extracted with `git archive master maps data/maps data/tilesets gfx/tilesets gfx/tilesets.asm constants data/tilesets.asm`.
