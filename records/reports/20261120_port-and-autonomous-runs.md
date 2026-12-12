# Port and autonomous runs

_Migrated from `ignore/claude/history.md` on 2026-12-11._

Phases 1-7 of the port: the Crystal swap, engine fixes, data conversion, maps and smoke tests.

## Autonomous run (06:02)

- Phase 1: created branch `crystal` and fast-forwarded it to upstream pret/pokegold (`2bbfba60`). `make compare` OK for all four ROMs.
- Smoke test added: [tools](../research/20261120_conversion-tools.md) (PyBoy boot in DMG and CGB). Baseline screenshots in `ignore/smoke/baseline/`.
- Phase 2: the Makefile builds only `pokegold.gbc` and `pokegold_debug.gbc`. Silver/VC targets were removed from `roms`, `roms.sha1` was trimmed, and the silver sources are left in place.
- **Main-repo commits were blocked** by the auto-mode classifier. Work stays uncommitted on `crystal` and is checkpointed as `patches/crystal.diff` via `tools/checkpoint.sh` (question 1 in the plan).
- Phase 3: Perfect Crystal engine changes ported. Where pokecrystal's `docs/bugs_and_glitches.md` has a cleaner version of a hack fix, that version was used.
  - Changes: no badge stat/type boosts; no 25% AI failure (sleep, poison, paralyze, stat-down); Thick Club/Light Ball/Metal Powder capped at 999; Belly Drum; PP Up Struggle check; Magikarp lengths and the Lake of Rage check; AI Full Heal cures Nightmare; AI Mean Look.
  - More: both HP bar fixes; slot payout sfx; Rocket music for Executives and Scientists; 5-digit exp text; stone compatibility buffer; Daisy's grooming; DefenseDownHit's duplicate effectchance removed.
  - Balls: BRN/PSN/PAR catch bonus, held catch-chance item, Moon/Love/Fast Ball, Transformed mon no longer caught as Ditto. Dragon Fang/Scale swap.
  - Hold B to run; reusable TMs (quantity hidden); clock reset without a password (Down+B+Select at the title).
- Phase 4: Makefile options `EASY_ENCOUNTERS` (default 1) and `RED_LV100` (default 0) become `-D` flags. `build_options.stamp` is rewritten only when the options change; a rebuild on change was verified.
- Phase 5 data (converters in `tools/port/`):
  - Crystal evos/attacks and egg moves, plus the hack's stone evolutions and Lugia/Ho-Oh moves; Mew catch rate 3, Ditto Metal Powder.
  - Swapped in Crystal's trainer constants and data (MYSTICALMAN class, rematch parties) with the hack's parties. Gold map references renamed (CHRIS→TULLY, BENNY, STAN). Red's party and DVs are behind `RED_LV100`.
  - Hack wild tables with `EASY_ENCOUNTERS` variants: every non-legendary mon reaches ≥5% somewhere, checked with `best_rates.py`. Cerulean Cave wild blocks saved for phase 7. Crystal headbutt tree sets.
  - Hack marts and prices; Crystal NPC trades with the hack's nicknames; Crystal key items; all Crystal music and sfx; Crystal dex text.
- Phase 6: move tutor engine; female player (Kris) end to end, checked with `tools/smoke_play.py`; all 7 Crystal overworld sprites.
- Phase 7 (big swap; builds and boots):
  - Crystal script command set and movement (`skyfall_top`).
  - Crystal maps, scripts and events, with Battle Tower and mobile maps removed. Route 40 gate's north exit is closed. Gold's Pokecenter2F and GoldenrodPokecenter1F scripts are kept, since Crystal's are mobile.
  - Crystal event and engine flags. New save vars (scene IDs, rematch fight counts, phone/swarm/Buena/Celebi vars) fill gold's `ds 197` padding.
  - Crystal phone and rematch system (all callers), Crystal swarms (Dunsparce, Yanma, fishing), radio with Buena's Password, pokegear, rooftop sale mart, std scripts and std text.
  - Crystal specials, minus mobile; mobile-only specials are stubs. Ported: unown walls, search_owned, Poké Seer, Dratini, Buena, caught data (mon struct bytes renamed), Odd Egg (rewritten without mobile code), Celebi event and sprite anims.
  - Celebi/Suicune battle types. Roaming Suicune removed (Crystal roammon).
  - Map blocks: `blk.py` translates Crystal blocks onto gold tilesets, exactly or approximately. Gold blocks are kept for dark-cave maps and Burned Tower. Word rooms use the Ruins tileset.
  - `tools/map_tour.py`: warps to all 380 maps, and all load.
- Hack map content ported:
  - Gym leader rematches in all 16 gyms (`tools/port/gym_rematch.py`).
  - Text edits for no badge boosts, reusable TMs and stone evolutions (`tools/port/text_hunks.py`).
  - GS Ball receptionist in gold's Goldenrod Pokécenter, gated on Mt. Silver being open.
  - The Hall of Fame unlocks all decorations; beating Red gives the Gold Trophy and his dolls; no Up-Grade at Silph Co.
  - Restored Cerulean Cave: 3 maps, Mewtwo, wild data, landmark, entrance guard.
- Crystal caught data is set everywhere Crystal sets it (catch, gifts, eggs, NPC trades), so the Poké Seer works.
- `<PLAY_G>` charmap added. `check.sh` now reports build warnings.
- `tools/story_smoke.py`: scripted walk downstairs. Mom's Crystal Pokégear scene plays correctly.
- Map name signs reworked for DMG: frame plus only the name's unique letters in vTiles2 $60-$7F, copied to the window map with STAT-safe writes. Verified on Cherrygrove, Violet, Ecruteak and Route 42.
- Burned Tower 1F: gold layout plus a hole at Crystal's (10,9). B1F, Mount Mortar and Silver Cave Room 1 use collision-preserving translations of Crystal's layouts, so Crystal's events line up (gold layouts put items and warps inside walls).
- The debug ROM builds.
- Elm's lab plays through to a starter (`tools/lab_smoke.py`). Fixed a garbage metatile in Elm's lab: `blk.py` no longer maps to gold metatiles that use font tiles.

## Continue run (10:02)

- Battle playtest: from Elm's lab, `tools/battle_smoke.py` walks to Route 29 grass (BFS over the collision grid, `tools/path.py`) and starts a wild battle. The Crystal Pidgey pic, player backpics, HUD and move menu all display correctly.
- Phone checked: Elm's number is registered after the lab. Wild battles also work on Route 30.
- Unown word walls on DMG: the words are drawn with the 8x8 Pokédex Unown font, one glyph per letter loaded into vTiles2 $60+ (Crystal used glyphs from the word-room tilesets). Not verified in the emulator, because the walls are behind the solved puzzles.
