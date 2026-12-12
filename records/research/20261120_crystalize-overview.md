# Crystalize pokegold

_Migrated from `ignore/claude/research/crystalize/index.md` on 2026-12-11._

Research into turning pokegold into a stripped-down Perfect Crystal that still runs on DMG (2026-11-20).

- [Content](20261120_crystalize-content.md): Crystal features and maps vs G/S, ranked by value vs cost
- [Memory budget](20261120_crystalize-memory-budget.md): measured RAM/VRAM/ROM budget and what Crystal's extra WRAM banks hold
- [Engine](20261120_crystalize-engine.md): DMG/CGB runtime model, engine divergence, per-feature DMG viability, audio
- [Map blocks on DMG](20261120_crystalize-map-blocks.md): how Crystal layouts reach gold tilesets (exact, gold, appended or extracted tilesets)
- [Conversion notes](20261120_crystalize-conversion.md): how the port was done, RAM placement, DMG reworks, what was removed, known gaps
- Scripts: `stats.py` (engine diff stats), `rom.py` and `diffsym.py` (map/sym analysis)

## Synthesis
- **Approach:** port Crystal features into pokegold. 93% of the shared engine is the same, and gold already handles DMG, SGB and CGB.
- **RAM is fine for core features.** Crystal's save data fits gold's padded layout, and most of Crystal's extra WRAM is mobile, CGB-only, or already handled by gold in SRAM or unions. Transient buffers (pic anim ~41 B, offline BT ~455 B) need union or SRAM homes.
- **VRAM is the blocker:**
  - Keep gold's 96-tile tilesets and redraw Crystal's new or changed maps on them (~40 changed .blk, plus new maps).
  - Animated pics: CGB-only, static on DMG.
  - Intro/title: keep gold's on DMG.
- **ROM:** ~940 KB free.
- **Cheap, high-value features:** Suicune/Eusine story, move tutor, Dragon Shrine, female player, phone rematches, Crystal music, Odd Egg, Celebi (with a new trigger).
- **Probably drop:** mobile, Battle Tower (or defer it), Crystal intro/title on DMG.
