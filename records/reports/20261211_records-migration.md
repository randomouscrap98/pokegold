# Records migration

Date: 2026-12-11
Type: completed deliverable (repository/documentation migration)

Migrated the legacy AI notes tree at `ignore/claude/` into the records layout. The source
tree was only read: it was not deleted or modified. The old tree mixed a chronological log,
a pending-work plan, research pages, scratch tools and a code-diff backup. The new layout
keeps the documents, dates them, rewrites their links and gives the tools a local home
outside the committed records.

## Result

```
records/
  .gitignore              # ignores private/
  history.md              # dated index of every report, research page and discussion
  todo.md                 # current open work + working rules + decisions
  reports/                # 5 reports (4 migrated session reports + this migration)
  research/               # 10 dated research pages
  discussions/            # 1 deferred idea
  private/                # local only, not committed
    tools/                # copy of ignore/claude/tools/
    research/             # research helper scripts from ignore/claude/research/
    patches/crystal.diff  # backup of the old main-repo checkpoint
```

## Mapping

| Old location | New location |
|---|---|
| `ignore/claude/history.md` | split by session into four [reports](.); new [history](../history.md) index |
| `ignore/claude/plan.md` | [todo.md](../todo.md), pruned against the history; deferred Suicune title split out |
| `ignore/claude/index.md` | dropped (its links are covered by [history](../history.md) and [todo](../todo.md)) |
| `ignore/claude/research/index.md` | dropped (its links are covered by the [history](../history.md) index) |
| `ignore/claude/research/perfect-crystal.md` | [20261120_perfect-crystal-source.md](../research/20261120_perfect-crystal-source.md) |
| `ignore/claude/research/upstream-pokegold.md` | [20261120_upstream-pokegold.md](../research/20261120_upstream-pokegold.md) |
| `ignore/claude/research/wild-data.md` | [20261120_wild-data.md](../research/20261120_wild-data.md) |
| `ignore/claude/research/crystalize/index.md` | [20261120_crystalize-overview.md](../research/20261120_crystalize-overview.md) |
| `ignore/claude/research/crystalize/content.md` | [20261120_crystalize-content.md](../research/20261120_crystalize-content.md) |
| `ignore/claude/research/crystalize/memory-budget.md` | [20261120_crystalize-memory-budget.md](../research/20261120_crystalize-memory-budget.md) |
| `ignore/claude/research/crystalize/engine.md` | [20261120_crystalize-engine.md](../research/20261120_crystalize-engine.md) |
| `ignore/claude/research/crystalize/maps.md` | [20261120_crystalize-map-blocks.md](../research/20261120_crystalize-map-blocks.md) |
| `ignore/claude/research/crystalize/conversion.md` | [20261120_crystalize-conversion.md](../research/20261120_crystalize-conversion.md) |
| `ignore/claude/tools/index.md` | [20261120_conversion-tools.md](../research/20261120_conversion-tools.md) |
| `ignore/claude/research/rare_grass.py`, `crystalize/{stats,rom,diffsym}.py` | `records/private/research/` (local only) |
| `ignore/claude/tools/` | `records/private/tools/` (local only) |
| `ignore/claude/patches/crystal.diff` | `records/private/patches/crystal.diff` (local only) |
| `ignore/claude/.gitignore` (`site/`) | replaced by [records/.gitignore](../.gitignore) (`private/`) |

### Reports

- [Discovery and scope](20261120_discovery-and-scope.md) — first session and session 2.
- [Port and autonomous runs](20261120_port-and-autonomous-runs.md) — phases 1-7 and both
  2026-11-20 runs.
- [Map rework](20261120_map-rework.md) — session 3.
- [Playtest fixes](20261123_playtest-fixes.md) — 2026-11-23 work.
- This migration report.

### Research and discussion

- [Perfect Crystal source analysis](../research/20261120_perfect-crystal-source.md)
- [Upstream pokegold changes](../research/20261120_upstream-pokegold.md)
- [Wild encounter data](../research/20261120_wild-data.md)
- [Crystalize overview](../research/20261120_crystalize-overview.md)
- [Crystalize content](../research/20261120_crystalize-content.md)
- [Crystalize memory budget](../research/20261120_crystalize-memory-budget.md)
- [Crystalize engine](../research/20261120_crystalize-engine.md)
- [Crystalize map blocks](../research/20261120_crystalize-map-blocks.md)
- [Crystalize conversion notes](../research/20261120_crystalize-conversion.md)
- [Conversion and test tools](../research/20261120_conversion-tools.md)
- [Suicune title](../discussions/20261120_suicune-title.md) (deferred)

## Content decisions

- The old history was kept in full but split by session into reports. Its detailed bullets
  were not compressed into a new summary, so the original work log remains readable.
- The plan was rebuilt as `todo.md` rather than copied. Completed phase-order items are
  covered by the port and map reports; open playtest items, tooling gaps, working rules,
  build-flag decisions, presentation decisions and unscheduled ideas were kept.
- The Suicune title work was a measured idea that was explicitly deferred, so it became a
  discussion document. The TODO keeps a short pointer.
- The old `index.md` only linked to plan/history/research/tools; its content is now covered
  by the history index and TODO, so it was dropped.
- Research documents are date-prefixed (`20261120_`) to match the records layout. Their
  internal links were rewritten to the new filenames.
- The tools page became a research document because it is factual reference for the
  conversion. The scripts themselves are not records: a local copy lives in
  `records/private/`, and the originals remain under `ignore/claude/tools/`. Committed
  records refer to scripts by name, not by links into `private/`.
- The old plan's note that the map rework was uncommitted is stale. The main repo's
  `crystal` branch is at `9214a7f4` with no working-tree changes.

## Removing the source tree

`ignore/claude/` can be removed after the records are committed. Everything it contained is
accounted for:

- Every document is migrated above; the two link-index files are covered by the history.
- Every tool and research helper script has a local copy under `records/private/`.
- The old code-diff backup is copied to `records/private/patches/crystal.diff`.
- The old notes repository's git history is not part of the committed records, but a complete
  bundle (71 commits, all refs) is at
  `records/private/migration/legacy-claude.bundle`. It verifies with `git bundle verify`.

`records/private/` is gitignored. If the bundle or tools should survive this machine, back
that directory up separately; otherwise they remain local only.

## Cleanup and verification

- `ignore/claude/` was only read. Its working tree was clean before and after the
  migration, and its own git history and `site/` output are untouched.
- Every old Markdown document has a destination above; all relative links in committed
  records were checked and resolve.
- No machine-specific paths or usernames were added to committed records. Helper scripts
  that contain local absolute paths were kept in `private/`.
- No application code, tests, build files or generated game data were changed.
