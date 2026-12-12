# Conversion notes

_Migrated from `ignore/claude/research/crystalize/conversion.md` on 2026-12-11._

What the autonomous run of 2026-11-20 built on branch `crystal`, and where it differs from Crystal. The step-by-step log is in [history](../history.md); the tools are listed in [tools](20261120_conversion-tools.md).

## Approach
- **Data:** Crystal data was copied wholesale wherever the format matches gold: evos/attacks, egg moves, trainers, dex text, items, music/sfx, maps, scripts, phone, radio, std scripts and text.
- **Hack changes:** the Perfect Crystal changes were then reapplied, by converter scripts (2016 syntax → modern) or by hand.
- **Engine:** gold's engine is kept, and Crystal engine features are ported into it.
- **Bug fixes:** where pokecrystal's `docs/bugs_and_glitches.md` has a cleaner version of a hack fix, that version was used.

## RAM
- New saved variables (Crystal scene IDs, rematch fight counts, phone/swarm/Buena/Celebi/Kenji/Kurt vars) are a "Crystal additions" block carved from gold's `ds 197` padding before `wEventFlags` (`ram/wram.asm`).
- `wPlayerGender` uses a spare byte after `wDST`.
- Caught data uses the two mon-struct bytes gold left unused (`macros/ram.asm`). The trademon struct gained a `CaughtData` byte.
- WRAM0 has the map sign vars (`wPrevLandmark`, `wCurLandmark`, `wLandmarkSignTimer`, `wMapNameSignLetters`).
- The Poké Seer buffers are a new NEXTU in the mon-buffer/mart union.

## DMG reworks (where Crystal relied on CGB hardware)
- **Map name signs** (`engine/events/map_name_sign.asm`): Crystal draws the name with a font in vTiles1, but gold uses that for NPC sprites on DMG. Instead, the frame and the name's unique letters go into vTiles2 $60-$7F, which text boxes reload anyway. The rows are written to the window map with STAT-safe writes instead of HDMA.
- **Map blocks:** Crystal tilesets use VRAM bank 1. See [Map blocks on DMG](20261120_crystalize-map-blocks.md). Gold's Pokecenter2F and Goldenrod Pokécenter maps and scripts are kept.
- **Female player:** Kris's front pic, backpic and card are copied into the CGB palette slots Crystal uses. The gender menu has no light-blue screen.
- **Odd Egg:** rewritten to copy the egg straight into the party. Crystal used mobile code.

## Removed or stubbed
- Battle Tower maps are gone. The Route 40 gate's north exit leads nowhere.
- Mobile maps are gone. Mobile-only specials are stubs (`engine/events/crystal_stubs.asm`).
- Roaming Suicune is removed (Crystal roammons).
- Gold's Snubbull/Marill swarms are replaced by Crystal's swarms.
- Silver and VC build targets are dropped (sources left in place).

## Known gaps
- Unown word walls: whether `DisplayUnownWords` shows its font correctly on DMG has not been checked.
- The word rooms are on the Ruins tileset, so the word walls themselves are not drawn.
- On CGB, the map sign window has no attribute data.
- Playtests so far: intro, Mom, Elm's lab (starter), all maps loading, map signs. Battles and phone calls have not been playtested in the emulator yet.
