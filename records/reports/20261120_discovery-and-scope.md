# Discovery and scope

_Migrated from `ignore/claude/history.md` on 2026-12-11._

Provenance, source analysis, version identification and the initial scope decisions.

## First session

- First session. Set up the notes repo.
- Confirmed the Perfect Crystal IPS = the patched ROM, and that the source repo is Superegz/Pokemon-Perfect-Crystal based on pokecrystal `146d12d6e` (2016-10-29). See [Perfect Crystal analysis](../research/20261120_perfect-crystal-source.md).
- Checked how far the fork is behind upstream pokegold: [upstream pokegold](../research/20261120_upstream-pokegold.md).
- Identified the ROM as the "Original Version" (RHDN #3840). The user wants rare encounters raised.
- Measured vanilla G/S grass 1%-only mons: Chansey, Marill, Dunsparce, Yanma, Snubbull (Dunsparce/Yanma/Snubbull also swarm). Grass slot odds are fixed at 30/30/20/10/5/4/1.
- The user wants Makefile flags for encounter difficulty and Red's level. Proposal recorded in [todo](../todo.md).
- Flag decisions: "original" = the hack's rates; easy covers vanilla 1% mons too; defaults easy/normal Red; Red normal = original G/S levels.
- Decided: stamp file for build flags. Discussed replacing G/S wild tables with the hack's Crystal-based tables: [wild data](../research/20261120_wild-data.md).
- Decided: build-flag rebuilds use a stamp file. Goal expanded to "crystalize" pokegold. Ran 3 research agents (content, memory, engine): [crystalize](../research/20261120_crystalize-overview.md). Conclusion: port into pokegold; VRAM, not RAM, is the blocker.
- Scope: drop Battle Tower, Crystal intro and mobile. Suicune title idea measured (1–2 run frames fit).
- Suicune title: reuse the Ho-Oh/Lugia sprite slot; 4 deduplicated frames = 154 tiles (measured).
- Wrap-up: plan reorganized into next steps and decided work. Note: the main repo got an `upstream` remote (pret/pokegold) added and fetched. Scratch clones in `ignore/` (`pokecrystal` with branch `ppc`, `ppc-diff`) are reproducible from [Perfect Crystal analysis](../research/20261120_perfect-crystal-source.md).

## Session 2

- Answered the open questions. Extras in: Buena's Password, Unown rooms, map name signs, Poké Seer, rooftop sale. Front pics are static everywhere. Silver target dropped: content becomes Crystal, so versions don't matter.
- Autonomous work goes on a local `crystal` branch in the main repo (commits allowed, no push). The smoke test is a headless PyBoy boot. Don't stop for checkpoints: work around open decisions and list them in the plan.
- Phase order written to the [todo](../todo.md). Scheduled durable one-shot cron jobs: main run at 06:02 and a "continue" run at 10:02 (both 2026-11-20 local time).
