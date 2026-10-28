### Task 6: The tower builder

**Files:**
- Create: `src/lib/services/projects/projectTower.ts`, `src/lib/services/projects/towerRecord.ts`, `src/lib/services/projects/projectQuests.ts`
- Test: `tests/unit/projectTower.spec.ts`, `tests/unit/projectQuests.spec.ts`

**Interfaces:**
- Consumes: Tasks 1-5; `planHouse`, `HouseCell`, `PlacedCell` (`packs/movingTemple/housePlanner.ts`, `houseRooms.ts`); `solveTemple` (`templeSolver.ts`), `auditTemple` (`templeAudit.ts`); `rewardsFor`.
- Produces:
  - `PROJECT_DUE_TIME = "20:00"`, `projectQuestId(projectId: string, choreId: string): string` (`pq-<projectId>-<choreId>`)
  - `towerFloorKeys(phaseCount: number): string[]` (`["1F", ..., "<n>F", "RF"]`)
  - `interface ProjectTowerInput { projectId: string; type: ProjectType; house: ProjectHouse; chores: readonly ProjectChore[]; windows: readonly PhaseWindow[]; now: Date }`
  - `interface ProjectTower { record: TempleInterface; quests: Achievement[]; floors: { floorKey: string; phaseId: string; window: PhaseWindow; questIds: string[] }[] }`
  - `buildProjectTower(input: ProjectTowerInput): ProjectTower`
  - `questsForProject(input: ProjectTowerInput, floorOf: (phaseId: string) => string): Achievement[]`

- [ ] **Step 1: Write the failing tests**
  - `projectQuests`: a chore becomes a quest with id `pq-<projectId>-<choreId>`, `basicSchedule: "once"`, `startsOn` = its window's `opensOn`, `dueByTime: "20:00"`, `project: { projectId, floor, dueOn }` with no `wokenAt` (1F quests get `wokenAt` = `now`), `assignee` = the chore's, `type` `"collaborate"` when more than one assignee else `"individual"`, rewards `rewardsFor(difficulty)`, `adventureType: "beast"`, `requiresApproval` for a kid chore of difficulty 5+.
  - `projectTower`, `it.each` over a matrix of both types × room sets (Moving House fixtures' `ROOM_SETS` minus "nothing ticked") × families (`tests/unit/movingHouseFixtures.ts`): the record's id is `gen-project-<typeId>`, `generated: true`, `element` from the type; its floors are `towerFloorKeys(phases)`; every chore's quest id sits in exactly one room's `content.questIds` on its phase's floor; the phase's biggest chore holds the floor's boss room (`type: "boss"`, no `lockOnEnter`, no locked sides); each non-roof floor has one `stairs-up` with `content.locked: 'floorCleared'` and `targetLevel` the next floor, whose arrival cell sits at the same row and column; the roof holds only its arrival and the finale; the entrance is on 1F; `solveTemple(record.dungeonLayout)` is solvable with no reasons and `auditTemple(record).passed` is true.
- [ ] **Step 2: Run** both specs. Expected: FAIL.
- [ ] **Step 3: Implement.** Plan floor by floor with `planHouse(cells, seed)` on a one-floor cell list (1F: an `entrance` cell; upper floors and the roof: a `stairsDown` arrival cell pinned with `at` to the floor below's stairs-up position), one `quest` cell per room that has chores in the phase, the boss chore's room, and a `stairsUp` cell hung off the boss room. `towerRecord.ts` writes the placed cells as rooms under the tower's floor keys (it does not reuse `houseRecord.ts`, whose rooms carry the Old House's keys and van). The seed is `project:<projectId>`. A throw from the planner propagates with the floor named.
- [ ] **Step 4: Run** both specs. Expected: PASS.
- [ ] **Step 5: Lead commits** `feat(projects): build a project tower: a floor per phase, the roof, its quests`.

