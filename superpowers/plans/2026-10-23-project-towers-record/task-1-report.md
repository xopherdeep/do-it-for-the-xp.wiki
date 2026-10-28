# Task 1 report: project quests on the quest schedule (board #1540, @sonnet-pt1)

Status: DONE_WITH_CONCERNS (one edit outside the brief's file list, see Concerns; typecheck not run per house rules)

## What I built

- `src/lib/databases/AchievementDb.ts`: exported `interface ProjectQuestLink { projectId; floor; dueOn /* YYYY-MM-DD */; wokenAt? /* ISO */ }` and `Achievement.project?: ProjectQuestLink`, both with short doc comments.
- `src/lib/engine/quests/QuestSchedule.ts`:
  - `"project"` added to the `QuestScheduleFields` Pick (so `QuestScheduleInput` / `QuestDeadlineFields` carry it).
  - `export const isProjectQuest = (quest: Pick<Achievement, "project">): quest is Achievement & { project: ProjectQuestLink }`.
  - `deadlineDayOf`: a project quest is a one-off (`isOneOff = basicSchedule === "once" || isProjectQuest(quest)`), and its due day comes from a new small helper `oneOffDueDayOf`: `parseLocalDate(quest.project.dueOn)` (from `heroAge.ts`, date-fns only, so the engine does not pull in stores), else the old startsOn rule. The Snooze rule (`snoozedOn` on the due day pushes it one day) still applies after it. `effectiveDeadline` is untouched: it reads `deadlineDayOf` and `dueTimeOn`, so a project quest with `dueByTime: "20:00"` is due at 20:00 on `dueOn` (the Extra Time Power still applies on top).
  - `isQuestActiveOn`: first line `if (isProjectQuest(quest)) return Boolean(quest.project.wokenAt);`, so a project quest ignores `startsOn`/`endsOn`, shows from the moment it wakes and stays active past its due day (so it can go late). Every other quest takes the old rule unchanged.
- `src/lib/services/quests/QuestList.ts` (outside the brief's file list, see Concerns): in `statusOf`, a non-open project quest returns null before the "upcoming one-off task is `later`" rule.
- `tests/unit/QuestScheduleProjectQuests.spec.ts`: 14 tests.

## Caller audit (step 3)

`isQuestActiveOn` is called only inside `QuestSchedule.ts` (`getQuestWindow` L345, `getEffectiveWindow` L386), and every board / progress / sentBack / questRooms read goes through `getEffectiveWindow` or `getQuestWindow`, so they all inherit the new rule; nothing hides a once quest before `startsOn` by another path. `deadlineDayOf` is called only by `effectiveDeadline`. I also read every other `startsOn` use in `src/` (not packs): `QuestList.statusOf` is the one path that goes the other way and would have LEAKED a sleeping project quest (a not-due once quest whose `startsOn` is ahead is listed as "later"), which I fixed. `questRooms.questReturnsAt` loops `getQuestWindow`, so it gives null for a sleeping project quest (correct). The calendar views (`MyCalendar.vue`, `TownHall.ts`) filter on board status `notDue`, so they hide a sleeping one.

## TDD evidence

- RED: `chemx test tests/unit/QuestScheduleProjectQuests.spec.ts` before any source change:
  `✖ Test suite failed to run ... error TS2305: Module '"@/lib/engine/quests/QuestSchedule"' has no exported member 'isProjectQuest'.`
- GREEN: after the implementation: `✔ All tests passed (11 passed in 23175ms)`; after adding the three quest-list tests: `✔ All tests passed (14 passed in 16568ms)`.
- Proof the QuestList fix is load-bearing: with the `isProjectQuest` line in `statusOf` temporarily disabled, `✖ Test Failures (1 failed out of 14) ... the hero's quest list › leaves a project quest out while its floor sleeps, even before its startsOn` (received one row). The line is restored (diff checked).
- Final: `chemx test tests/unit/QuestScheduleProjectQuests.spec.ts tests/unit/QuestSchedule.spec.ts` -> `✔ All tests passed (85 passed in 21567ms)` (the existing QuestSchedule spec stays green).

Spec coverage: hidden while the floor sleeps (before, between and after its dates); woken shows before `startsOn`; woken stays active past `dueOn`; `effectiveDeadline` = `new Date(2027, 3, 9, 20, 0)`; `deadlineDayOf` is the same from any day; overdue flips after 20:00 on `dueOn`; Snooze on the due day still gives a day more; `getEffectiveWindow` null asleep / non-null awake; a once quest without `project` unchanged (hidden before `startsOn`, deadline day = `startsOn`); `isProjectQuest` true/false; `questListFor` leaves a sleeping project quest out even before `startsOn`, lists a woken one as open with `due` = dueOn 20:00, and still lists an ordinary future one-off as "later".

## Files changed

- `/home/xopher/www/x/do-it-for-the-xp/.claude/worktrees/feat+project-towers/src/lib/databases/AchievementDb.ts`
- `/home/xopher/www/x/do-it-for-the-xp/.claude/worktrees/feat+project-towers/src/lib/engine/quests/QuestSchedule.ts`
- `/home/xopher/www/x/do-it-for-the-xp/.claude/worktrees/feat+project-towers/src/lib/services/quests/QuestList.ts`
- `/home/xopher/www/x/do-it-for-the-xp/.claude/worktrees/feat+project-towers/tests/unit/QuestScheduleProjectQuests.spec.ts` (new)

## Self-review

- Names compound booleans (`isOneOff`); `deadlineDayOf` stays small (the project branch moved into `oneOffDueDayOf`); no em dashes; no copy added.
- `AchievementDb.getDefault()` is static: the spec builds `base` with `{ ...AchievementDb.getDefault(), id, basicSchedule, startsOn, dueByTime }` typed `Achievement`.
- The spec's unlinked-once test uses a local-time stamp `"2027-04-03T00:00:00"` (a bare `"2027-04-03"` parses as UTC midnight in the existing `parseDate`, which would shift a day west of UTC); the project tests never read `startsOn`, so they are time-zone proof.
- ts-jest compiles with diagnostics (the RED was a TS2305), so the narrowing in `deadlineDayOf` / `isQuestActiveOn` / `statusOf` type-checked for the files the specs import; `chemx typecheck` was not run (lead gates).

## Concerns

1. `QuestList.ts` is not in the brief's Files list. Reason: the brief asks to confirm no caller leaks the hidden rule, and this one did (a sleeping project quest with a future `startsOn` would show as "later" on the hero's list). The edit is 2 lines plus the import. I did not run `tests/unit/QuestList.spec.ts` (house rule: only named specs); its fixtures hold no project quests, so it should stay green, but the lead's gate should cover it.
2. `packExport.ts:64` strips `createdBy` and `draft` when exporting quests to a pack; it does not strip `project`. Not touched here; a later task that lets project quests reach pack export should drop `project` the same way.
3. The quest form (`useAchievementForm`) was not checked for whether a GM edit of a project quest keeps `project` (setTask spreads the whole record, so storage is fine). Later task, if the Compendium shows project quests.
4. `isQuestActiveOn` for a woken project quest ignores `endsOn` (as the brief says); a project quest's end is its tower, not a date.

## Follow-up run (lead's request): the spec covering QuestList.ts

- `chemx test tests/unit/QuestList.spec.ts` -> `✔ All tests passed (32 passed in 14212ms)`. The `isProjectQuest` guard in `QuestList.statusOf` breaks nothing there, so concern 1's "not run" is closed; no fix was needed.
