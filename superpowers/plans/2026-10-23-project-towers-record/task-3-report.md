# Task 3 report: schedule and floor bonus math (@sonnet-pt3, board #1542)

Status: DONE_WITH_CONCERNS (concerns are small design notes for the lead, none blocking).

## What I built
- `src/lib/services/projects/projectSchedule.ts`: `PhaseWindow`, `ROOF_PHASE_ID`, `phaseWindows`, `minimumEndOn`, `extendWindows`, plus an exported `daysBetween(from, to)` (signed whole calendar days, via date-fns `differenceInCalendarDays` on `parseLocalDate`) that `floorBonus.ts` shares.
- `src/lib/services/projects/floorBonus.ts`: `floorMultiplier`, `floorBonusPool`, `splitFloorBonus`, and a small exported `FloorBonus` type (`{ xp, gp }`).
- `tests/unit/projectSchedule.spec.ts` (30 cases), `tests/unit/floorBonus.spec.ts` (18 cases).

Rounding follows your decision: `boundary_i = round(cumShare_i * totalDays)`, days = boundary differences, the last boundary is forced to `totalDays`, any 0-day phase takes one day from the biggest phase (earlier one on a tie). `[4, 6, 3, 1]` comes out of it. Shares are renormalised in both `phaseWindows` and `extendWindows` (the second needs it; the first is harmless when they already sum to 1). `extendWindows` keeps cleared windows (copies), re-spreads the uncleared ones from `today` inclusive, and keeps the input order.

## TDD evidence
RED (modules absent):
- `chemx test tests/unit/projectSchedule.spec.ts` -> `Test suite failed to run ... error TS2307: Cannot find module '@/lib/services/projects/projectSchedule'`
- `chemx test tests/unit/floorBonus.spec.ts` -> `Test suite failed to run ... Cannot find module ... floorBonus`

GREEN (after implementing; one of my own test expectations was wrong first time, see below):
- `chemx test tests/unit/projectSchedule.spec.ts` -> `All tests passed (30 passed ...)`
- `chemx test tests/unit/floorBonus.spec.ts` -> `All tests passed (18 passed ...)`

In between, one failure: "reads a phase missing from the shares as no share". I had expected `[3, 2, 1]` but 6 days over 0.5/0.5/0 is `[3, 3, 0]`, and the tie rule takes the day from the earlier biggest phase, so `[2, 3, 1]` is right. The implementation was correct; I fixed the expectation and its comment.

## Beyond the brief (each pinned by a test)
- Float guards. `Math.floor((m - 1) * sum)` is wrong for plain decimals: I checked in node that `(1.2 - 1) * 100` is `19.999999999999996`, so a bare floor pays 19 instead of 20 (26 of 100 sampled multiplier/sum pairs were off). `floorBonusPool` therefore floors `Number(value.toFixed(6))`. Same idea in `phaseWindows` (`roundSettled`) so `2.4999999999999996` rounds as the half it is.
- `floorBonusPool` clamps `(m - 1)` at 0, so a multiplier under 1 never yields a negative pool.
- `splitFloorBonus` counts a hero listed twice once (de-duplicated with a Set) so they cannot be paid twice.
- `phaseWindows([])` returns `[]`; all-zero shares spread evenly; `extendWindows` with every phase cleared returns copies of the windows unchanged (the "too close" check is 0 phases, so it passes, but a `newEndOn` before `today` still throws).
- `floorMultiplier` guards a degenerate window (phaseDays under 1) against division by zero.
- Pinned as asked: empty worker list returns `{}`; `lastWorkerId` not on the list sends the remainder to the first worker.

## Files changed (all new)
- `/home/xopher/www/x/do-it-for-the-xp/.claude/worktrees/feat+project-towers/src/lib/services/projects/projectSchedule.ts`
- `/home/xopher/www/x/do-it-for-the-xp/.claude/worktrees/feat+project-towers/src/lib/services/projects/floorBonus.ts`
- `/home/xopher/www/x/do-it-for-the-xp/.claude/worktrees/feat+project-towers/tests/unit/projectSchedule.spec.ts`
- `/home/xopher/www/x/do-it-for-the-xp/.claude/worktrees/feat+project-towers/tests/unit/floorBonus.spec.ts`

No existing file was edited, so no locks were needed. No git commands that change anything were run.

## Self-review
- Pure modules: only date-fns and `packCommon` (`dateKey`, `parseLocalDate`), as told. Importing `packCommon` pulls in `BackupService` and the storages, but under jest it loads unmocked, so the specs need none of the ~25 mocks the pack specs carry. In the app bundle the dependency is already there.
- Complexity: every function is small (the biggest is `spreadDays` with a nested `reach`); no inline compound conditions; no em dashes, no hex colours, no copy (nothing in-world here).
- DST: `addDays` and `differenceInCalendarDays` are calendar-based by design. (Corrected in fix round 1: the specs do NOT prove DST safety, see the fix report below.)
- Lines are at most 140 characters (the repo has no prettier config).
- I did not run typecheck or lint (house rules); ts-jest type-checked both specs and the sources when it compiled them.

## Concerns / notes for the lead
1. `ROOF_PHASE_ID` is exported as asked, but the brief gave no function for "the roof's window is the last phase's window", so I added none (the interface list was exact). The later task that builds the roof floor can use `windows[windows.length - 1]`; if you want a named helper (`roofWindow(windows)`), it is a three-line addition.
2. Two small exports the brief did not list: `daysBetween` (shared by both modules, likely useful for "days left") and the `FloorBonus` type.
3. The spec file name `SPRING_SHARES` in the brief is not a symbol in the repo (the project types live in `src/lib/services/core/packs/projects/`, with their own data); my spec defines a local `SPRING_SHARES` with the 0.3/0.4/0.2/0.1 values so it does not import the heavy pack modules.
4. Extending with a cleared phase that sits after an uncleared one would leave windows out of date order (cleared windows are untouched by decision). Floors clear in order in the design, so I did not guard it.

## Fix round 1 (DST claim)

Review finding: the two tests named "is not thrown by the daylight saving change" cannot fail in any environment this repo runs in (jest pins no timezone; the local machine is MST and CI is UTC), so swapping `daysBetween` for `Math.floor(msDiff / 86400000)` would still pass them. The claim in my self-review above ("there are specs across 2027-03-14 and 2027-11-07 ... for daysBetween and floorMultiplier") overstated what they prove. Ruling from the lead: drop the guarantee; leave jest config and `tests/jest` alone.

Changes:
- `tests/unit/projectSchedule.spec.ts`: the `daysBetween` test renamed to "counts the days of a span that crosses the March and November dates" (same assertions, no timezone claim).
- `tests/unit/floorBonus.spec.ts`: the `floorMultiplier` test renamed to "scores a window that spans the March date" (same assertion, no timezone claim).
- `src/lib/services/projects/projectSchedule.ts`: one-line comment on `daysBetween` saying it uses `differenceInCalendarDays` because millisecond subtraction breaks across a daylight saving change.
- This report: the DST bullet in the self-review is corrected. What is true: `daysBetween` and `addDays` use date-fns calendar math, which is DST-safe by construction (the reviewer also confirmed `daysBetween` under `TZ=America/New_York`); the specs only check the day counts of spans that include those dates and do not prove timezone safety.

Commands and results:
- `chemx test tests/unit/projectSchedule.spec.ts` -> `All tests passed (30 passed in 13831ms)`
- `chemx test tests/unit/floorBonus.spec.ts` -> `All tests passed (18 passed in 13336ms)`
