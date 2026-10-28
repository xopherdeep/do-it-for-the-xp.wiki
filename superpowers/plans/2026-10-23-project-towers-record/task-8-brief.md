### Task 8: Floors clear, pay, and wake the next

**Files:**
- Create: `src/lib/services/projects/projectProgress.ts` (pure), `src/lib/services/projects/projectService.ts` (commits)
- Modify: `src/lib/services/quests/QuestCompletionService.ts` (`completeQuest` paid branch ~L165, `approveCompletion` ~L223)
- Test: `tests/unit/projectProgress.spec.ts`, `tests/unit/projectService.spec.ts`

**Interfaces:**
- Consumes: Tasks 3, 6, 7; `QuestLogEntry` (`QuestLogDb.ts`); `applyQuestRewards(userId, rewards, source, at?, label?)`.
- Produces:
  - `wakeFloor(project: ProjectRecord, floorKey: string, quests: readonly Achievement[], now: Date): { project: ProjectRecord; quests: Achievement[] }` (sets `floor.wokenAt` and each quest's `project.wokenAt`; returns unchanged copies when already woken)
  - `isFloorCleared(floor: ProjectFloor, quests: readonly Achievement[], paid: readonly QuestLogEntry[]): boolean` (every floor quest that still exists has a paid entry)
  - `interface FloorSettlement { project: ProjectRecord; grants: Record<string, { xp: number; gp: number }>; wake?: string; finished: boolean }`
  - `settleFloor(project: ProjectRecord, floorKey: string, quests: readonly Achievement[], paid: readonly QuestLogEntry[], now: Date): FloorSettlement | null` (null when the floor is not cleared or already settled)
  - `onQuestPaid(quest: Achievement, at: string): Promise<FloorSettlement | null>` in `projectService.ts`; also `startProject(input: ProjectTowerInput, rewardText: string): Promise<ProjectRecord>`, `extendProject(newEndOn: string, today: string): Promise<ProjectRecord>`, `abandonProject(): Promise<void>`, `markRewardGiven(): Promise<void>`, `markSeen(heroId: string, what: "reward" | "credits"): Promise<void>`
- [ ] **Step 1: Write the failing tests** (`projectProgress`):
  - "settles a cleared floor": 1F with two chores paid on 2027-04-04 in a 2027-04-03..06 window → `multiplier` 2, `clearedAt` set, grants split evenly between the two workers, `wake` "2F".
  - "wakes the next floor when a floor clears": the settlement's project has 2F `wokenAt` set and `onQuestPaid` saves 2F's quests with `project.wokenAt`.
  - "dates the clear by the claim, not the approval": the last chore's entry has `completedAt` 2027-04-05 and `reviewedAt` 2027-04-08 → multiplier 1.5.
  - "ignores a deleted chore": a floor quest id with no quest record does not block the clear.
  - "settles a floor once": a second `settleFloor` on a settled floor returns null.
  - "finishes on the roof": settling RF sets `status: "cleared"`, `clearedAt`, `reward.earnedAt`, `finished: true`.
  - `projectService` (with in-memory DB fakes): `onQuestPaid` pays each grant through `applyQuestRewards(heroId, { xp, gp, ap: 0 }, "project:<id>:<floor>", at, "Floor bonus: <phase name>")`; `startProject` refuses while one is active; `abandonProject` deletes open project quests and the temple record and sets `abandoned`; `extendProject` rewrites uncleared floors' windows and their quests' `startsOn` and `project.dueOn`.
- [ ] **Step 2: Run** both specs. Expected: FAIL.
- [ ] **Step 3: Implement.** In `QuestCompletionService`, call `onQuestPaid(quest, at)` right after rewards are applied in `completeQuest`'s paid branch and in `approveCompletion` when `shouldPay`, only for `isProjectQuest(quest)`; a failure is caught and logged with `debug.warn`, never blocking the payment.
- [ ] **Step 4: Run** both specs plus `tests/unit/QuestCompletionService.spec.ts`. Expected: PASS.
- [ ] **Step 5: Lead commits** `feat(projects): floors settle on payment: the shared bonus, the next floor wakes, the roof finishes`.

