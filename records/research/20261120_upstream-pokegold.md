# Upstream pokegold changes

_Migrated from `ignore/claude/research/upstream-pokegold.md` on 2026-12-11._

- The fork (randomouscrap98/pokegold) sits at `b8ed9517` (2025-09-06) with no commits of its own. As of 2026-11-20, upstream pret/pokegold is 53 commits ahead (189 files, about 3.3k lines each way).
- Remote `upstream` added in the main repo (2026-11-20).
- Main changes: RGBDS 1.0.x required (local rgbasm is v1.0.1), hardware.inc 6.0, lzcomp replaced with lzcompress, label renames (vBGMap→vTilemap/vAttrmap, WaitTop→FinishBGMapTransfer, ApplyFlipToCoord), `connection` macro rework, `tileframe` tileset-anim macro, more assertions (object_event count, callbacks), and constants and comments added. Nothing changes gameplay.
- Merging is low-risk if done before starting the port.
