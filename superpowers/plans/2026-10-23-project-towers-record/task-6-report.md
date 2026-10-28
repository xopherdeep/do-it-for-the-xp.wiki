# Task 6 report: the tower builder (@opus-pt6, board #1545)

Status: DONE_WITH_CONCERNS (all concerns are small; see the end).

## History

The first pass came back NEEDS_CONTEXT. The brief's room types (a `boss` room on every floor, no `lockOnEnter`, no Boss Key, no Master Room) fail the solver with R2, R4, R5, R6 and R7, and fail the audit's Boss, Boss Key and Master Room checks. In play, every door into a `type: "boss"` room needs the Boss Key (doors.ts `isBossDoor`).

The lead ruled:
- **Q1:** use the Old House pattern, stacked.
- **Q2:** add an optional `heroes` to the input for the approval rule.
- **Roof key:** the roof is `${phaseCount + 1}F`, not "RF".
- **Defaults:** my defaults were accepted.

This report covers the build under those rulings.

## What I built

`src/lib/services/projects/projectQuests.ts` (107 lines)
- `PROJECT_DUE_TIME = "20:00"`.
- `projectQuestId(projectId, choreId)` returns `pq-<projectId>-<choreId>`.
- `projectStartsOn(opensOn)`: the local midnight of the window's first day as ISO, the way every pack writes `startsOn`. A bare "YYYY-MM-DD" would read as UTC midnight in `new Date`, which is the evening before in the owner's time zone. T8's `extendProject` should rewrite `startsOn` with this same helper.
- `windowOfPhase(windows, phaseId)`: the roof gets the last phase's window; a phase with no window throws.
- `ProjectTowerInput` (it lives here and projectTower.ts re-exports it): the brief's fields plus `heroes?: readonly PackHero[]`.
- `questsForProject(input, floorOf)`: one quest per chore, in list order:
  - `basicSchedule "once"`, `scheduleType "basic"`, `dueByTime "20:00"`, `endsOn ""`;
  - `project { projectId, floor, dueOn: window.dueOn }`, with `wokenAt = now.toISOString()` only on 1F;
  - `type` is "collaborate" for more than one assignee, else "individual"; `assignee` is copied;
  - rewards from `rewardsFor`; `adventureType "beast"`; `achievementName` is the chore name; `categoryId ""`;
  - `beastId` and `estimatedMinutes` only when the chore has them; no `createdBy`.
- Approval: difficulty 5 or more, an assigned hero of band kid or little, and no grown-up on the chore. With no heroes given, nothing needs approval. An assignee the list does not know is ignored.

`src/lib/services/projects/towerRecord.ts` (169 lines)
- `towerFloorKeys(n)` returns `["1F", ..., "<n+1>F"]`; `roofFloorKey(n)` returns `${n + 1}F`.
- `towerLayout(floors)` writes the placed cells, which are on the 9x9 frame, as a layout:
  - one shared trim across all floors, so stairs keep their row and column;
  - tokens are a letter plus a 3-digit counter in reading order, floor by floor; `_` is the wall;
  - entrance `[0, row, col]`.
- Rooms by role:
  - `entrance`.
  - `arrival`: `stairs-down`, with `targetLevel` and `targetCoords` pointing at the stairs below.
  - `stairsUp`: `stairs-up`, `content.locked 'floorCleared'`, `targetLevel` the next floor, `targetCoords` the arrival there.
  - `chores`: open `monster`; `difficulty` is the biggest chore's tier ("easy" for 1, then normal, hard, boss).
  - `floorBoss`: open `monster`, `difficulty "boss"`.
  - `keyGuard`: `miniboss`, `difficulty "boss"`, `lockOnEnter`, `drops { chest: "dungeon", dungeon: "master-key" }`.
  - `finale`: `boss`, `difficulty "boss"`, `lockOnEnter`, `locked.master` (the generator's note, as the Old House's van has).
  - `trophy`: `master`, named "The Trophy", `chest "dungeon"`, `dungeon "Pegasus"`, `pegasus: true`.
- It does not import houseRecord.ts.

`src/lib/services/projects/projectTower.ts` (235 lines)
- `buildProjectTower(input)` builds the tower in four steps:
  1. **Check the chores.** It throws for a chore whose phase is neither a type phase nor "roof" (the chores are named), for a roof with no finale or more than one (named), and for an empty last phase, whose boss keeps the Boss Key.
  2. **Re-home lost chores.** A chore whose room is not in the house goes to "The Whole House". Roof chores are never re-homed.
  3. **Plan floor by floor** with `planHouse` on a one-floor ("1F") cell list, seeded `project:<projectId>:<floorKey>`:
     - **The pinned cell:** 1F's front door at [8,4] (the Old House's porch spot); every floor above has a stairs-down arrival pinned to the stairs-up cell below.
     - **Placement order:** the boss's own house room comes first, then the boss beside it, then the stairs up hung off the boss, then every other room with chores, each holding all its chores.
     - **The boss:** the phase's single biggest chore (the first on a tie) is the floor boss, `keyGuard` on the last phase.
     - **A middle phase with no chores** hangs its stairs off the arrival.
     - **The roof:** the arrival, then the finale hung off it, then the Trophy hung off the finale.
     - **Back onto the frame:** the planner trims each floor to its own box, so each floor is shifted back by its pinned cell's offset.
     - **Planner errors:** a planner throw comes back as `"<floorKey>: <message>"`.
  4. **Write the record:**
     - `id gen-project-<typeId>` (also exported: `PROJECT_TEMPLE_PREFIX` and `projectTempleId`);
     - `name` and `customName` set to `towerName`;
     - `categoryIds []`, `level 1`, `seed project:<projectId>`, `themeId "home"`, `element` from the type, `generated true`.
- It returns `floors[]`: `{ floorKey, phaseId ("roof" for the roof), window (the roof's is the last phase's), questIds }`.
- It re-exports `PROJECT_DUE_TIME`, `projectQuestId`, `ProjectTowerInput`, `towerFloorKeys` and `roofFloorKey`.

Fixtures:
- `tests/unit/movingHouseFixtures.ts` now exports `ROOM_SETS` and `FAMILIES`, plus `MOM`, `TEEN` and `TOT`, which `FAMILIES` needs.
- `tests/unit/movingTemple.spec.ts` imports them back. Its local copies are gone and its now-unused type imports are trimmed.

## TDD evidence

All runs used `NODE_PATH=$PWD/node_modules/.pnpm/node_modules CHEMX_AGENT_ID=@opus-pt6 chemx test tests/unit/<Name>.spec.ts`.

RED: both specs written first, no source yet:
```
projectQuests.spec.ts: ✖ Test suite failed to run ... 17 } from "@/lib/services/projects/projectQuests";
projectTower.spec.ts:  ✖ Test suite failed to run ... error TS2307: Cannot find module '@/lib/services/projects/projectTower'
```

GREEN:
```
== projectQuests       ✔ All tests passed (19 passed in 23813ms)
== projectTower        ✔ All tests passed (232 passed in 33944ms)
== movingTemple        ✔ All tests passed (580 passed in 35361ms)   (same count as before the fixture move)
== movingHousePlanner  ✔ All tests passed (77 passed in 36230ms)
== movingHouseRooms    ✔ All tests passed (50 passed in 31600ms)
```

Mutation check: I made the last phase's boss a plain floor boss (dropping `keyGuard`) and got `✖ Test Failures (65 failed out of 232)`. That covers all 32 solve/audit cases, all 32 boss cases and the middle-phase edge. The file was restored, and the green run above is on the restored file.

What the specs pin:
- **projectQuests:**
  - the full quest record for a 2F chore;
  - `startsOn` read as the local first day;
  - 1F `wokenAt`;
  - the roof on the last window;
  - collaborate vs individual, with the assignee list copied;
  - Fibonacci rewards;
  - no `beastId`, `estimatedMinutes` or `createdBy` when absent;
  - list order;
  - a throw for a phase with no window;
  - an approval table of 8 cases (kid alone at 5, little alone at 8, two kids at 5, kid at 3, kid with a grown-up at 8, grown-up at 13, nobody, unknown hero);
  - no approval at all when no heroes are given.
- **projectTower:** `towerFloorKeys` and `roofFloorKey`, then a matrix of 2 types x 4 room sets ("nothing ticked" dropped) x 4 families, 32 towers, with seven checks each:
  - solvable with no reasons, and the audit passes;
  - the record's fields; floors equal to `towerFloorKeys`; every grid within 9x9; the entrance on 1F, exactly one;
  - every chore's quest in exactly one room, on its phase's floor, and the held ids equal the quest ids;
  - `floors[]`: keys, phase ids, windows and quest ids;
  - each phase's biggest chore alone in its boss room with `difficulty "boss"` and no locked sides: an open monster below the last phase, the sealed key-dropping miniboss on the last phase, exactly one miniboss in all; every other chore room an open monster;
  - one `floorCleared` stairs-up per non-roof floor, beside the floor boss, `targetLevel` the next floor, landing on a stairs-down at the same row and column; no stairs-up on the roof;
  - the roof is exactly arrival, boss and master; the finale sealed; The Trophy beside the boss; one boss in the whole temple.
- **Edge cases:** the same input gives the same tower; a lost room goes to The Whole House; a middle phase with no chores still solves and audits; throws for an unknown phase, an empty last phase, a roof with no finale, and two roof chores; a spied planner throw comes back as "2F: The house has no room for Kitchen".

Not run, per the house rules: typecheck, lint, audit and build. ts-jest compiled every touched file with diagnostics in the runs above.

## Self-review

- **Rulings.** The engine, solver, audit and planner are untouched, and houseRecord.ts is not imported.
- **Compound booleans** are named throughout (`isBigger`, `isHeldHere`, `isPinnedPlaced`, `isLost`, `isStairs`, `canTell`, `isChildrenAlone`). Functions are small.
- **File sizes:** projectTower.ts 235 lines, towerRecord.ts 169, projectQuests.ts 107, projectTower.spec.ts 284, projectQuests.spec.ts 165. The tower spec is under 300 but not by a wide margin.
- **Eyeball check.** I printed probe maps for four towers (both types, "every room at its most" and "only a kitchen"):
  - the boss sits beside its house room and the stairs sit beside the boss;
  - each arrival is on the stairs' cell;
  - the miniboss is on the last phase floor and the roof has its three cells.

  The probe file is deleted.

## Concerns

1. **Duplicate room names.** A floor boss is named after its house room. When that room has other chores in the same phase, two side-by-side cells share the name (for example two "Kitchen" cells, or two "The Whole House" cells). This is harmless for the engine, but T10's header or any summary may want to tell them apart.
2. **Hard-coded room names.** "Front door", "Stairs up", "Stairs down", "The Roof" and "The Trophy" are data strings in projectTower.ts, the way houseRooms.ts hard-codes the Old House's names. They are not catalogue copy.
3. **No description.** The record has no `customDescription`. I left it out to avoid new in-world copy outside the catalogue; the Old House has one.
4. **Per-floor seeds.** The record's seed is `project:<projectId>`. Each floor's plan uses `project:<projectId>:<floorKey>`, so the floors differ from one another.
5. **The basement answer is not used.** `ProjectHouse.basement` is still unread: storage stays a room on each floor. The brief had nothing for it.
6. **The rooms' `difficulty` field** is the tier of the biggest chore in the room ("hard" for 3-5), so an open room with an 8+ chore also reads "boss". The floor boss is told apart by holding the phase's biggest chore alone; there is no extra flag on the room.
7. **For T8:** use `projectStartsOn` when rewriting `startsOn`. Quests carry `requiresApproval` only if the caller passes `heroes`, so T8's `startProject` and T9 must pass them.

---

## Fix round 1: the sealed key guard could strand chore rooms

**Finding (reviewer, Important).** Every planner cell was in zone "house", and the key guard was placed early, right beside the arrival. Later rooms fell back to the planner's zone walk and could hang off the sealed miniboss with no other way in. That broke "open" chore rooms: those chores waited behind the phase's biggest chore. The solver and the audit both pass such a tower, so nothing caught it.

### Change (src/lib/services/projects/projectTower.ts)
- `Draft` gains `zone?: HouseZone`, and `planFloor` passes `draft.zone ?? "house"` to the planner. A new helper `inWing(draft)` puts a cell in zone "wing".
- **Last phase.** The key guard is `inWing` and is placed after every chore room; its stairs up are placed last of all. Because the guard is in its own zone, `fits` keeps every house room off it, and `spotNear` never walks through it, as with the Old House's junk drawer (houseRooms.ts:222). Since the guard and the stairs are the last two cells, nothing can hang off either.
- **The stairs stay in the house zone, not the wing.** I tried the wing first, as the reviewer suggested. The planner then failed in 8 of the 32 matrix cases across the start-date sweep, with "4F: The house has no room for Stairs up": a wing cell must touch nothing but its link, and near the frame's edges no such spot was left beside the guard. In the house zone the stairs always find a spot, because the guard's sides other than its link are free when it is placed. They may touch house rooms, which is harmless: they open only after the guard's chore is done (`floorCleared`), and nothing is placed after them.
- **Lower floors** are unchanged: the open floor boss and its stairs still go first, so the boss keeps a free side.
- **Roof.** The roof's sealed finale gets no wing: the Trophy is the only room behind it, and it belongs there. The new check covers the roof too.
- Comments updated: the module header, `phaseDrafts`, `roofDrafts` and the `Draft` zone field.

### Spec changes
- **New support file**, `tests/unit/projectTowerFixtures.ts` (91 lines): the spec's helpers moved here so the spec stays under 300 lines (254 now). It holds `inputFor` (now takes a start date), `cellsOf`, `holding`, `biggestOf`, `isBeside`, `choresOf`, `floorKeyOf`, `SWEEP_STARTS` and the new `strandedChoreRooms`.
- **`strandedChoreRooms`** walks each floor, the roof included, from its entrance or arrival. A sealed room (`lockOnEnter`) may be entered but never walked through. It returns every chore room not reached, as "4F (1,1) Bedroom 3".
- **New matrix test** (32 cases): "reaches every chore room from where the floor is entered, never through a sealed room, whatever the start date". Each case checks the base tower, then 12 more start dates (the 7th of every month in 2027; the start date is in the project id, so the seeds differ). For each of those it checks no stranded rooms, no solver reasons, and that the audit passes: 384 seeded builds in all.
- **Named test for the reviewer's example**: Spring Cleaning, the default rooms, Dad, Twelve and Six, from 2027-07-07. It expects no stranded rooms, and the key guard touches exactly two cells: the room it hangs off and its stairs up.

### RED: the new checks against the unfixed builder
Command: `NODE_PATH=$PWD/node_modules/.pnpm/node_modules npx jest tests/unit/projectTower.spec.ts`. I used raw jest only to see the per-case failure list; it ran this one spec only.
```
✕ Spring Cleaning, the default rooms, Dad, Twelve and Six: reaches every chore room ... whatever the start date
✕ ... (11 matrix cases in all)
✕ keeps Bedroom 3 out of the key guard's wing (review: Spring Cleaning, default rooms, Dad, Twelve and Six, from 2027-07-07)
Tests:       12 failed, 253 passed, 265 total
    -   "stranded": Array [],
    +   "stranded": Array [
    +     "4F (1,1) Bedroom 3",
```
This is the reviewer's exact cell.

With the guard and its stairs both in the wing (the first attempt), I got `Tests: 8 failed, 257 passed`, all with "4F: The house has no room for Stairs up". That is why the stairs stay in the house zone.

### GREEN (after the fix)
```
NODE_PATH=$PWD/node_modules/.pnpm/node_modules CHEMX_AGENT_ID=@opus-pt6 chemx test tests/unit/projectTower.spec.ts
  ✔ All tests passed (265 passed in 35075ms)
... chemx test tests/unit/projectQuests.spec.ts
  ✔ All tests passed (19 passed in 20998ms)
... chemx test tests/unit/movingTemple.spec.ts
  ✔ All tests passed (580 passed in 24357ms)
```

**Wider sweep (a throwaway probe spec, deleted after the run).** It covered 2 types x 5 room sets ("nothing ticked" included) x 4 families x 60 start dates, every 6 days from 2027-01-01. Result: `SWEEP builds=2400 bad=0`, meaning no planner throws, no solver reasons, the audit passed everywhere, and no chore room was stranded.

### Files in this round
- `src/lib/services/projects/projectTower.ts` (249 lines)
- `tests/unit/projectTower.spec.ts` (254 lines)
- `tests/unit/projectTowerFixtures.ts` (new, 91 lines)

### Concerns
- **The guard's position.** On the last phase floor the guard is no longer certain to sit beside its own house room. It tries that room first and otherwise takes the nearest free spot the planner's zone walk finds, which in practice is near it. The stairs still always sit beside the guard (the matrix pins this).
- **A new test file to commit:** `tests/unit/projectTowerFixtures.ts`.
