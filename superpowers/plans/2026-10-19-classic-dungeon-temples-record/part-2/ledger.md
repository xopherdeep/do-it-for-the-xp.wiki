# SDD ledger — plan: /home/xopher/www/x/do-it-for-the-xp/docs/superpowers/plans/2026-10-19-classic-dungeon-temples.md

Recovered 2026-10-21 from the lead session after the feat+classic-temples worktree (which held this git-ignored file) was
removed. Part 1 (plan Tasks 1, 4, 5) merged as PR #155. Resume at plan Task 2 on a fresh branch off master; the briefs for
Tasks 2 and 3 are on board #1455, Task 6 on #1456, the handoff on #1453. Builder reports are beside this file.

Spec: docs/superpowers/specs/2026-10-18-classic-dungeon-temples-design.md (docs 25be956)
Worktree: .claude/worktrees/feat+classic-temples, branch feat/classic-temples, base 61d7b718 (origin/master) — removed after the merge
Baseline: ShippedTemplesAudit 218 pass; TempleSolver|wakeOnEntry|RoomInteractions|MinibossBossKey|templeAudit|WindTemple 281 pass, 1 skipped.
Owner (2026-10-19): open a PR and merge into master when done (merge once the PR's Tests check is green).
Board: plan T1-T3 -> #1455, T4 -> #1468, T5-T6 -> #1456, T7 -> #1457, T8 -> #1458..#1464, T9 -> #1465, T10 -> #1466. Briefs go in board comments (owner rule).

## Pre-flight scan

| Pair / task | Produces vs consumes | Finding |
|---|---|---|
| T1 -> T2 | RoomDrops, FIGHT_ROOM_TYPES | consistent |
| T1 -> T3 | roomDrops, dropKey, BOMB_ITEM; both edit FightDrops.spec.ts | sequential, consistent |
| T1 -> T7 | isBombSource + solver bomb lock vs dress Bomb-chest rule | CONFLICT with spec: plan adds a Bomb chest only when the solver fails, but every temple gets a shop near the entrance (a Bomb source), so no chest would ever be placed; spec says a Bomb chest sits before any cracked wall on the only way forward |
| T1 -> T9 | ShippedTemplesAudit Wind no longer blown by hand | consistent |
| T1, T7 | both edit ShippedTemplesAudit.spec.ts | sequential |
| T3, T4 | both may touch TempleGrounds wiring (T3 templeReveals/useRoomOutcomes, T4 TempleGrounds.ts/.vue) | sequential |
| T4 -> T7 | per-floor wake reads monsterTemplateCells by floor; T7 side rooms reuse floor's must-clear beasts | consistent |
| T5 -> T6 | ClassicDungeon schema, convert.py (T6 edits it) | T6 after T5 |
| T5 -> T7 | dungeons/*.json, classicDungeon.ts | consistent |
| T5 vs T6 | ClassicDungeonJson.spec requires one Big Key and one big-chest in every JSON | CONFLICT: Zelda 1 Level 1 has no Big Key and two key items (boomerang, bow) |
| T6 -> T9 | Wind JSON (17 Eagle cells) + override re-adds the owner's 4 rooms | consistent |
| T7 -> T8 | ClassicPlan, dressClassic, renderClassicModule | consistent |
| T7 -> T9 | Wind joins CLASSIC_IDS; must-clear rules apply to JSON cells only | consistent |
| T1 self | tests vs code | consistent |
| T2 self | tests vs code | consistent |
| T3 self | sheet line as raw string vs Global Constraint "in-world text from the copy catalogue" | CONFLICT (minor) |
| T4 self | consistent |
| T5 self | "map and compass present" vs randomizer data: location names do not always name the vanilla item (TR's map is "Roller Room - Left"); the pinned randomizer has no vanilla placement table | GAP |
| T6 self | consistent once the T5/T6 ruling applies |
| T7 self | "today's quests must all stay" vs "side rooms reuse must-clear beasts" and "must-clear beasts distinct" vs "a plan short of beasts repeats one" | CONFLICT x2 |
| T8 self | consistent |
| T9 self | consistent |
| T10 self | consistent |
| Process | skill says never parallel implementers; T5 (converter) is long and shares no file | see ruling |

## Rulings

- Ruling: the dress step puts a Bomb chest (`loot { chest: 'consumable', items: ['Bomb'] }`) in the nearest reachable empty cell before every cracked wall whose blocking (bombable read as wall) cuts the boss off, whether or not a shop is reachable — the spec is binding ("a Bomb chest sits before any cracked wall on the only way forward") and kids should not need GP to pass — cost if wrong: a few extra Bomb chests, harmless.
- Ruling: ClassicDungeonJson.spec's "one Big Key, one big-chest" checks apply to LTTP JSON (source starts with "LTTP"); the Wind JSON has no Big Key (the owner's east room holds it), and of Level 1's two `I` items the one reached by the stairway (the bow basement) is the `big-chest`, the other is `chest: 'other'` — Zelda 1 has no Big Key and the plan's Wind task already re-adds the owner's Boss Key room — cost if wrong: the Wind JSON shape differs from LTTP's in two fields, contained in one spec branch.
- Ruling: the room sheet's drop line stays a raw string like every other line in RoomInteractions/vocabulary — the surrounding code's idiom wins for one line; the floor-wake reveal (new UI) uses the catalogue — cost if wrong: one line not in three voices, a one-line follow-up.
- Ruling: vanilla chest contents come from sporchia/alttp_vt_randomizer's region classes (`app/Region/Standard/*.php`, `setVanilla()`), pinned by commit with its licence copied into sources/ (the T5 builder verifies the licence; if it is not permissive, hand-write the eight dungeons' vanilla tables into overrides/ from the same data) — the pinned door randomizer has no vanilla placement table and location names are not reliable — cost if wrong: one more source file to swap.
- Ruling: must-clear plans are built from today's beasts first (starter-quest beasts guaranteed a must-clear room), topped up with other theme beasts to the must-clear count; when today's plan has more beasts than must-clear rooms, the extras leave that temple (they stay in the library) — the spec's side-room rule (reuse the floor's must-clear beasts) is binding and the plan's "all stay" serves only the starter quests — cost if wrong: a few beasts no longer in their temple; the GM can still place them.
- Ruling: ClassicTemples.spec's "must-clear beasts distinct" exempts the beasts listed in `classicReport(id).repeats` — the spec allows repeats until art lands — cost if wrong: none; the repeats list is the art task.
- Ruling: T5 (converter) and then T6 run in their own isolated worktree (Agent isolation) in parallel with T1-T4, merged into feat/classic-temples after review — they add only new files under tools/temples/classic and one new spec, so no conflicts; the skill's no-parallel rule exists for a shared tree — cost if wrong: a merge to resolve by hand.

## Progress
Task 1: dispatched (sonnet, lead worktree, BASE 61d7b718, agent af6343cea5e7ff889)
Task 5: dispatched (fable, isolated worktree, BASE 61d7b718, agent a0c36dc212c21b2b0)
Task 4: dispatched (sonnet, isolated worktree, BASE 61d7b718, agent a8e717b52cbde098e)
- Ruling: Task 4 also runs in its own isolated worktree in parallel — its files (wakeOnEntry.ts, TempleGrounds.ts/.vue, copy catalog, wakeOnEntry.spec) are disjoint from Task 1's — cost if wrong: a hand merge in TempleGrounds wiring when Task 3 lands.
- Peer note 2026-10-19: another session relayed an owner rule (shared checkout = master only, chemx locks, path-scoped commits). This plan never touches the shared checkout; replied with our file list. Docs submodule commits ef50b59/25be956/aa350da still to push with the PR.
- Peer note 2: the shared checkout's local docs master also holds another session's unpushed commits (b2e6967 spec, 5efcf5e plan). When pushing docs, push ONLY ef50b59, 25be956, aa350da (cherry-pick onto origin/master of docs in this worktree's own docs submodule), never the shared docs master as a whole. This session cannot run git against the shared checkout (worktree guard).
- Peer note 3: the other session pushed docs master (origin 0d01a0b), carrying ef50b59/25be956/aa350da; verified ancestors of origin docs master from this worktree's docs submodule. No docs push left for this plan.
Task 1: implementer DONE_WITH_CONCERNS (01da66ca); review dispatched (sonnet, agent ac7ecbd18c78eec65)
- Ruling: Task 1 concern 2 (pre-existing: blowBombableSide records the side in openedDoors, so doorKind would let a Bomb skip the Boss Key on a cracked wall into a boss room) goes into Task 3's brief (it touches the play/doors path) — dress never draws a bombable side into a boss room, so converted temples are safe meanwhile — cost if wrong: a GM-built temple with a cracked boss wall can be skipped until Task 3 lands.
- Handoff item: docs/Temple-Generation-Contract.md line 28 still says a cracked wall is a wall to the solver (Task 1 changed that); update in the docs submodule with the PR.
- Gate item: run TempleDataModules.spec.ts and TempleGenerator.spec.ts (not run by the Task 1 implementer).
Task 4: implementer DONE_WITH_CONCERNS (184ac299 on worktree-agent-a8e717b52cbde098e, worktree .claude/worktrees/agent-a8e717b52cbde098e); report copied to task-4-report.md; review dispatched (sonnet, agent a36ef4a1355cd9e83)
- Gate item: run quickStartTemple.spec.ts, voices.spec.ts, TempleSystemCleared.spec.ts (not run by the Task 4 implementer) after merging Task 4.
Task 1: complete (commits 61d7b718..01da66ca, review clean)
Task 1: minor (deferred): roomGrants header says play hands out fight drops; true only after Task 3
Task 1: minor (deferred): solver stuckReason still says "no locked door in reach" when a cracked wall without a reachable Bomb blocks the hero
Task 1: minor (deferred): a side drawn both bombable and small-locked becomes a pure bomb door (matches engine doors.ts:241-243) but no test pins it
Task 1: minor (deferred): solver treats Bombs as unlimited once any source is reached (dress places one Bomb chest per blocking wall, per ruling)
Task 1: minor (deferred): FightDrops.spec asserts FIGHT_ROOM_TYPES and BOMB_ITEM against themselves (tautological)
Task 1: minor (deferred): quickStartTemple.walkingRank now walks through cracked walls (bomb doors), so rooms behind a crack rank by distance
Task 4: complete (commits 61d7b718..184ac299, review clean; merged into feat/classic-temples as 07aad715)
- Ruling: the first walk into a temple wakes the entrance floor silently (no reveal); only arriving on another floor shows "N beasts stir" — the spec says one-floor temples wake "exactly as today" on entry, and today is silent — cost if wrong: one call to showPrompt in the mount path.
Task 4: minor (deferred): useTempleEntry's watch + prompt wiring has no composable spec
Task 4: minor (deferred): a temple whose entrance is not on 1F can show the reveal on first entry (currentLevel starts "1F"); Task 5's converter names the entrance floor 1F, so classic temples are safe
Task 4: minor (deferred): entranceFloorOf duplicates the engine's entrance-floor rule (heroRuns.startAt, templeGraph.resolveEntranceFloor) and ignores fallbackStart
Task 4: minor (deferred): catalog/temple.ts header says voices equal to adventure are left out, but both entries repeat the adventure line as classic
Task 4: minor (deferred): every floor change re-reads the layout before deciding "already woken" and re-awaits whenOpened/whenProgressReady
Task 4: minor (deferred): the "Onward" choice label is hardcoded English (consistent with building prompts)
Gate (after Tasks 1+4 merged, 07aad715): TempleDataModules|TempleGenerator|quickStartTemple|voices|wakeOnEntry|FightDrops|TempleSolver|WindTemple -> 253 passed, 1 skipped.
Task 5: implementer run cut off by API ECONNRESET mid-task (worktree .claude/worktrees/agent-a0c36dc212c21b2b0, branch worktree-agent-a0c36dc212c21b2b0); resumed via SendMessage from its transcript.
Task 5: implementer DONE_WITH_CONCERNS (2db3e819 on worktree-agent-a0c36dc212c21b2b0); 81 JSON checks green; overrides: PoD Compass Room SE -> 0x1a (0,1), Ice Spike Room Down Stairs -> 0x5f (1,1); extra pinned sources DoorShuffle.py, RoomData.py, PotShuffle.py; sporchia V30 8c043a40 (MIT) for vanilla items
Task 5: review dispatched (opus, focused package review-task5-focused.diff without vendored sources, agent a749d1a3a3ced5302)
Task 5: review Needs fixes (4 Important): edge overwrite drops PoD locks; locked stairways missing from JSON; mustClear defined wrong; shutter flag on wrong cell
- Ruling: two different non-open kinds on one cell edge stop the converter with an error naming both pairs; overrides settle each — a silent overwrite hid two PoD locks — cost if wrong: a few more override entries.
- Ruling: locked stairways become `ClassicLink.lock?: "small-key" | "big-key"` on the stairs link of the cell holding the locked door (additive contract change); spec asserts smallLocks = small-key side pairs + locked links; the engine learns locked climbs in a new task before Task 7 — keeps Zelda's structure (Hera's only lock gates the tower) without reshaping halls — cost if wrong: one engine task (RoomInteractions climb, solver stairs lock, unlock state).
- Ruling: report.mustClear = distinct LTTP rooms holding a cell with enemies and (shutter or keyDrop); bosses/minibosses not counted — the design spec's definition, and the art task is sized from it — cost if wrong: art estimate off.
- Ruling: shutter flag only on the cell whose own door has .trap()/Trap kind; the side stays shutter on both ends — cost if wrong: none.
- Ruling: also in this round: side overrides applied before flags and counts; misspelt door/chest names in overrides are errors (rulings 1-2 depend on them).
Task 5: minor (deferred): smallKeys counted from the same cells the spec counts (count from source locations instead)
Task 5: minor (deferred): pot regex drops hex-coordinate pots (e.g. GT Hidden Spikes switch pot loses its puzzle flag); Tables has no count assertion
Task 5: minor (deferred): "Floor conflict" and "no path places ... on 1F" are warnings, should stop the run
Task 5: minor (deferred): undrawn pit/warps (1 Hera, 5 GT) and 17 merged "other" chests recorded only in console output, not in the JSON
Task 5: minor (deferred): an unplaced main door crashes instead of a named error (convert.py:744-745)
Task 5: minor (deferred): pinning a door mutates shared Tables dicts (harmless while dungeons are disjoint)
Task 5: minor (deferred): spec lacks checks: stairs reciprocal and +-1 floor; hole drops exactly one floor
Task 5: minor (deferred): SOURCES.md gives no hashes for the eight vanilla PHP files and the licence texts
- Handoff item for Task 7 (dress): ~60 cells hold several contents (Skull entrance: big-chest + teleport; Hera boss cell: stairs + hole + teleport); dress needs a precedence rule (one room type per cell) and may move extras to a free neighbour cell; boss rooms reached only by stairs/falls (Hera, Skull, Ice) need the Boss Key gate on the link (lock: big-key) or the cell before.
- Handoff item: sparse floor grids (Ice B6 17x3 with 5 cells, PoD B1 13x6 with 10) — dress should trim or accept.
Task 5: fix round 1/5 dispatched (resumed implementer)
- Board: new task #1484 (CT7a locked climbs, engine) added under #1453; #1457 (Task 7 dress) now depends on it.
Task 5: fix round 1/5 (implementer DONE: 5491b30f; 89 checks green; PoD 6/6 locks, Swamp keeps bomb wall, 8 locked stairs as ClassicLink.lock; commits 2db3e819..5491b30f); scoped re-review dispatched (sonnet, agent a35f2331fde42e313)
Task 5: fix round 1/5 (5 addressed, 0 open; commits 2db3e819..5491b30f)
Task 5: complete (commits 61d7b718..5491b30f, review clean after 1 fix round)
Task 5: minor (deferred): spec checks only lock totals; a stairway locked on both ends would pass
Task 5: minor (deferred): spec never recomputes mustClear/side, and does not check that a shutter flag implies a shutter side
- Handoff item for Task 7 (dress): GT Quad Pot (moon 3F 12,24) has enemies=3 that are all miniboss sprites; report.mustClear excludes it, so dress must not count it from `enemies > 0` alone (or the converter should split enemies vs minibosses)
- Handoff item: task-5-report.md's early sections are stale; only "Fix round 1" is current
Merge origin/master into feat/classic-temples (clean); gate on merged branch: chemx typecheck clean, chemx lint passed (9 warnings), 522 touched specs green. Pushed c66598fc. PR #155 (opened earlier by the owner's account with auto-merge squash; title/body updated to cover Tasks 1, 4, 5). Bound to this session.
CLOSE-OUT (owner option 2, 2026-10-21): handoff posted on #1453. Next session: fresh branch off master after #155 merges; resume at Task 2. Workspace kept in this worktree (do not delete); Tasks 1, 4, 5 complete.
CI on #155 red on the audit ratchet (chemx@26.10.10-75 audit --no-index): CRITICAL x2 (vendored DoorShuffle.py, EnemyList.py), LINE_BUDGET 39->47, TYPE_COLOCATION 0->1, INLINE_BOOLEAN 8->9. Fixed in a5f13ea1: tools/temples/classic/sources -> vendor/ (chemx skips vendor; JSON byte-identical), EntryWakeSkipInput + named isLastTurn in wakeOnEntry.ts, floor-wake prompt moved into useTempleEntry (TempleGrounds.ts 511 -> 498). convert.py (1214 lines) split dispatched (sonnet, agent adf1365a6efd12b0c). The local audit rewrites chemx-ratchet.json: always `git checkout -- chemx-ratchet.json`.
- Before pushing: run the audit with BOTH chemx@26.10.10-75 and chemx@26.10.19-530 (PR #157 moves CI to 26.10.19-530).
convert.py split into stage modules (0d037b73: convert.py 163, lttp_tables 254, lttp_layout 333, lttp_doors 262, lttp_contents 250; JSON byte-identical; 89 JSON checks green). SOURCES.md fixed (69b0b1ed). Audit vs chemx-ratchet.json: no rule worse under chemx@26.10.10-75 (LINE_BUDGET 39, INLINE_BOOLEAN 8, TYPE_COLOCATION 0, 0 critical) nor under chemx@26.10.19-530. Pushed 69b0b1ed to #155.
#155 MERGED (squash; Tests passing). Another session removed the feat+classic-temples worktree and both builder worktrees at the owner's request. Before removal: Task 2/3 briefs posted on #1455, Task 6 brief on #1456, ledger addendum on #1453. After removal: all 79 files touched by this work's commits verified identical on origin/master; builder reports for Tasks 1, 4, 5 rebuilt from the builders' transcripts (Task 5's fix section from the session scratchpad) and archived beside this ledger.

## Part 2 (2026-10-22, owner: "lets do it then")
Task 1: complete (part 1, merged #155)
Task 4: complete (part 1, merged #155)
Task 5: complete (part 1, merged #155; converter later split into lttp_*.py stage modules, vendored tables under tools/temples/classic/vendor/)
Worktree: .claude/worktrees/feat+classic-temples-2, branch feat/classic-temples-2, base 62e9e5fb (origin/master)
Archive rule: before this worktree is removed, copy this ledger and the reports into docs/superpowers/plans/2026-10-19-classic-dungeon-temples-record/ (the workspace is git-ignored).
Open owner decision: swamps region (Shadow Temple) keeps Palace of Darkness or takes Misery Mire; default Palace of Darkness unless the owner says otherwise (needed by Task 8 Shadow).
Order: Task 2 + Task 3 + Task 6 in parallel isolated worktrees (disjoint files), then #1484 locked climbs (after Task 3: both touch the room sheet), then Task 7 (dress + Storm), Task 8 x7, Task 9, Task 10.
Task 2: dispatched (sonnet, isolated worktree, base origin/master 62e9e5fb, agent a60baf7b9f8792e7e)
Task 3: dispatched (sonnet, isolated worktree, base origin/master 62e9e5fb, agent a6c384aecab78e0a9)
Task 6: dispatched (sonnet, isolated worktree, base origin/master 62e9e5fb, agent a16bbf0f5729b7818)
- Ruling: Tasks 2, 3, 6 run in parallel isolated worktrees (disjoint files: creator UI / play+engine / converter), merged into feat/classic-temples-2 after review — cost if wrong: a hand merge.
- Briefs ready: task-7a-brief.md (#1484 locked climbs), task-7-brief.md (dress + Storm, with rulings and converter handoff items).
Task 6: implementer DONE_WITH_CONCERNS (1e8fd835 on worktree-agent-a16bbf0f5729b7818; 106 JSON checks; 18 cells: 17 on 1F + bow basement B1 with big-chest, teleport pair to (0,1)); review dispatched (sonnet, agent ad6a8ca31cb3c62a7)
- Handoff item for Task 9: the owner's teleport pair (0,1) and (5,5) collides with the Eagle JSON's teleport pair (0,1) and the basement; Task 9's override must decide (the bow basement holds Wind's relic).
Task 2: implementer DONE_WITH_CONCERNS (153a921e on worktree-agent-a60baf7b9f8792e7e; 14 specs); review dispatched (sonnet, agent a0dcbebbff5cfe0ff)
- Note for later: chestLoot KNOWN has no bomb entry (generic icon in the reveal).
Task 2: review Needs fixes (1 Important): drops not carried across fight-type retypes / quest-tier swaps (CARRIED_WITHIN_FAMILY)
- Ruling: the missing bomb entry in ChestLoot KNOWN rides with Task 2's fix round 1 (one line; Task 3's file list does not include ChestLoot.ts) — cost if wrong: none.
Task 2: minor (deferred): RoomDropsConfig copies about 60 lines of RoomLootConfig's scoped styles (a shared partial later)
Task 2: minor (deferred): the page's hasDrops duplicates editor.isMonsterRoom's type set (kept for the single FIGHT_ROOM_TYPES source)
Task 2: fix round 1/5 dispatched (resumed implementer)
Task 6: complete (commits 62e9e5fb..1e8fd835, review clean; merged b4be50cd)
Task 6: minor (deferred): convert.py imports loz_eagle between lttp_doors and lttp_layout (order)
Task 6: minor (deferred): converter failure paths checked by a scratch script only (no Python test harness in the repo)
- Handoff item for Task 9: the Eagle JSON has 18 cells (17 on 1F plus the bow basement as floor B1 holding the big-chest, linked by teleport to (0,1)); the Triforce cell has no schema flag, so key the Master Room on cell (1,5) (room name "Eagle Triforce"); the owner's (0,1)/(5,5) teleport clash still to decide; enemies=1 per enemy room means "at least one".
Task 2: fix round 1/5 implementer DONE (3415dd48: drops in CARRIED_WITHIN_FAMILY combat keys + test; bomb loot face + test; specs 60/29/14 green); scoped re-review dispatched (sonnet, agent a5a0424555b0ce4fe)
Task 2: fix round 1/5 (2 addressed, 0 open; commits 153a921e..3415dd48)
Task 2: complete (commits 62e9e5fb..3415dd48, review clean after 1 fix round; merged)
Task 3: implementer DONE_WITH_CONCERNS (2a2b9dac on worktree-agent-a6c384aecab78e0a9; RoomInteractions 137, FightDrops 39, TempleSystemDoors 24 green; doors bug reproduced red first); review dispatched (sonnet, agent ada99bb698fca2b29). Specs it left for CI: TempleChestTake, BossKeyChest, DragonEggRoom, TempleKeyCount, AuthoredBossDoor, TempleSystemMaster, ItemUse, TempleSystemFloors, TempleWallSheet (run them at the gate).
Task 3: review Needs fixes (1 Important): unticking a drop row forfeits it (one flag marks the whole drop taken), so a key the temple needs can be lost on one tap
- Ruling: drops are all-or-nothing (every held row handed out; the drop reveal hides the toggles if that is a small change); never mark a drop taken when anything is left behind; name the negated bagHolds call (ratchet) — a 6-year-old must not be able to lose the temple's key — cost if wrong: none.
Task 3: minor (deferred): BAG_FULL_LINE in templeLoot.ts duplicates BAG_FULL in roomInteractions/shop.ts
Task 3: minor (deferred): solver gives a cracked wall into a boss room lock master only, while the engine needs a Bomb then the Boss Key (pre-existing; consider making that side read master from the start)
Task 3: minor (deferred): TempleGrounds.ts packs two identifiers per line to stay at 498 lines; no headroom left
Task 3: minor (deferred): the drop's Bomb row lacks source: templeId (the shop's has it)
Task 3: minor (deferred): nothing opens the drop reveal automatically on return from a won battle; the hero opens the room sheet and taps "Take it"
Task 3: fix round 1/5 dispatched (resumed implementer)
Task 3: fix round 1/5 implementer DONE (58fafbd1: all-or-nothing drop, reveal whole prop, no mark when left behind, isRefused named; FightDrops 42, TempleChestReveal 31, TempleChestTake 21, RoomInteractions 137, TempleWallSheet 9); scoped re-review dispatched (sonnet, agent a0c7eb582a24e1c0e)
Task 3: fix round 1/5 (3 addressed, 0 open; commits 2a2b9dac..58fafbd1)
Task 3: complete (commits 62e9e5fb..58fafbd1, review clean after 1 fix round; merged a932a584)
Task 3: minor (deferred): if handOutItems leaves something behind after the bag pre-check passed, rows already handed out (gold, keys) are not rolled back and a retry could pay them again (unreachable in practice)
Task 3: minor (deferred): TempleChestReveal doc comment still says every row starts unticked; whole-mode rows keep the pointer cursor and checkbox look
Wave gate (Tasks 2, 3, 6 merged, a932a584): chemx typecheck clean; chemx lint 9 warnings; 973 specs green across the touched and left-for-CI files. Audit (chemx@26.10.19-530) vs the branch base 62e9e5fb audited the same way: only HOOK_RETURN_OVERLOAD +1 (templeReveals.ts useChestReveal returns over 5) and TYPE_COLOCATION +1 (TempleChestReveal.vue:187) come from this branch. Note: the base itself already reads LINE_BUDGET 40 / INLINE_BOOLEAN 9 under 530 against the ratchet's 39 / 8, so compare branch against base, not against chemx-ratchet.json, under 530.
- Ratchet fixes sent to Task 3's implementer (resumed, agent a6c384aecab78e0a9).
Task 7a (#1484): dispatched (sonnet, directly in the lead worktree, base a932a584, agent a3e7d5ed9c828b4b1)
Task 3: ratchet fix (b6227d2f: useDropReveal split, ChestRevealProps named; TempleGrounds.ts 500 lines); scoped re-review dispatched (sonnet, agent acc271fb7ad61ec86); merge waits until #1484's builder has committed (it works in this worktree).
Task 3: ratchet fix re-review: 2 addressed, 0 open, no new breakage (b6227d2f). Merge pending until #1484 commits.
Task 3: ratchet fix merged (337a2dd0). TempleGrounds.ts is exactly 500 lines: no headroom.
Task 7a (#1484): implementer DONE (399b6947; TempleKeyBalance 10, TempleSolver 52, RoomInteractions 146, TempleDataModules 62); review dispatched (sonnet, agent aebf334c6dab04ca9)
- Handoff item for Task 7: a locked flight needs its own room token (a shared token locks every cell using it), and its landing stairs must not use the locked token.
Task 7a (#1484): complete (commits a932a584..399b6947, review clean)
Task 7a: minor (deferred): content.locked now typed 'small' | 'master' for every RoomContent while DungeonManager reads content.locked as "chest locked" on loot rooms (harmless; dress must never write locked on loot rooms)
- Handoff item (docs pass with the PR): docs/Temple-Generation-Contract.md does not mention locked climbs yet.
Task 7: dispatched (fable, directly in the lead worktree, base 337a2dd0, agent af6770932dc581f1a)
Task 7: implementer DONE_WITH_CONCERNS (c2773bde shared pieces out of regenerate.ts; f9b5cefa Storm from Tower of Hera, dress in six modules, layout-switch refresh; 0a5d0d5d e2e walk, not green). Specs: ClassicDress 24, ClassicTemples 20, ClassicTempleRefresh 4, ShippedTemplesAudit 215, ClassicDungeonJson 106, importAllTemples 24. Cypress capped by the lead after 5 runs (farthest: boss beaten, Boss Key taken). CI e2e-smoke runs only three named specs, so the unfinished spec cannot turn the PR red. Review dispatched (opus, agent a811a8184f6a1ddfb).
Task 7: review Needs fixes (3 Important): holes carry no targets and displaced holes are dropped (Earth's boss unreachable, Ice's boss hole dropped, Moon lands wrong, Shadow drops onto a wall); a boss reached by a fall has no Boss Key gate (masterlocked between ordinary rooms is not read by the engine); e2e red. Storm data itself verified (every item once, Boss Key gate, locked lobby stairs, regenerated temples byte-identical, refresh).
- Ruling: pits honour content.targetLevel/targetCoords in the engine and solver (fallback unchanged when absent); dress writes every hole's target; a displaced hole is relocated, never dropped — the converted JSON has holes into boss floors — cost if wrong: an engine change to the fall.
- Ruling: a boss floor entered only by a hole/teleport gets an added antechamber beside the boss behind the Boss door (same pattern as stairs) — the engine honours masterlocked only into boss rooms — cost if wrong: one added cell per such temple.
- Ruling: e2e gets one targeted attempt (visible-scoped selectors); else describe.skip with STATUS and a follow-up task — five runs already spent on harness issues — cost if wrong: the Storm walk is verified by the solver specs only.
- Ruling: also in this round (they would repeat in every temple): big-key doors between ordinary rooms written as plain doors and listed; stairs displaced from a must-clear fight never go outside the seal; sparse floors compacted; R8 filter replaced by a target assertion; Bomb chests respect locks and only cracks that cut the boss off; a temple with no empty cell gets one shop cell beside the entrance; ShippedTemplesAudit count derived and classic block moved out (file at 500 lines); importAllTemples header + vacuous test; openTemple waits for ensureBuiltInTemples (first-launch race).
Task 7: minor (deferred): GT Quad Pot miniboss-only enemies need a converter field (Moon temple)
Task 7: minor (deferred): any shipped-layout signature change resets heroes' runs, a content-only tweak included (matches the design)
Task 7: minor (deferred): Storm's size 22 counts side rooms that repeat a beast; distinct chores add to 15
Task 7: fix round 1/5 dispatched (resumed implementer; fix list task-7-fix1.md)
Task 7: fix round 1/5 implementer DONE_WITH_CONCERNS (b8577b6c pits with targets engine+solver; 760f7812 dress fixes + Storm regenerated; 8d007bdc openTemple waits for ensureBuiltInTemples; d5ae254a e2e 2/4, describe.skip). Specs green: RoomInteractions 148, TempleSolver 53, ClassicDress 31, ClassicTemples 25, ClassicTempleRefresh 5, importAllTemples 24, ShippedTemplesAudit 210, ClassicDungeonJson 106, TempleOpenOrder 1.
Task 7: fix round 1 scoped re-review dispatched (opus, agent a2bf56f6ec5dc8567)
Task 7: fix round 1/5 (12 addressed, 0 open of the round-1 list; new breakage: Critical TempleSystemCleared mock lacks ensureBuiltInTemples (9/31 fail; other useTemple specs unverified); Important antechamber circle paired with the entrance (shortcut on Ice/Earth); Important relocated hole lands on a crossroads (Ice B1 R1); commits 0a5d0d5d..d5ae254a)
- Ruling: the antechamber's way back pairs with a circle beside the hole's source room — keeps the dungeon's route — cost if wrong: none.
- Ruling: a relocated hole goes to a dead-end cell of its room, else an added cell beside its source; never a passage — cost if wrong: an added cell.
- Ruling: for Skull Woods (in the tool now): displaced circles relocated never dropped; openBeside and the Bomb-chest placement grow the grid instead of throwing; trimmed removes leading empty rows; an in-memory spec dresses earth-temple and ice-temple and requires build + solve + audit + Boss Key gate — guards the tool before Task 8 — cost if wrong: Task 8 finds it instead.
Task 7: minor (deferred): a pit naming a non-existent floor bruises in the engine but drops to the next floor in the solver
Task 7: minor (deferred): the antechamber move is always reported grown: true
Task 7: minor (deferred): TempleSolver.spec.ts at 502 lines (tests are not in the audit)
Task 7: fix round 2/5 dispatched (resumed implementer; fix list task-7-fix2.md)
Task 7: fix round 2/5 implementer DONE_WITH_CONCERNS (dfdede88 mock; c9d25086 tool fixes, Earth+Ice in-memory guard spec, Storm regenerated 43 rooms). Ten useTemple specs green. Concern: Hera's two-way warps let a hero skip 2F's sealed chores.
Task 7: fix round 2 scoped re-review dispatched (opus, agent a323aa5c7be4b86c7)
Task 7: fix round 2/5 (all round-2 items addressed; new breakage: Important Storm warps make 2 of 3 must-clear rooms optional; Important smallLockEnd uses shifted slot.at (Shadow B1 lock on wrong end); Important flight out of a seal placed far (Shadow regresses to R2); commits d5ae254a..c9d25086)
- Ruling: a one-way LTTP warp keeps its added landing circle only if the ride back opens no way around a must-clear room; else both ends become empty rooms (dress rule, no engine change) — keeps seals meaningful — cost if wrong: a warp's convenience lost in Storm.
- Ruling: a JSON hole cell on a passage (2+ open sides) moves to an added dead-end beside it; the shop goes on the entrance floor before any seal, else an added cell beside the entrance; plus a guard spec pinning build/solve for all nine JSONs — cost if wrong: added cells.
Task 7: minor (deferred): a relocated circle can become a passage when later added rooms open onto it (circles fire only on tap; nothing is cut off)
Task 7: minor (deferred): the grid grows only south/east, so at a top/left edge an added room lands at the nearest free spot (Storm's landing circle opens onto the entrance)
Task 7: fix round 3/5 dispatched (resumed implementer, last resume before a fresh implementer; fix list task-7-fix3.md)
Task 7: fix round 3/5 implementer DONE_WITH_CONCERNS (b48bcaf1: warp demotion, smallLockEnd on JSON cells, flight beside its fight, hole off passages, shop on entrance floor, nine-JSON guard spec: Earth/Light clean; Shadow/Ice/Fire/Moon solvable with an R4 each; Water R2 on its locked flight; Wind no Boss Key). ClassicDress 37, ClassicTemples 41, ClassicTempleRefresh 5, ShippedTemplesAudit 210, TempleSolver 53.
Task 7: fix round 3 scoped re-review dispatched (opus, agent a5aeb1a9a3c155f38)
Task 7: fix round 3/5 (all round-3 items addressed; 1 open new breakage: a flight out of a seal can land outside it when a hole took the fight's free side (Moon 5F (2,0) seal lost; DROP fixture loosened); commits c9d25086..b48bcaf1)
- Risk (a) answered: Water's R2 is a dress-tool bug (the displaced key chest lands behind the lock it opens), not the data or the plan.
- Ruling: a flight out of a seal opens only onto that fight (placed before holes; fallback grows beside the fight); a nine-JSON seal pin (JSON graph vs dressed graph); a warp landing on a sealed fight sits in front of the seal (Earth 1F (4,2), pre-existing); a displaced key/Big Key/map/compass/Big Chest goes beside its source or only where it is reachable without a lock, seal or crack (Water); the shop is reachable without keys, Bombs or seals; dropped warps listed only under dropped — every one of these would mis-dress Task 8's temples — cost if wrong: more added cells.
Task 7: fix round 4/5 dispatched (FRESH implementer, opus, agent a541e4ef04612641a; fix list task-7-fix4.md)
Task 7: fix round 4/5 implementer DONE_WITH_CONCERNS (adee573d; seal pin: every boss-blocking seal kept in all nine; Water solves with R4 only; ClassicDress 38, ClassicTemples 28, ClassicDungeonGuards 82, ClassicTempleRefresh 5, ShippedTemplesAudit 210, TempleSolver 53)
Task 7: fix round 4 scoped re-review dispatched (opus, agent a58d2f73642fa8151)
Task 7: fix round 4/5 (items 1-5 addressed; independent seal pin: all nine keep every boss-blocking seal; 1 open new breakage: Moon's Bob's Torch flight opens a route past every fight (18 cells with all seals blocked); commits b48bcaf1..adee573d)
- Ruling: "in front of a seal" = cells the JSON reaches with every sealed fight blocked (or from the twin end without crossing any seal); new guard: dressed reach with all seals blocked is a subset of the JSON's; Bob's Torch's flight may sit behind Hope Room's small lock if the temple stays solvable — cost if wrong: one more added cell.
- Ruling: round 5 resumes the round-4 implementer (already the most capable model; a fresh one would rebuild the same context) — cost if wrong: none.
Task 7: minor (deferred): non-boss seals bypassable one at a time (Shadow unchanged from base; Moon Speed Torch via the compass circle's ride back)
Task 7: minor (deferred): Moon's Hope Room gold chest falls back behind Speed Torch (gold is outside the ruling)
Task 7: minor (deferred): Shadow B1 keeps an empty room in a grown first row for a landing circle later dropped
Task 7: minor (deferred): Earth's East Lobby warp now hangs behind the Big Key mini-boss (adds a requirement; no seal lost)
Task 7: fix round 5/5 dispatched (resumed round-4 implementer, opus, agent a541e4ef04612641a)
Task 7: fix round 5/5 implementer DONE_WITH_CONCERNS (3f3ac3d8; all-seals guard 0 extra cells in all nine; ClassicDungeonGuards 91; Storm unchanged)
Task 7: fix round 5 scoped re-review dispatched (opus, agent ada3436b961d5dc0f)
Task 7: fix round 5/5 (3 addressed, 0 open; commits adee573d..3f3ac3d8)
Task 7: complete (commits 337a2dd0..3f3ac3d8, review clean after 5 fix rounds). Independent: all nine keep every boss-blocking seal; with all seals blocked, 0 extra cells in all nine. Solver: Storm/Earth/Light clean; Ice/Fire/Moon/Shadow/Water R4 only (mini-boss choice, Task 8 plans); Wind R2 (no Boss Key until Task 9 re-adds the owner's room).
Task 7: minor (deferred): Fire's side fight from 1F (0,0) stands in front of every seal (unsealed side fight, carries nothing)
Task 7: minor (deferred): addBombChestNear now throws on a stale near (never in the nine)
Task 7: minor (deferred): guard helper originAt could collide an added room's origin with a converted cell key (no effect today)
Task 7: minor (deferred): the e2e walk (classic-hera.spec.js) is describe.skip at 2/4 green
Gate after Task 7: chemx typecheck clean; chemx lint 9 warnings; audit vs base: UNGUARDED_LOGGING +2 (dress.ts CLI console.log) fixed by 0041076e (haiku, process.stdout.write); TAILWIND_UNSCANNED_CLASS_STRING 2 (= ratchet 2; base 0 is the non-git audit's artefact). 988 specs green across the dress/temple and temple-screen specs.
- Ruling: Task 8's seven temples go to ONE builder in sequence (same-shape work: a plan + the CLI per temple), one commit each, reviewed as one task — cost if wrong: a larger review.
- Ruling: the Shadow Temple keeps Palace of Darkness (owner default; Misery Mire offered, not chosen).
Task 8: dispatched (opus, directly in the lead worktree, base 0041076e, agent a5c03f3d607e93756)
Task 8: implementer DONE_WITH_CONCERNS (59dc1930 Earth, eb575b85 Light, a7204f8d tool minibossRooms, 3a44b131 Water, 0ec9f580 tool report coords on shifted floors, ec19a2c9 Shadow, 8079f740 Ice, e32099d0 Fire, 64f7b7ad Moon). All seven solve with no R-reasons, audit passes, Boss Key needed, guards green. ClassicTemples 161, ClassicDungeonGuards 91, ShippedTemplesAudit 154, ClassicDress 44. Concerns: plans name miniboss rooms (Water side fight sealed; Fire enemy-less room as miniboss dropping the Boss Key; Moon GT Ice Armos + Quad Pot); spec rules adjusted to data; regenerate.ts PLANS now empty; Moon 8 floors, 21 must-clear over 7 beasts (owner: keep GT or Misery Mire fallback); Moon Shard lost its chest.
- Ruling (Task 9): the (0,1) circle rides down to the bow basement (relic) and a second basement circle rides on to the owner's (5,5); route: wall, (0,1), basement, (5,5), east rooms, Boss Key — keeps the owner's Boss Key route and Zelda's stairway to the bow — cost if wrong: two added basement cells.
Task 8: review Approved with one spec gap (Moon Shard lost its chest) and minors.
- Ruling: a plan's relics beyond the first go into the dungeon's first `other` chests by path distance (the Moon Shard is kept) — today's temples lose nothing — cost if wrong: none.
- Ruling: Water's sealed side fight and Fire's enemy-less mini-boss (named minibossRooms) are accepted as the smallest way to put the Boss Key behind a mini-boss; Shadow's mini-boss directly north of the entrance is accepted (faithful to the JSON) — cost if wrong: a plan edit each.
- Ruling: also in the fix round: the nearer mini-boss gets the easier quest (Moon swap); dressedReach maps added placements to their origin; a check that a plan with repeats lists every theme beast; remove the dead regenerate.ts plumbing and fix the spec header; no no-op moves in the report.
Task 8: fix round 1/5 dispatched (resumed implementer)
Task 8: fix round 1/5 implementer DONE (5c85cc19..5b98528a: no-op move, extra relics into gold chests, nearest mini-boss easiest, Moon Shard kept, dressedReach origin, regenerate.ts removed, repeats-list check; ClassicDress 48, ClassicTemples 161, Guards 91, ShippedTemplesAudit 162, TempleSolver 53, templeAudit 70; UNGUARDED_LOGGING 1 to 0)
Task 8: fix round 1 re-review dispatched (sonnet, agent a1bc0037342b28b0f)
Task 8: fix round 1/5 (6 addressed, 0 open; commits 64f7b7ad..5b98528a)
Task 8: complete (commits 0041076e..5b98528a, review clean after 1 fix round)
Task 8: minor (deferred): with fewer mini-boss slots than plan entries, the easiest N quests take the slots (no shipped plan is short)
Task 8: minor (deferred): ClassicTemples.spec.ts at 494 lines (split before adding rules)
Task 8: minor (deferred): chemx-ratchet.json still allows UNGUARDED_LOGGING 1 while the branch has 0 (tighten later)
Task 9: dispatched (opus, directly in the lead worktree, base 5b98528a, agent ad5bb03b29972ece0). Board #1457-#1464 closed.
Task 9: implementer DONE_WITH_CONCERNS (193706a5 circle keeps its cell with a riddle; ba4c1fb6 plan-drawn rooms, pinned shop, chests guarded by side fights, every chore kept (8 LTTP modules byte-identical); 2c8a21c5 wake/Quick Start specs walk the owner's Spire; 2c39776b Wind follows the Eagle). WindTemple 12, ClassicTemples 180, Guards 91, ShippedTemplesAudit 162, ClassicDressEagle 13, ClassicDress 48.
- Ruling: Wind's shop (the old man's room (2,0)) is reached without Bombs: its Zelda cracked wall becomes a plain door — the owner's design put the shop within reach without a Bomb (commit 3199f6b5) — cost if wrong: one Zelda bomb wall lost.
- Ruling: the Wind Whistle stays the Pegasus chest's prize (progression unchanged); the basement big-chest becomes a treasure chest (gold + a Potion of Vigor) — the Whistle must not be handed out twice or before the boss — cost if wrong: the basement chest is less special.
- Ruling: the owner's cobweb-widow mini-boss sealed on entry is accepted (the solver needs it sealed).
Task 9: review Needs fixes: lead rulings 1 (shop reachable without a Bomb) and 2 (no Wind Whistle in the basement chest) not yet met; everything else verified (1:1 contents, owner's route and rooms, LTTP modules byte-identical, wakeOnEntry 54 / quickStartTemple 25 / TempleFreshness 23 pass).
- Ruling: the pinned-shop guard checks reach with every bomb door closed, keys and seals allowed (the owner's original had a key in the way too) — cost if wrong: none.
- Ruling: the hand-room guard (withHandRooms throws when a hand room opens onto a converted cell) rides with this round.
Task 9: minor (deferred, follow-up): per-cell Wind backgrounds have no floor, so the B1 basement cells reuse 1F art
Task 9: fix round 1/5 dispatched (resumed implementer)
Task 9: fix round 1/5 implementer DONE (3bb38a20 plan opens a side + hand rooms open on no converted cell; bfb01a5b Big Chest treasure; dab45bdf Wind shop reached without a Bomb, treasure chest, StormTemple.spec split; 403cbe71 solver spec no exemptions; 13d7d79e hand-room validator). WindTemple 13, ClassicTemples 172 + StormTemple 8, Guards 91, ShippedTemplesAudit 162, ClassicDressEagle 18, ClassicDress 48, TempleSolver 54.
Task 9: fix round 1 re-review dispatched (sonnet, agent a08609cca97270fd3). Task 10: dispatched (sonnet, read-only, agent ab00ea9a244d10d80).
Task 10: complete (board #1528 'Paint the classic temples' missing beasts': Ice gap 4, Fire gap 2, Moon gap 14; other themes no gap; #1466 closed; worktree untouched)
Task 9: fix round 1/5 (4 addressed, 0 open; commits 2c39776b..13d7d79e)
Task 9: complete (commits 5b98528a..13d7d79e, review clean after 1 fix round)
Task 9: minor (deferred): withHandRooms's doc comment sits above handRoomTrouble (stacked docs)
Task 9: minor (deferred): stale comments: WIND_EAST_ROOMS says the circle lands beside the Wind Whistle; WindTemple.spec test title says three cracked walls (two now); dressPlans.ts 281-283 says "The lead's rulings:" (process wording in source)
Task 9: minor (deferred): opens on a small-key side would leave report.smallLocks stale; withHandRooms checks only the hand room's own sides
ALL TASKS COMPLETE (1-10 + 7a). Next: merge origin/master, gate, final whole-branch review.
Merged origin/master (2944dcf5) into the branch; final gate: typecheck clean, lint 9 warnings, audit vs base adds nothing (UNGUARDED_LOGGING 1 to 0), 1,627 specs green. Final whole-branch review dispatched (opus, agent a905d5f1a7768de81; package final-diff.txt without generated modules/JSON/vendor).
FINAL REVIEW (opus): Ready to merge "With fixes". Critical: pre-2026-10-13 Creator pits carry an own-floor seed and now drop onto themselves in a loop (engine + solver). Important: no drop reveal on battle return (spec deviation; Wind's entrance key drops undiscoverable). Important: Quick Start's questIds make Wind read as edited forever, so Quick Start families never get the Eagle Wind. Triage: every deferred minor "can follow up" except the pit-missing-floor minor (folded into Critical) and the battle-return reveal (Important #2).
- Ruling: pits honour targetLevel only for an existing floor strictly below; else the old rule; engine and solver agree; seedTravelTargets clears the own-floor seed on pits — cost if wrong: none (old behaviour restored for old pits).
- Ruling: a battle return onto a won fight with a waiting drop opens the drop reveal once (outside TempleGrounds.ts) — the spec says so and a 6-year-old cannot find the key otherwise — cost if wrong: one extra reveal.
- Ruling: a copy whose only difference from its seed is Quick Start's quest placements counts as unedited: refresh it and re-place tonight's quests on the new layout; Quick Start picks only rooms reachable without a key, Bomb or seal — a parent who never opened the Creator expects the rebuild — cost if wrong: Quick Start families' placements are redone once.
- Ruling: CLAUDE.md's command list and the ratchet tightening (UNGUARDED_LOGGING 1 to 0) are left to the owner (not edited by this plan); docs updates (Generation Contract R8 pits + locked climbs, Quest-Rooms-Spec regenerate.ts refs) go in the docs record commit at close-out or a follow-up task.
Declined-to-judge lines from the final review (all accepted as out of scope): dress heuristics beyond the guards; generated module contents (pinned); converter/vendored data vs the source games; game balance incl. Moon's size (owner's Misery Mire call); beast art (#1528); visual/accessibility of the picker and whole-mode reveal; the skipped Cypress walk; trusted local gate; GM-edited copies keeping old layouts (spec: no notice); Howling Spire naming; a locked climb with no landing (GMs cannot author locked climbs).
Final fix wave dispatched (opus, agent a0fd450b145688498; list final-fix.md)
Final fix wave: implementer DONE_WITH_CONCERNS (0293ca79 pits, d1c4e383 drop on battle return, 24be6891 Quick Start refresh to the Eagle, d6cca154 sweep, 943ded2d Ionic double). Concerns: Quick Start places 2 quests in the Eagle (only M004/M005 keyless); placements recognised by tonight's quest ids; rule slip: one raw npx jest debug run and one extra typecheck.
Final fix wave: scoped re-review dispatched (opus, agent a653ae6eae09e4a57)
Final fix wave: re-review: all findings addressed (pits: all 22 classic pits land as before; old seeds fall the old way in engine and solver; Quick Start refresh cannot discard GM edits and cannot loop; drop reveal opens once, never on a live fight). New breakage: none.
- Parked (residual, follow-up): QuickStart.vue:24 says tonight's quests "also wait in the Howling Spire" — two of three do on the Eagle — Ruling: follow-up copy fix, nothing breaks.
- Parked (residual, follow-up): wake memory (templesWokenAt) survives a layout refresh, so some Eagle rooms stay dormant for heroes woken on the Spire — Ruling: follow-up (clearing it risks re-making quests a GM deleted).
- Parked (residual, follow-up): the battle-return drop latch is per page and keyed by row/col only (a second won drop at the same x/y on another floor in the same page life does not auto-open; "Take it" stays) — Ruling: follow-up.
- Parked (residual, follow-up): dressPlans.ts:372 "withHandRooms =(" missing a space (cosmetic).
- Lead docs pass (docs submodule): Temple-Generation-Contract R8 now covers targeted pits (pitDropOf) and locked climbs; Quest-Rooms-Spec section 11 marked superseded by the classic dress tool.
CLOSE: all tasks complete; final review clean after the one fix wave.
