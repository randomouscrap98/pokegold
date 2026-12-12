# Engine and graphics DMG compatibility

_Migrated from `ignore/claude/research/crystalize/engine.md` on 2026-12-11._

Engine research agent, 2026-11-20. Measurement script: `stats.py`.

## How pokegold runs on DMG/SGB/CGB
- `hCGB`/`hSGB` are set at boot (`home/init.asm:16-26,148`).
- Palettes: the DMG `rBGP`/`rOBP*` values are the master copy, and `DmgToCgb*Pals` maps them to CGB only when `hCGB` is set (`home/palettes.asm:57,94`). Per-screen palettes come from `GetSGBLayout` → `LoadSGBLayout`, with CGB and SGB variants (41 callers).
- The header is `-cjsv` (dual-mode). Crystal's is `-Cjv`.
- **Crystal kept almost all of these DMG paths** (`sgb_layouts.asm` differs by 8 lines). What breaks DMG is CGB hardware that Crystal uses without checking first:
  - `rWBK`: 370 refs in 43 files (gold has 0).
  - `rVBK`: 104 refs in 22 files (gold has 28 refs in 12, all behind `hCGB` checks).
  - HDMA in `home/window.asm`, and WRAMX banks 2-7.

## Engine divergence
- After normalizing (comments, quote style), the shared engine differs by **6.7%** of gold's lines: battle 3.1%, overworld 4.0%, events 6.9%, menus 8.7%, home 7.8%, gfx 14%, movie 45%.
- Crystal-only engine files: 82 files (14.9k lines). Mobile is a further 42k lines.
- **Recommendation: port Crystal features into pokegold**, not the reverse. The reverse would mean removing bank switching from 43 files and squeezing ~24 KB of RAM back into 8 KB.

## Feature viability on DMG
| Feature | Verdict |
|---|---|
| Animated front pics | Easy if gated on `hCGB`: static pic on DMG, animated on GBC (the frames live in VRAM1 at the same tile offsets). Full DMG animation is hard: up to 88 unique frame tiles. |
| Female player | Easy (no CGB hardware) |
| Map name sign | Easy to moderate: swap HDMA for gold's copy, skip attrs on DMG |
| Crystal intro / Suicune title | Hard (66 `rWBK`; title assets total 476 tiles > 384). Keep gold's on DMG, or redesign. |
| Pokégear/phone, Buena radio | Easy |
| Battle transitions | Keep gold's (already DMG-safe) |
| Unown printer / walls | Printer trivial; walls moderate (glyphs into VRAM0) |
| Crystal tilesets | Keep gold's. 21 of 37 Crystal tilesets reference VRAM1 tiles. Kanto, house, facility and port metatiles are identical. |
| Battle Tower | Hard (RAM, mobile ties) |
| Celebi, Odd Egg, Kurt, move tutor | Easy |

## Audio
- The engine is shared (97 of 102 files byte-identical) and uses no CGB registers.
- Crystal-only: 10 songs (3 mobile) and 19 new sfx. Pure data, all DMG-safe.

## Discrepancy
- This agent estimated ~470 KB of free ROM. The [memory budget](20261120_crystalize-memory-budget.md) agent measured 941,852 B, counting the 28 unused banks. Trust the latter.
