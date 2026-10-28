# Task 4 report: the suggested chore list and re-runs (board #1544, @sonnet-pt4)

Status: DONE_WITH_CONCERNS (design calls for the lead to confirm are in Concerns; nothing blocks)

## What I built

`src/lib/services/projects/projectChores.ts` (new, pure: no Vue, no storage). Exports exactly the brief's interfaces and functions:

- `ProjectHouse`, `ProjectRoom`, `ProjectChore`
- `houseRoomsOf(house)`: walks `MOVING_ROOMS` in the setup's order. A counted room (bedroom, bathroom, guest) is numbered, always, even for one: ids `bedroom-1`, `bedroom-2`, names "Bedroom 1" (the singular is the label minus its trailing "s", so "Guest or spare room 1"). A count is floored, negatives and NaN mean none, and a counted room is capped at the setup's `max` (so a corrupt 5000 cannot loop). A room that is not counted gives one room whatever the number (`kitchen` / "Kitchen", the label as is). The list always ends with `{ id: "house", kind: "house", name: "The Whole House" }`.
- `suggestChores(type, house, heroes)`: phase by phase, suggestion by suggestion, one chore per matching room (a `"house"` suggestion matches only the house room; a list of kinds matches every room of any of those kinds), then the finale. Heroes with band `"out"` are not heroes here and get nothing.
- `choresFromLastRun(last, heroes)`.

Rules as built:
- Ids: `${phaseId}:${slug}:${roomId}`, plus `:${heroId}` for a `perHero` chore. Stable for the same input, and an existing room keeps its id when a room is added (rooms are numbered by kind).
- Rotations (one turn counter each, kept across all floors in list order): one per effective band, and one shared "any" rotation across ALL playing heroes (R1). A fallback band shares the rotation of the band it falls back to, so that band's load stays even.
- Fallback when a band has no hero: little -> kid -> grown-up; kid -> grown-up -> little; grown-up -> kid -> little. (The lead wrote "little -> kid -> grown-up"; for kid and grown-up chores I went up first, then down, because a chore sized for a kid is too big for a little. Lead can change `BAND_FALLBACKS` in one place.)
- Sizing: snap to the slider with `nearestDifficulty`, then clamp into the landed hero's band range (little 1-2, kid 2-5, grown-up 5-13), so the result is always the nearest in-range slider value. A band chore that fell back to another band is sized to the band it fell back to (a "Match the Socks" 1 landing on a grown-up is 5). `"any"` is sized to the band of the hero it lands on.
- `"team"` (R8): `assignee` is every playing hero, difficulty is the suggestion's (snapped to the slider, a no-op for the real types), no clamp.
- `perHero`: one chore per hero of the band (fallback band if empty), per matching room (room outer, hero inner), each assigned to that one hero and sized to that hero's band. It does not move any rotation. For `"any"`/`"team"` plus `perHero` (no real type has it) it is one per playing hero.
- Finale (R3): `phaseId: "roof"`, `roomId: "roof"` (both `ROOF_PHASE_ID` from `projectSchedule.ts`), id `roof:<slug>:roof`, one chore whatever the finale's `rooms` say. Assignee is every hero unless the finale's `who` is a band, in which case the normal band rules apply. `perHero` on a finale is ignored.
- Nobody playing: a chore is made anyway with `assignee: []` and the suggestion's snapped size (a `perHero` chore is then one unassigned chore with no hero suffix in its id), so the Game Master still sees the list.
- Nothing from `PROJECT_TYPES` is mutated; every `ProjectChore` is a new object with its own `assignee` array. `beastId`/`minutes` keys are only present when the suggestion has them.

`choresFromLastRun`:
- Every chore is kept (custom ones too, `custom: true` preserved) with name, size, phase, room, beast and minutes untouched: the result is `{ ...chore, id, assignee }`, so any field a later task adds rides along.
- Assignees no longer playing (not in `heroes`, or sitting out) are dropped. A chore that keeps at least one assignee keeps just those. A chore left with nobody: if the old list had two or more assignees it was a team chore and goes to every playing hero; otherwise (one assignee, or none) it goes to a hero by turns in the band its size fits, using the same fallback. The size is kept as the Game Master left it (not re-clamped).
- Band from size (the last list does not store a band): the oldest band whose range holds the snapped size. So 1 is little, 2 and 3 are kid, 5 and up are grown-up. Chosen so ambiguous sizes (2, 5) go to the older band, never to a younger one.
- Fresh ids, format documented in the file header and the function comment: the old id without any trailing `~r<n>`, then `~r<run>`, where `run` is one more than the highest `~r<n>` in the list (first re-run `~r1`, second `~r2`, never stacked). If two ids would still collide, `-2`, `-3` is appended, so ids are unique within the list and never equal to an old id. Deterministic for the same input.

Shared Fibonacci helper (as the lead asked): `FIBONACCI_STEPS` and `nearestDifficulty` now live in `src/lib/services/core/packs/packCommon.ts` (after `rewardsFor`). `movingOut.ts` imports `nearestDifficulty` from `../packCommon` and re-exports it (`export { nearestDifficulty };`), so `tests/unit/projectTypes.spec.ts` keeps its import from `projects/movingOut` unchanged and is green. The slider constant that was private in `movingOut.ts` is gone (single copy).

## TDD evidence

Environment note: in this worktree `chemx test` fails before any spec runs ("Module jest-serializer-vue in the snapshotSerializers option was not found"): pnpm keeps that package only in `node_modules/.pnpm/node_modules`. The workaround that works, and that I used for every run below, is `NODE_PATH=$PWD/node_modules/.pnpm/node_modules chemx test <spec>`. (It also fixes the already-existing `projectTypes.spec.ts` and `projectSchedule.spec.ts` in this worktree; the lead will hit the same thing.)

RED (spec written first, no implementation yet):
```
$ NODE_PATH=$PWD/node_modules/.pnpm/node_modules chemx test tests/unit/projectChores.spec.ts
  ✖ Test Failures (1 failed out of 1)
    ✖ Test suite failed to run
      tests/unit/projectChores.spec.ts:10:64
      10 import { choresFromLastRun, houseRoomsOf, suggestChores } from "@/lib/services/projects/projectChores";
      error TS2307: Cannot find module '@/lib/services/projects/projectChores' or its corresponding type declarations.
```

GREEN (after implementing; re-run after the last tidy-up edits):
```
$ NODE_PATH=$PWD/node_modules/.pnpm/node_modules chemx test tests/unit/projectChores.spec.ts
  ✔ All tests passed (74 passed in 13544ms)
$ NODE_PATH=$PWD/node_modules/.pnpm/node_modules chemx test tests/unit/projectTypes.spec.ts
  ✔ All tests passed (41 passed in 7967ms)
```
(`--raw` shows `Test Suites: 1 passed, 1 total`, `Tests: 74 passed, 74 total`.)

The 74 cases cover: house rooms (numbering, single counted room, guest singular, uncounted rooms, missing/negative/NaN counts, max cap, order, always the house room, no mutation); rooms per suggestion (1 kitchen -> 1, 3 bedrooms -> 3, unticked rooms get none, whole house, multi-kind lists, floor order with the finale last, beast/minutes keys); who (band, round-robin, per-band rotations, rotation across floors, all three fallbacks, shared fallback rotation, sitting out, nobody playing, team, any with sizing); perHero (per hero, per room, fallback band, sizing, rotation untouched, nobody playing); sizes (in-range kept, pulled down, pushed up, fallback-band sizing, off-slider input, every chore of both real types in its assignee's range); the roof finale (all four assignee cases, one finale chore); ids and freshness (stable, kept when a room is added, unique, format, `PROJECT_TYPES` unchanged via JSON snapshot, fresh objects, every phase has chores with assignees for a full house, no garage chores without a garage); re-runs (everything kept, `~r1`/`~r2`/`~r3`, unique ids, dropping, sitting out, band by size, rotation, fallback, size kept, team, unassigned, nobody, empty list, no mutation, a full suggested list round-trips).

## Files changed

- `src/lib/services/projects/projectChores.ts` (new)
- `tests/unit/projectChores.spec.ts` (new)
- `src/lib/services/core/packs/packCommon.ts` (adds `FIBONACCI_STEPS`, `nearestDifficulty`; additive)
- `src/lib/services/core/packs/projects/movingOut.ts` (imports and re-exports `nearestDifficulty`; private slider constant removed)

Locks taken as @sonnet-pt4 on all four (they lapse by themselves).

## Self-review

- Signatures match the brief; no extra exports beyond the three functions and three interfaces. `BAND_RANGES`, `clampToBand`, the roster and the fallback table are module-private (a later task that needs to re-clamp a Game Master's reassignment can export `clampToBand`; I did not guess).
- Functions are small (no function near 12 branches); compound conditions are named (`isInRange`, `hasSomeone`, `wasTeam`); no em dashes, no hex literals, no copy catalogue strings (this module has no in-world copy).
- I did not run typecheck or lint (the lead gates once). I read the types by eye: `Player = PackHero & { band: PackBand }` with an `isPlaying` guard; `isBandWho` is a type guard so `roster.next(who)` gets a `PackBand`; the spec uses `as const` where a band literal is widened by object spread.
- I read the spec's `ProjectChoreSuggestion`/`PackBand` names from the real files: the band type is `PackBand` (`"little" | "kid" | "grownup"`) and the role type is `PackRole` (`PackBand | "out"`); `PackHero.band` is a `PackRole`.

## Concerns

1. Multi-kind room suggestions make one chore per matching room of EITHER kind, as the brief's "per matching room" says. The only such suggestion in a kept phase is Moving Out's `living-dining` ("Pack the Living and Dining Rooms"), so a house with both rooms gets that chore twice (in `living` and in `dining`), with the same name. The Moving House pack makes one quest for such a template. If the lead wants one chore for the whole list, change `matchingRooms` to return only the first matching room for a suggestion that lists more than one kind. I left the literal reading.
2. Chores made for several rooms or heroes share a name (no room or hero suffix), e.g. three "Clear Under the Bed". The room is on `roomId` and the hero on `assignee`; the wizard list or the quest builder may want to add the room name when it shows or creates them.
3. The fallback order for kid and grown-up chores (see above) goes slightly beyond the lead's one-line "little -> kid -> grown-up".
4. `choresFromLastRun` has no house parameter, so it does not reconcile `roomId`s with a changed house; the wizard step must do that if the house changes between runs.
5. Sitting-out heroes (`band: "out"`) are treated as not heroes everywhere (including a team chore and "no longer heroes" on a re-run). If the wizard should pass only playing heroes this is a no-op.
6. The `NODE_PATH` env workaround above is needed to run any spec in this worktree; it is an environment issue, not caused by this task.

---

# Fix report (lead's rulings on concerns 2 and 3)

## What changed

`src/lib/services/projects/projectChores.ts`:
- Ruling 2: `matchingRooms` now reads a suggestion that lists several room kinds as "any of these rooms". It makes ONE chore, in the first room of the first listed kind (in the suggestion's own `rooms` order) that the house has; a counted kind gives its first room (`bedroom-1`). A suggestion with a single kind still expands to every room of that kind (three bedrooms, three chores), and a `"house"` suggestion is still the one house room. Several kinds and none in the house: no chore. Moving Out's `living-dining` on a house with both rooms is now one chore, `living:living-dining:living`.
- Ruling 3: when a suggestion yields chores in more than one room, each chore's name gets its room appended in parentheses ("Clear Under the Bed (Bedroom 2)"). The split is judged per suggestion (`matched.length > 1`), so one bedroom keeps the plain name, as do a whole-house chore and a several-kinds chore (one room). A `perHero` chore keeps its plain name unless it is also split by room, in which case every hero's chore carries the room ("Your Dresser (Bedroom 1)" for each hero). Ids are unchanged. The suggestion in `PROJECT_TYPES` is not touched (the renamed copy is a spread).
- Rulings 4, 5, 6: no change. File header comment updated for the new naming.

`tests/unit/projectChores.spec.ts`: the old "a chore for each matching room when several kinds" case is replaced by: one chore in the first listed kind for both orders (living/dining, dining/living); only-one-kind-present; a counted kind first (`bedroom-1`) and an office-first list; none when no listed kind is there; Moving Out's `living-dining` once on a house with both rooms (id, room and plain name pinned); single kind still one per room. A new "suggestChores: names" block pins: the room suffix on three bedrooms; the plain name for one bedroom; plain for a whole-house chore and a several-kinds chore; plain name for a perHero chore in one room; the room suffix on a perHero chore split over two bedrooms (with the assignees); ids unchanged; and a real Spring Cleaning chore ("Clear Under the Bed (Bedroom 2)") with the type left untouched.

## Evidence

Mutation check for the RED side (temporarily forcing the old behaviour: `isAnyOfSeveral = false` and `isSplit = false`, then restoring the file from a backup and re-running):
```
✖ Test Failures (7 failed out of 85)
  ✖ suggestChores: rooms › makes one chore, in the first listed kind the house has, when a chore lists several kinds of room
  ✖ suggestChores: rooms › makes the one chore in the first room of a counted kind that comes first in the list
  ✖ suggestChores: rooms › makes Moving Out's living and dining chore once on a house with both rooms
  ✖ suggestChores: names › adds the room to the name when a chore is split over several rooms
  ✖ suggestChores: names › keeps the plain name for a whole-house chore and for a chore that lists several kinds
  ... and 2 more
```
GREEN with the real implementation restored (the file was copied back from the backup taken before the mutation, and the mutated lines are gone):
```
$ NODE_PATH=$PWD/node_modules/.pnpm/node_modules chemx test tests/unit/projectChores.spec.ts
  ✔ All tests passed (85 passed in 13185ms)
$ NODE_PATH=$PWD/node_modules/.pnpm/node_modules chemx test tests/unit/projectTypes.spec.ts
  ✔ All tests passed (41 passed in 8229ms)
```
(The fix was coded before the new cases were written, so the RED above is by mutation, not by a failing run first. No git commands were run; `git status` shows only the four files from the first report.)

## Notes for the lead

- `choresFromLastRun` keeps names as given, so a re-run list keeps the room suffix it was built with, and a later wizard that renames chores sees the suffixed names.
- A suggestion's `name` in the types is limited to 40 characters by `projectTypes.spec.ts`; the suffixed chore name can run longer (only counted rooms split a chore, so the suffix is "Bedroom 2", "Bathroom 1" or "Guest or spare room 1"; "Bag the Outgrown Clothes (Bedroom 2)" is 36 characters). A name over about 45 characters is possible with a long room name such as "Guest or spare room 1"; the UI may want to ellipsize.
