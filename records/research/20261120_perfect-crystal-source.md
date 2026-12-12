# Perfect Crystal source analysis

_Migrated from `ignore/claude/research/perfect-crystal.md` on 2026-12-11._

## Provenance
- Source: `ignore/Pokemon-Perfect-Crystal` = https://github.com/Superegz/Pokemon-Perfect-Crystal (Superegz, 49 commits, 2019-02 to 2020-10; the first real commit `ee6828e` "Game" is one big dump with no pokecrystal history).
- romhacking.net page: https://www.romhacking.net/reviews/4080/ (the user's recollection)
- `Pokemon Perfect Crystal.ips` applied to the Crystal v1.1 ROM (md5 301899b8...) produces exactly `ignore/...(perfecthack).gbc` (md5 50844b5d...). Verified with a small Python IPS applier.
- **Base: pokecrystal `146d12d6e` (2016-10-29).** Found by searching for the pokecrystal commit with the smallest `*.asm` diff against `ee6828e`. A pokecrystal clone that includes the hack as branch `ppc` lives in `ignore/pokecrystal`.
- Full diff: `git -C ignore/pokecrystal diff --no-renames -w 146d12d6e ppc -- '*.asm'` (saved to `ignore/ppc-diff/full.diff`). It touches about 218 files, many of them only by a mode change. Ignore the stray `*1.asm` copies (player_movement1, mon_icons1, sprite_constants1, pokemon_data_constants1): nothing includes them.
- The source is for old rgbds/python2 and will not build with modern tools. Treat it only as a reference for porting.

## Versions
- The ROM in `ignore/` is the **"Original Version"** (romhacking.net hack #3840, final patch 05.04.2019). Its header checksum is `c448`, which matches the README, and the repo's IPS reproduces it exactly.
- The README title history goes "Perfect Crystal" → "Original Hard Version" → "Original Version" (renamed 2020-10). That suggests a planned or removed non-original edition, but SuperEgz's RHDN profile (archived) lists only this one.
- A third-party "Pokemon Perfect Crystal (2020 Update)" exists on NeoROMhacking (https://neoromhacking.net/hackpage.php?id=4935). Per a search summary, it raises the added non-legendary mons from 1% to at least 5% and gives Red his original levels (81, 73, 75, 77, 77, 77). Not examined.
- Rare encounters in G/S: grass slot odds are fixed per slot (30/30/20/10/5/4/1%, `data/wild/probabilities.asm`). "1%" means the mon sits in slot 7. To raise a mon's odds, move it to an earlier slot or repeat it across slots.

## Change catalog
### Engine/battle (shared with G/S, so they port fairly directly)
- Badge stat boosts and badge type boosts removed (`BadgeStatBoosts`, `DoBadgeTypeBoosts`).
- AI's extra 25% fail chance removed from sleep, poison, paralyze, and stat-down moves.
- Stats capped at 999 after Metal Powder and species item boosts (Light Ball / Thick Club bug).
- Belly Drum fix (attack is no longer raised when HP is too low).
- AI Mean Look reads the wrong substatus (fixed); AI Full Heal now clears Nightmare.
- PP Up "no usable moves" bug fixed (`and $3f`).
- LoadEnemyMon Magikarp length fix; CalcMagikarpLength fix.
- Ball fixes: Park/Level/Moon (MOON_STONE), Love, Fast; the Transform check for Ditto.
- HP bar animation bugs; experience text shows 5 digits; slot machine payout bug; OlderHaircutBrother odds.
- DefenseDownHit effectchance commented out (purpose unclear).
- Battle music: Executives and Scientists use the Rocket theme.
- Running: hold B to run (`DoPlayerMovement .RunCheck`).
- Reusable TMs: the TM item attribute and `engine/tmhm2.asm`; text about single use removed.
- Clock reset: Down+B+Select with no password.
- Party menu evo-stone compatibility uses `$10` (bug fix).

### Data
- Evolutions: trade evolutions use stones (see `3840readme.txt`). Ditto and Mew base data tweaked.
- Wild: Johto and Kanto grass, water, and fishing tables changed so all 251 are catchable.
- Trainers: levels raised to match HGSS; Red at level 100; gym leader rematch parties (`loadtrainer X, 1`).
- Marts: evolution stones, Elixers/Ethers, held items, and TMs added. Item prices changed in `item_attributes.asm`.
- NPC trades changed (Dodrio and Aerodactyl trades added; some commented out).
- Graphics: Japanese Jynx and Japanese trainer sprites (Beauty, Fisher, Medium, Swimmer F, Sage).

### Maps/scripts
- All 16 gyms: talk to the leader again for a rematch.
- Cerulean Cave restored (3 new maps and .blk files, a landmark, Mewtwo). Cerulean City and Route 4 .blk edited (the Route 4 ledge extended over water).
- Hall of Fame: unlocks all decorations. Silver Cave Room 3: Red win gives the Gold Trophy.
- GS Ball / Celebi: the mobile check is replaced with `EVENT_OPENED_MT_SILVER`. This is **Crystal-only**; G/S has no GS_BALL item or script.
- Legendary birds and Mew are 1% wild encounters in particular spots. Ho-Oh and Lugia know their signature moves.
- SilphCo1F, Celadon/Goldenrod department stores, Saffron Pokémon Center, Route 8, Vermilion City: assorted edits, not yet reviewed.

## Porting notes for G/S
- G/S (pokegold) is dual-mode (DMG+CGB), which is why it runs on a Pocket. Crystal is CGB-only. New graphics and maps must still look right on DMG.
- Gold and Silver have separate wild tables (version exclusives) and trainer rosters that differ from Crystal's, so data has to be rebalanced, not copied.
- Crystal-only content that would need new work or dropping: GS Ball, Battle Tower, the Crystal-specific move tutor, etc.
- Most engine fixes also appear in pokegold's `docs/bugs_and_glitches.md`, which gives modern equivalents.
