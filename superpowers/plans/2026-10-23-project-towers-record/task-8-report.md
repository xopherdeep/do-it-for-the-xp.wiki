# Task 8 report: floors clear, pay, and wake the next

Status: DONE_WITH_CONCERNS (all four specs green; concerns below are for the lead's review, none blocks the gate).

## What I built

### `src/lib/services/projects/projectProgress.ts` (new, pure, 279 lines)
- `wakeFloor(project, floorKey, quests, now)`: wakes a floor and returns the floor's own quests with `project.wokenAt`; a floor already woken (or an unknown key) comes back as copies, quests unchanged.
- `isFloorCleared(floor, quests, paid)`: every chore the floor still has has a paid entry (`rewardsApplied === true`, ruling 3); a deleted chore does not count, so an emptied floor reads cleared (ruling 6).
- `settleFloor(project, floorKey, quests, paid, now): FloorSettlement | null`: null when the floor is unknown, not cleared, or already has `clearedAt` (ruling 5). Otherwise: `multiplier` from the day of the LATEST `completedAt` among the floor's paid entries of existing chores (the entry's `dayKey`, else the local day of `completedAt`; never `reviewedAt`; ruling 2), pool through `floorBonusPool` with every existing chore counted once (ruling 4), split through `splitFloorBonus` among the distinct `userId`s of the paid entries with the clearing hero as `lastWorkerId`. `grants` omit heroes whose xp and gp are both 0 (a floor cleared on its last day, x1, has `grants: {}`); AP is never in a grant. `multiplier`, `clearedAt`, `bonusPaidAt` are stamped at `now`. Then it climbs: the roof settled sets `status: "cleared"`, `clearedAt`, `reward.earnedAt`, `finished: true`; any other floor wakes the floor above, and a floor above with no chores left is settled in the same pass (no grants) and the climb goes on, an empty roof finishing the project (ruling 6). `wake` is the highest floor woken and still open (absent when the project finished).
- `questsWokenBy(before, after, quests)`: the chores of every floor whose `wokenAt` was set between two records, stamped with that floor's wake instant (this is how the service gets the quests to save, including past empty floors).
- `rescheduleFloors(project, shares, quests, today, newEndOn)`: uncleared floors respread through `extendWindows` (which throws RangeError for an end before today or too near), the roof taking the last phase's new window; returns the quests that moved with `startsOn = projectStartsOn(window.opensOn)` and `project.dueOn = window.dueOn`. When the LAST PHASE is already cleared, its window cannot carry the roof forward, so the roof gets `{ phaseId: last, opensOn: today, dueOn: newEndOn }` (my call, see concerns).
- `openQuestIds`, `newestCleared`, `withRewardGiven`, `withSeen`, `hasSeen`, `isPaidEntry`: the small pure parts of abandon, markRewardGiven and markSeen.
- Inputs are never mutated (the record and quests are JSON-copied first).

### `src/lib/services/projects/projectService.ts` (new, 194 lines)
`onQuestPaid(quest, at, stores?)`, `onEntryPaid(questId, at, stores?)` (see deviations), `startProject(input, rewardText, stores?)`, `extendProject(newEndOn, today, stores?)`, `abandonProject(stores?)`, `markRewardGiven(stores?)`, `markSeen(heroId, what, stores?)`. The trailing `stores` argument defaults to the live databases (`ProjectStores`: ProjectDb, AchievementDb, QuestLogDb, TempleDb) so the specs hand it the real classes over in-memory storage; the brief's signatures are unchanged for callers.
- Settling order (a crash leaves something retryable, never a double bonus): wake quests, then save the record (the commit point: `clearedAt` is what makes a second call return null), then pay each grant through `applyQuestRewards(heroId, { xp, gp, ap: 0 }, "project:<id>:<floorKey>", at, "Floor bonus: <phase name>")` (the roof is "Floor bonus: The Roof"; one hero's failure is logged and the others are still paid).
- All calls run in turn (a module-level promise chain): two phones paying the last chore at once settle the floor once (a spec proves it).
- `startProject` refuses while `getActive()` answers, builds tower and record BEFORE writing, saves the temple (replaced under `gen-project-<typeId>`), the quests (`set` per id, nothing wiped) and the record; the input's `heroes` go straight into `buildProjectTower`. `abandonProject` saves `abandoned` FIRST (so a half-finished teardown never leaves an active run over missing chores), then removes quests with no paid entry and the temple record; paid chores and all log entries stay. `extendProject` writes quests first, then the record, and nothing at all when the dates are refused.

### `src/lib/services/projects/projectIds.ts` (new, 10 lines, a leaf)
`PROJECT_QUEST_PREFIX` ("pq-") and `isProjectQuestId`. `projectQuests.projectQuestId` now builds from the constant (one-line edit).

### `src/lib/services/quests/QuestCompletionService.ts`
`settleFloorAfterPayment(chore, at)` (try/catch, `debug.warn`, never blocks) called after the payment in `completeQuest`'s paid branch (project quests), `approveCompletion` when `shouldPay` (for `pq-` ids), and `recordBattleCompletion` (see deviations).

### `src/lib/services/projects/projectRecord.ts`
Ruling 13: `const hasDates = Boolean(first && last);` before the `if`.

## Deviations from the brief and context (please read)

1. **A third hook, in `recordBattleCompletion`.** The tower's chores are fought as monster rooms, and a won fight that needs no approval is logged by `recordBattleCompletion` (useBattleOutcome.ts:199), never by `completeQuest`'s paid branch. With only the two hooks the brief names, a floor cleared by battle would never settle. I added the same one-line call there. Drop it if you disagree; the QuestCompletion spec covers it in one test.
2. **The service is imported lazily by `QuestCompletionService`** (`await import(...)` inside the hook), and approvals gate on the id prefix before importing anything. A static import created a load-time cycle: `packCommon -> BackupService -> ... -> QuestCompletionService -> projectService -> packs/projects -> movingOut -> packCommon (half loaded)` made `nearestDifficulty` undefined, and the first spec run died with it. The lazy import also keeps the tower builder out of every plain quest payment, and matches the repo's other cycle-breaking `await import(...)` (importAllTemples, templeRegistry). That is why `projectIds.ts` exists: the approval path needs the prefix check without loading anything.
3. **`onEntryPaid(questId, at)`**: `approveCompletion` has the log entry, not the quest, so the brief's "only for `isProjectQuest(quest)`" is done by reading the chore by id (only for `pq-` ids) and then calling `onQuestPaid`, which checks the link. The hook is still one line at each site.
4. **The spec named in the brief, `tests/unit/QuestCompletionService.spec.ts`, does not exist**; the spec for that service is `tests/unit/QuestCompletion.spec.ts`. I ran that one and added 6 tests to it for the hook (they were written after the hook; I checked they are sensitive by removing the `completeQuest` and `approveCompletion` calls: 2 of the 6 failed, then I restored the file).
5. **`FloorSettlement` has exactly the brief's four fields**; the quests to save come from the extra pure helper `questsWokenBy` (ruling 6 allowed a helper).

## TDD evidence

RED (specs written first, no implementation yet), run from the worktree with `NODE_PATH=$PWD/node_modules/.pnpm/node_modules chemx test <spec>`:
```
tests/unit/projectProgress.spec.ts   ✖ Test suite failed to run   tests/unit/projectProgress.spec.ts:20:8   20 } from "@/lib/services/projects/projectProgress";
tests/unit/projectService.spec.ts    ✖ Test suite failed to run   tests/unit/projectService.spec.ts:23:8   23 } from "@/lib/services/projects/projectService";
```
Intermediate failures I fixed on the way: the module-load cycle above (`TypeError: (0 , packCommon_1.nearestDifficulty) is not a function`, movingOut.ts:31); a spec typing error (`Property 'lastOfType' does not exist on type 'Pick<ProjectDb, ...>'`); and my own wrong roof expectation in the climb test (the 1-day last phase leaves the roof x1, so no roof bonus line; the test now runs a longer project).

GREEN (final runs):
```
chemx test tests/unit/projectProgress.spec.ts   ✔ All tests passed (36 passed)
chemx test tests/unit/projectService.spec.ts    ✔ All tests passed (25 passed)
chemx test tests/unit/QuestCompletion.spec.ts   ✔ All tests passed (57 passed)   (51 before, +6 hook tests)
chemx test tests/unit/projectRecord.spec.ts     ✔ All tests passed (10 passed)
```
Brief's test names are verbatim in the two new specs: "settles a cleared floor", "wakes the next floor when a floor clears", "dates the clear by the claim, not the approval", "ignores a deleted chore", "settles a floor once", "finishes on the roof", "wakes past an empty floor" (ruling 6), "pays each grant through applyQuestRewards", "refuses while one is active", "deletes open project quests and the temple record and sets abandoned", "rewrites uncleared floors' windows and their quests' startsOn and project.dueOn". Also covered: remainder to the hero who cleared last, a team chore counted once, x1 pays nothing but still wakes, held and rejected claims do not count, a full five-floor climb ending on the roof with every bonus line named, two simultaneous payments settling once, a quest of another or abandoned project settling nothing, heroes kept so a child's big chore waits for approval, quests/temples not wiped, reward/credits bookkeeping.

## Files changed
- new: `src/lib/services/projects/projectProgress.ts`, `projectService.ts`, `projectIds.ts`; `tests/unit/projectProgress.spec.ts`, `tests/unit/projectService.spec.ts`
- modified: `src/lib/services/quests/QuestCompletionService.ts`, `src/lib/services/projects/projectQuests.ts` (prefix constant), `src/lib/services/projects/projectRecord.ts` (ruling 13), `tests/unit/QuestCompletion.spec.ts` (mock of projectService + 6 hook tests)

## Self-review
- Compound booleans are named (`isWorthPaying`, `isNewlyWoken`, `canSettle`, `isOpen`, `isToGive`, `hasNoChores`); no function near complexity 12. No hex colours or copy involved (the one in-world string is the bonus line the brief fixed).
- ts-jest type-checks every file it compiles and all passed, but I did not run `chemx typecheck`, lint or the audit (yours).
- Files grew moderately: projectProgress.ts is 279 lines because the extension and reward bookkeeping rules live in it with the settling; I did not split.

## Concerns
1. **Hero walks in a re-run tower.** `startProject` replaces the temple `gen-project-<typeId>`; heroes' saved runs (TempleProgressDb) in the old tower are not cleared by `startProject` or `abandonProject` (the Moving House has `forgetOldHouseWalks` for this). T10 (the tower in play) probably wants to reset them on start.
2. **A floor emptied by deleting its last open chore** (the GM deletes the chore, no payment follows) is only noticed at the next payment of that floor, which never comes. `isFloorCleared` reads it cleared, so T10's arrival wake (or a board refresh) can call `onQuestPaid`-style settling; there is no public "settle this floor now" entry point yet. Also parked: the Boss Key when the key-guard chore was deleted (ruling 12).
3. **Roof window when the last phase is cleared and the end is extended**: ruling 8 says the roof takes the last phase's new window, but a cleared phase keeps its old one, which would leave the roof's due date unextendable. I give the roof `{ opensOn: today, dueOn: newEndOn }` in that case. Your call if you want something else.
4. **Abandon deletes quests that have a held (pending) claim**, since only paid entries protect a chore (ruling 9). The pending log entry then names a missing quest; approving it still pays the entry's own rewards (approval is entry-based) and the project hook finds no quest or no active project and does nothing.
5. **Abandon, start and extend are not transactional** across the databases (a crash between writes can leave partial state); the write orders were chosen to make the partial states benign (see above), not to roll back.
6. **Bonus uses the quest's posted XP and GP**, not what a late claim was actually paid (ruling 4 says "of every existing chore"). A late-reduced chore still counts at full rate in the pool.
7. A `debug.warn` in the hook only prints in dev (the repo's `debug` helper), so a production settle failure is silent.

---

# Task 8 fix round 1

Status: DONE (the four items fixed; all three named specs green). Files touched: `src/lib/services/projects/projectProgress.ts`, `src/lib/services/projects/projectService.ts`, `tests/unit/projectProgress.spec.ts`, `tests/unit/projectService.spec.ts`. `QuestCompletionService.ts` needed no change (see item 1).

## What I changed

1. **A floor that reads cleared but never settled is now retried by anything that asks.**
   - Pure, in `projectProgress.ts`: `settleReady(project, quests, paid, now): ReadySettlement | null` finds every floor that woke, has no `clearedAt` and reads cleared, takes the lowest, settles it with `settleFloor` (which climbs, waking the floor above and settling empty ones), and repeats until none is left. `ReadySettlement extends FloorSettlement` and adds `floors: { floorKey, grants }[]` (each floor settled, lowest first, with its own grants, because the bonus is paid per floor under its own source and label); its `grants` is the hero-by-hero total, `wake` and `finished` are those of the last floor settled. Null for nothing ready, and for a project that is not `active`. The record given is not touched.
   - Service, in `projectService.ts`: `settleReadyFloors(now = new Date(), stores?)` runs the pass on the active project in the existing `inTurn` chain and commits it in the old order (woken quests, then the record, then the bonuses per floor). A second call finds nothing ready, so it is idempotent. Task 10 can call it on arrival and board refresh; it returns the `ReadySettlement` (or null) for whatever it wants to show.
   - The payment hooks: `onQuestPaid` no longer settles only `link.floor`; it runs the same all-floors pass for the quest's running project (`settleAfterPayment` -> `settleAndCommit`), so a payment on any floor retries a stuck one. `QuestCompletionService` keeps calling `onQuestPaid` / `onEntryPaid` (one line each), so no edit there. `onEntryPaid` now also covers a chore that was deleted between its claim and its approval: with no quest to name the project, it runs `settleReadyFloors(new Date())` for the running one. `onQuestPaid` and `onEntryPaid` now return `ReadySettlement | null` (still a `FloorSettlement`).
2. **`rescheduleFloors` validates its dates.** `today` and `newEndOn` must be real days written `YYYY-MM-DD` (regex, then the date is rebuilt and compared, so `2027-02-30` and `2027-13-01` fail as well as `2027-4-8`, `tomorrow`, an empty string and a time suffix); otherwise a `RangeError` ("The new end must be a real day written YYYY-MM-DD, not ...") is thrown before anything is copied or written. `extendProject` inherits it and writes nothing.
3. **`climb` reuses wakeFloor's stamping and skips a settled floor above.** `stampedAwake(floor, now)` is the one place a floor gets `wokenAt` (kept if it had one); `wakeFloor` and `climb` both use it. A floor above with `clearedAt` is passed over untouched (not re-stamped, not named in `wake`) and the climb goes on from it; if that floor is the roof the project finishes, as a settled roof means.
4. **A floor with no chores is stamped `multiplier: 1`.** `bonusOf` returns x1 whenever the floor has no paid work (the only way is no live chores), so the cascade's empty floors, and an empty floor settled directly, carry x1 instead of the window's multiplier. (`bonusOf` lost its now-unused `now` parameter.)

## Covering tests

`tests/unit/projectProgress.spec.ts` (49 tests after step A, 57 now):
- item 3: "wakes past a floor above that is already settled, leaving it as it was"
- item 4: "stamps x1 on a floor with no chores, however early it settles"
- item 2: `refuses an end that is not a real day` (6 cases: `2027-4-8`, `2027-02-30`, `2027-13-01`, `tomorrow`, empty, with a time), `refuses a today that is not a real day` (4 cases), "takes the last day of a leap February as a real day"
- item 1, `describe("settleReady")`: settles every woken floor that reads cleared, lowest first, and climbs (per-floor grants and the total); settles nothing twice; null when nothing is ready; leaves a floor that is still asleep; settles a floor emptied by deleting its last open chore; finishes the project when the woken roof reads cleared; nothing for an abandoned or cleared project; does not touch the record.

`tests/unit/projectService.spec.ts` (31 tests, 6 new):
- "settles a floor whose earlier settling failed on the next payment, wherever it is" (the record save rejects once after the next floor's quests were woken; a payment on a 2F chore then settles 1F, wakes 2F, pays the "Floor bonus: Declutter" lines, and a repeat pays nothing more)
- `describe("settleReadyFloors")`: "settles a floor emptied by deleting its last open chore", "settles a floor once, however often it is asked", "settles nothing while every floor still has a chore to pay, or when no project is running"
- onEntryPaid: "still settles what is ready when the chore that was approved has been deleted"
- extendProject: "refuses a date that is not a real day, and writes nothing"

## Commands and output

From the worktree, `CHEMX_AGENT_ID=@sonnet-pt8 NODE_PATH=$PWD/node_modules/.pnpm/node_modules chemx test <spec>`.

RED, step A (items 2, 3, 4 written against the existing exports):
```
chemx test tests/unit/projectProgress.spec.ts
  ✖ Test Failures (12 failed out of 49)
    ✖ settleFloor › stamps x1 on a floor with no chores, however early it settles   Expected: 1  Received: 2
    ✖ settleFloor › wakes past a floor above that is already settled, leaving it as it was   Expected: "3F"  Received: "2F"
    ✖ rescheduleFloors › refuses an end that is not a real day: "2027-4-8"   Received message: "The new end 2027-4-8 is before 2027-04-08"
    ✖ rescheduleFloors › refuses an end that is not a real day: "2027-13-01"   Received function did not throw
    ...and 8 more
```
RED, step B (settleReady and settleReadyFloors written first):
```
chemx test tests/unit/projectProgress.spec.ts
  ✖ Test suite failed to run   tests/unit/projectProgress.spec.ts:17:3   17   settleReady,
chemx test tests/unit/projectService.spec.ts
  ✖ Test suite failed to run   tests/unit/projectService.spec.ts:16:94   (settleReadyFloors)
    tests/unit/projectService.spec.ts:200:24 - error TS2339: Property 'floors' does not exist on type 'FloorSettlement'.
```
GREEN (final):
```
chemx test tests/unit/projectProgress.spec.ts   ✔ All tests passed (57 passed in 66564ms)
chemx test tests/unit/projectService.spec.ts    ✔ All tests passed (31 passed in 34531ms)
chemx test tests/unit/QuestCompletion.spec.ts   ✔ All tests passed (57 passed in 43371ms)
```
Not run (yours): typecheck, lint, audit. ts-jest type-checks the files it compiles and passed.

## Notes and remaining concerns
- The retry covers the SETTLING (record and wake). If the record saved and the process died before the bonuses were paid, that floor is settled and its bonus is not paid again (unchanged from round 0: pay-after-commit trades a possible missed bonus for never paying twice).
- A retried floor is stamped `clearedAt` / `bonusPaidAt` at the retry's time, but its multiplier still comes from the day the last chore was claimed, so a late retry costs the heroes nothing.
- `settleReadyFloors` pays with `at = now.toISOString()` (only the AP stamp reads it, and AP is 0 in a floor bonus).
- Round 0 concern 2 (a floor emptied by deleting its last open chore) is now handled by `settleReadyFloors`; something still has to call it (Task 10's arrival and board refresh, or any payment).
