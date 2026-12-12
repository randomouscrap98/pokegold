# Crystal content vs Gold/Silver

_Migrated from `ignore/claude/research/crystalize/content.md` on 2026-12-11._

Content-diff research agent, 2026-11-20. C = `ignore/pokecrystal` @ 9ce4c4e5, G = pokegold HEAD. Numbers were measured (cmp, comm, difflib, and PNG/bin parsing) unless marked as a guess.

## DMG constraints that affect everything
- **Tilesets use VRAM bank 1.** Crystal loads tiles $60–$BF of every tileset into VRAM1 (C `home/map.asm:1362-1373`), so Crystal tileset PNGs have 192 slots against G's ≤96. Crystal .blk and metatile files therefore can't be copied directly: new or changed maps must be redrawn on G's tilesets. This is the biggest hidden cost of the maps work.
  - Tilesets with changed metatiles: johto, johto_modern, cave, champions_room, game_corner, gate, ice_path, lab, lighthouse, mansion, mart, park, pokecenter, radio_tower, ruins_of_alph, tower, traditional_house, train_station.
  - New tilesets: battle_tower_inside/outside, pokecom_center, dark_cave, and 5 word-room tilesets.
- **Animated front pics** use VRAM1 (`engine/gfx/load_pics.asm:132-171`) plus WRAMX "Pic Animations" (~410 bytes). Crystal's front sheets have 5.2× the pixels of G's, about 600 KB raw. Effectively not portable.
- **Budget** (pokegold.map): WRAM0 has 39 bytes free and WRAMX 0; SRAM has 1071 bytes free; ROMX has about 920 KB free. Crystal adds +97 event flags (~13 bytes) and +69 engine flags (~9 bytes).

## Maps
- 21 new map constants. G's ECRUTEAK_TIN_TOWER_BACK_ENTRANCE doesn't exist in Crystal.
- New maps by group:
  - Battle Tower: 6 maps (~1.35k script lines).
  - Ruins: 4 item rooms and 4 word rooms.
  - DragonShrine (673), WiseTriosRoom (364), GoldenrodDeptStoreRoof (234), PokeSeersHouse (29).
  - Mobile rooms: 3, droppable.
- 40 shared maps have a changed .blk. 200 of 367 shared map .asm files changed (about 12k diff lines), and 48 maps have a different object count.
- Biggest script diffs: GoldenrodPokecenter1F 797 (mostly mobile), IlexForest 581, TinTower1F 559, Pokecenter2F 533, RadioTower2F 467, BurnedTower1F 363, DragonsDenB1F 337, KurtsHouse 261.

## Features ranked by value vs DMG cost
| # | Feature | Value | Cost | Notes |
|---|---|---|---|---|
| 1 | Suicune/Eusine, Clear Bell, Wise Trio, Tin Tower | very high | med | ~2k script lines (guess), 3 sprites, MYSTICALMAN class, 2 songs, WiseTriosRoom retile |
| 2 | Phone/rematch overhaul, +46 parties | high | med-high | engine/phone 2.0k→5.7k lines, data/phone 1k→8.3k; ~69 engine flags (RAM) |
| 3 | Move tutor | high | low | `move_tutor.asm` 103, MT01-03, base-stat tutor bits |
| 4 | Dragon Shrine + Dratini | high | low-med | 673-line map + `dratini.asm`, 1 retile |
| 5 | Female player | med-high | low-med | init_gender, player_gfx, kris gfx; ~21 files touch gender |
| 6 | Map changes, items, wild tables, dex text | med | med | retile changed .blk files |
| 7 | Buena's Password | med | med | ~1.2k lines, song, radio hook, BLUE_CARD |
| 8 | Odd Egg, Poké Seer, swarms, rooftop sale | low-med | low | Poké Seer caught-data fits in G's 2 spare struct bytes |
| 9 | Unown word walls/item rooms | low-med | med | 5 VRAM1 tilesets to retile |
| 10 | Celebi/GS Ball | med | low | needs a non-mobile trigger (`sGSBallFlag` is set only by mobile/VC) |
| 11 | Battle Tower (offline) | med | high | ~10k lines, WRAMX bank 3 + SRAM, 2 tilesets |
| 12 | Map name signs | low-med | low-med | no VBK/SVBK; needs free BG tiles (guess) |
| 13 | Animated front pics | med | infeasible | VRAM1 + ~600 KB raw gfx |
| 14 | Crystal intro/title | low | med | |
| 15 | Mobile (PokéCom, EZChat, news, trade/battle rooms) | low | drop | 42k lines |

## Data
- +1 trainer class (MYSTICALMAN) and +46 parties.
- 4 new items in unused slots (BLUE_CARD, CLEAR_BELL, GS_BALL, and EGG_TICKET, which is mobile only).
- 10 new songs, 3 of them mobile-only.
- 7 new overworld sprites: entei, raikou, suicune, kris, kris_bike, kurt_outside, standing_youngster.
- Dex entries: 251 files differ. Base stats: 247 files differ (tutor bits, pic dims).
