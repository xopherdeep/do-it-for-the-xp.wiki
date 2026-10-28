# Task 5 report: the floor-cleared climb lock (board #1543, @sonnet-pt5)

Status: DONE_WITH_CONCERNS (two small notes at the end; nothing blocking).

## What was built

A third stairs lock, `'floorCleared'`, that the solver, the stairs sheet and the climb all know. A flight whose
`content.locked` is `'floorCleared'` opens only while every chore on its floor is done. Nothing is stored for it: the
sheet reads `ctx.floorCleared` each time.

- `src/lib/engine/core/dungeons/types.ts`: `ClimbLock = 'small' | 'master' | 'floorCleared'`; the doc comments on the
  type and on `RoomContent.locked` say a floor-cleared climb is not remembered in `openedDoors`.
- `src/lib/services/temples/authoredDoors.ts`: `climbLockOf` knows the new spelling (any other value still locks nothing).
- `src/lib/services/temples/roomInteractions/vocabulary.ts`: `RoomContext.floorCleared?: boolean`.
- `src/lib/engine/core/dungeons/templeSystem/doors.ts` (+ a doc line in `TempleSystem.ts`): `unlockClimb(..., 'floorCleared')`
  returns false first thing, before it touches the run, so it writes nothing, spends nothing, stores nothing.
- `src/lib/services/temples/roomInteractions/travel.ts`:
  - `KeyLock = Exclude<ClimbLock, 'floorCleared'>` types the two key-lock tables, so `'small'` and `'master'` behave
    exactly as before (same lines, same key spending, same `isClimbUnlocked` memory).
  - `lockToOpen`: a floorCleared flight is open iff `ctx.floorCleared === true`, never consulting `isClimbUnlocked`.
  - `canOpenClimb` is now an exhaustive switch: floorCleared is `false` (a Boss Key in the bag must not offer "Unlock and
    climb"; the old ternary would have).
  - `lockLine` gives the sheet line: the two key locks keep their constants; the floor lock reads the catalogue key
    `temple.floorClearedLock` in the hero's voice (`voiceFor(useUserStore().getUserById(ctx.userId))`, the same store
    lookup `RoomInteractions.hunt` uses).
  - `climb`: a shut floor lock turns the hero back with `{ message: <that line>, sound: 'error' }` before any `unlockClimb`
    call; a cleared floor falls through to the plain climb ("You climb up to 2F.", `steps`, no key, no Boss Key use).
    Rubble is still checked first.
- `src/lib/services/copy/catalog/temple.ts` (beside `temple.floorWake*`; travel.ts used no catalogue keys before):
  `temple.floorClearedLock`: simple "Do every chore on this floor to go up", adventure "Clear every chore on this floor to
  climb" (verbatim from the brief), classic "The stairs stay sealed until this floor's chores are done". No em dashes,
  simple voice 9 words (limit 10).
- `src/lib/engine/dungeons/generator/templeGraph.ts`: `LockKind` gains `"floorCleared"` (the stairs door already used
  `climbLockOf(...) ?? "none"`, so the door picks the lock up with no further change); new exports `floorOfKey`,
  `isRoomToClear` (room type monster/miniboss/boss via `FIGHT_ROOM_TYPES`, or a non-empty `content.questIds`) and
  `roomsToClearByFloor`.
- `src/lib/engine/dungeons/generator/templeSolver.ts`:
  - `Region.cleared` / `Carried.cleared`: the floors whose rooms to clear have all been reached (a floor with none counts
    from the start, so such a flight opens at once).
  - `passable` is now an exhaustive `switch` on `door.lock`; floorCleared is passable iff the door's own floor is in
    `cleared`.
  - `explore` parks a floorCleared door like a master or bomb door (`WAITING_LOCKS`) and releases it the moment the last
    room to clear of that floor is reached. Only rooms of the stairs' own floor count. The release logic became a list of
    door predicates instead of a list of lock kinds so one loop serves all three.
  - `missing` (the way-back check) passes `cleared` along.
  - New `deadFloorClearedStairs`: explores with every small key turned and, for each floorCleared door whose floor is not
    cleared, files `R2: the floor-cleared stairs at 1F (0,1) stairs-up never open: 1F (2,2) monster is out of reach`.
    `solveTemple` pushes those reasons and sets `solvable = verdict.ok && no dead stairs` (so a walled-off chore room makes
    the temple unsolvable even where a bypass would otherwise see the hero through; `order`/`criticalPath` are empty then,
    as for any unsolvable temple).
- `tests/unit/FloorClearedClimb.spec.ts` (new, 17 tests).

## TDD evidence

RED (spec written first; the type did not exist, ts-jest refuses to compile it):

```
$ NODE_PATH=$PWD/node_modules/.pnpm/node_modules chemx test tests/unit/FloorClearedClimb.spec.ts
  ✖ Test Failures (1 failed out of 1)
    ✖ Test suite failed to run
      tests/unit/FloorClearedClimb.spec.ts:47:38
      47   U: { type: "stairs-up", content: { locked: "floorCleared" } },
      tests/unit/FloorClearedClimb.spec.ts:141:67 - error TS2322: Type '"floorCleared"' is not assignable to type 'ClimbLock | undefined'.
```

GREEN after the implementation:

```
FloorClearedClimb   ✔ All tests passed (17 passed)
AuthoredBossDoor    ✔ All tests passed (38 passed)
RoomInteractions    ✔ All tests passed (152 passed)   (the #1484 locked-climb sheet specs live here)
TempleSolver        ✔ All tests passed (55 passed)    (the #1484 locked-climb solver specs live here)
voices              ✔ All tests passed (23 passed)    (holds the whole catalogue to its rules)
templeCopy          ✔ All tests passed (3 passed)
```

Because `explore` is the heart of every solver run, I also ran the specs that solve the shipped and generated temples
(beyond the brief, read-only checks): ShippedTemplesAudit 162, movingTemple 580, TempleGenerator 10, ClassicTemples 172,
MinibossBossKey 8, all passed.

What the new spec proves:
- Solver: `climbLockOf` and the graph read the lock (stairs door `1F:0,1>2F:0,1` is `floorCleared`, the landing's way back
  is `none`); the two-floor tower is `solvable` with `reasons: []` and `order` lists both 1F monster rooms before the first
  2F room (the stairs sit right next to the entrance, so this is the lock at work: a control test with the stairs unlocked
  reaches 2F before the last monster); a 1F monster walled off in a corner makes it unsolvable and exactly one reason
  names `1F (0,1) stairs-up` and `1F (2,2) monster`; a room with `content.questIds` counts, `questIds: []` does not; the
  fights on 2F (mini-boss, boss) do not hold the 1F climb back; a floor with nothing to clear opens at once.
- Sheet and climb: `stairsSheet(room, ctx, "up")` with `floorCleared` absent or false shows "Clear every chore on this
  floor to climb" and no actions even with a small key and the Boss Key in the bag; true shows `["Climb"]`, runs to
  "You climb up to 2F." with `playerKeys` unchanged and no Boss Key use; `roomActions` passes the context through; a stale
  sheet is turned back with the same line and `error`; the climb is asked afresh each time; the landing climbs down free;
  rubble comes first; the line differs by voice (the hero's `voice` pick drives it).
- `unlockClimb(..., 'floorCleared')` is false, `isClimbUnlocked` stays false, `openedDoors` stays empty, keys untouched.

## Files changed

Source (all under `/home/xopher/www/x/do-it-for-the-xp/.claude/worktrees/feat+project-towers/`):
`src/lib/engine/core/dungeons/types.ts`, `src/lib/engine/core/dungeons/TempleSystem.ts` (doc comment only),
`src/lib/engine/core/dungeons/templeSystem/doors.ts`, `src/lib/engine/dungeons/generator/templeGraph.ts`,
`src/lib/engine/dungeons/generator/templeSolver.ts`, `src/lib/services/copy/catalog/temple.ts`,
`src/lib/services/temples/authoredDoors.ts`, `src/lib/services/temples/roomInteractions/travel.ts`,
`src/lib/services/temples/roomInteractions/vocabulary.ts`. New: `tests/unit/FloorClearedClimb.spec.ts`.

Not run (house rules): typecheck, lint, audit, build. The jest run compiles every touched file with ts-jest diagnostics
on, so type errors in them would have failed the specs; the lead's gate still has the last word. I named every compound
boolean (`const isX = a && b`) and kept each function small.

## Self-review

- `'small'`/`'master'` paths are unchanged in behaviour: the same lines, the same key logic, `isClimbUnlocked` still
  remembers them; the three existing locked-climb spec groups (RoomInteractions #1484, TempleSolver #1484, AuthoredBossDoor)
  are green.
- The solver's new code costs one `roomsToClearByFloor` pass per `explore` call (O(rooms), the same order as the BFS it
  sits in). I left it uncached for simplicity; if the generator's many solver runs ever show up in a profile, a
  `WeakMap<TempleGraph, ...>` memo is a three-line change.
- `deadFloorClearedStairs` explores with all small keys turned, so it is exact about circular cases too (a chore room only
  reachable by climbing the very stairs that wait for it), not just a plain "walled off" check.

## Concerns

1. The brief lists "the room context type and its builder (`getLiveContext`)". The type carries `floorCleared?: boolean`.
   I did not touch the builder (`liveContext` in `src/app/Console/TempleGrounds/templeGrounds/useRoomOutcomes.ts`, exposed
   as `getLiveContext`): it has no source for the flag yet and the interface note says Task 10 sets it for project towers,
   so the field is simply absent there today (a floor-cleared flight then stays shut, which is the safe default). Task 10
   adds `floorCleared` to that object literal.
2. The design spec also says "the audit ... learn the new lock". The audit is not in this brief and I found no audit code
   that reads `content.locked` besides `countKeysAndLocks` in
   `src/app/Admin/XpCompendium/views/XpTemples/hooks/templeData/dungeonCounts.ts`, which counts only `'small'` climbs as
   locks; a floor-cleared climb correctly adds no small lock there, so I left it. The solver (which the audit/Temple
   Creator already run) reports the dead-stairs R2 reason.
