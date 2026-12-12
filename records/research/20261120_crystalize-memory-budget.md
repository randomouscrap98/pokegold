# Memory budget for Crystal content on DMG

_Migrated from `ignore/claude/research/crystalize/memory-budget.md` on 2026-12-11._

Memory-budget research agent, 2026-11-20. Both repos were built with rgbds 1.0.1 in scratch copies, and the figures come from their `.map`/`.sym` files.

## pokegold free space
| Region | Free |
|---|---|
| WRAM0 | 39 B (`$c1d9-$c1ff`) |
| WRAMX1 | 0 B by the linker. 477 B of `ds` padding exists outside unions, 427 B of it inside save data (e.g. `ds 197` before `wEventFlags`, gold `ram/wram.asm:2521`) |
| HRAM | 37 B of unlabelled padding (`ram/hram.asm`) |
| SRAM (32 KB) | 1071 B: bank0 15, bank1 192, bank2 464, bank3 400 |
| ROM0 / ROMX | 234 B / **941,852 B** |
- WRAM0 "GBC Palettes" (256 B, `ram/wram.asm:134`) can be reclaimed only if CGB support is dropped.
- Crystal uses 486,918 B more ROMX than gold, mobile included, so Crystal's content plausibly fits in ROM.

## Crystal WRAMX banks
| Bank | Contents | DMG verdict |
|---|---|---|
| 1 | core state (4085 B) | same size as gold's |
| 2 | Pic Animations: `wTempTilemap` 360 + `wPokeAnimStruct` 41 | needed for animated pics |
| 3 | Battle Tower | ~455 B needed for offline BT; the rest is mobile |
| 4 | News | drop |
| 5 | CGB palettes (drop), LY overrides (gold already has these), Battle Anims 354 (gold has these in a WRAM0 union), Mobile 1098 (drop) | |
| 6 | Scratch: HDMA staging (drop), decompress buffers (gold uses SRAM `sScratch`) | |
| 7 | Window stack 4 KB | gold uses 2 KB in SRAM |
- About 18.6 KB of Crystal's 22.9 KB WRAMX use isn't needed on DMG.

## Persistent data
- **Crystal's save data is not larger than gold's padded layout:**
  - `wGameData` is 2938 B in Crystal vs ~2996 B in gold, like for like.
  - `NUM_EVENTS` is 800 in both.
  - Extra scene IDs and flags fill padding that gold reserves.
  - `wPlayerGender` is 1 B.
  - SRAM: `sCrystalData` 9 B + BT 18 B, which fits in gold bank 1's 192 B free.
- **Unverified:** Crystal's SRAM BT section aliases `s5_be45` (banks 4-7 alias 0-3 on a 32 KB cart). This needs an audit.

## How gold avoids extra banks
- Decompress scratch (1536 B) and the window stack (`$800`) are in SRAM bank 0 (`ram/sram.asm`).
- Battle/anim/LY buffers are in the WRAM0 "Overworld Map" union, and the map is reloaded after battle.
- The backup save is split across SRAM banks 0, 1 and 3.

## VRAM: the real blocker
- Overworld: gold's DMG layout already uses all 384 tiles. **17 of 36** Crystal tilesets use more than 96 tiles (bank 1), e.g. johto 63 extra, mart 83, lab 90, forest 94, ruins 96. They need trimming, or keep gold's tilesets.
- Overworld sprites: Crystal puts them in bank 1, but gold already fits them in bank 0, so this is solved.
- Animated pics: up to 98 tiles per pic (mean 58; frame tiles mean 22, max 49). Gold's battle `vTiles2` is full, so frames would have to be streamed into the base slots: about 3 vblanks on average, 7 at worst (estimate). `AnimateFrontpic` pushes the whole tilemap every tick and flips attribute bits, so a DMG version would update only the 7×7 region. Decompression needs ~2352 B against gold's 1536 B scratch.

## HDMA
- No ROM cost: gold already has the non-HDMA fallbacks (`CGBOnly_CopyTilemapAtOnce` → `WaitBGMap`; `Get1bpp`/`Get2bpp` at 8 tiles per frame).
- The cost is time: a full tilemap takes ~4 frames on DMG vs ~1, and a 128-tile font takes 16 frames vs ~4 chunks (from reading the code, not measured).

## Bottom line
- Core Crystal variables, flags, female player and BT save state fit.
- Transient: the pic anim struct (~41 B) and BT buffers (~455 B) need homes in unions, HRAM or SRAM.
- Real costs: trimming tilesets, and tile streaming for animated pics.
