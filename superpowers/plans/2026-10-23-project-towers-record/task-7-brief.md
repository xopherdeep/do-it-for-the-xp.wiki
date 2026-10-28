### Task 7: The project record and its store

**Files:**
- Create: `src/lib/services/projects/projectRecord.ts`, `src/lib/databases/ProjectDb.ts`
- Modify: `src/lib/services/core/BackupService.ts` (`BACKUP_STORES`, L112)
- Test: `tests/unit/projectRecord.spec.ts`, `tests/unit/ProjectDb.spec.ts`

**Interfaces:**
- Produces:
  - `interface ProjectFloor { floorKey: string; phaseId: string; window: PhaseWindow; questIds: string[]; wokenAt?: string; clearedAt?: string; multiplier?: number; bonusPaidAt?: string }`
  - `interface ProjectRecord { id: string; typeId: ProjectTypeId; templeId: string; status: "active" | "cleared" | "abandoned"; startOn: string; endOn: string; house: ProjectHouse; floors: ProjectFloor[]; chores: ProjectChore[]; reward: { text: string; earnedAt?: string; givenAt?: string; seenBy: string[] }; creditsSeenBy: string[]; clearedAt?: string }`
  - `newProjectRecord(tower: ProjectTower, input: ProjectTowerInput, rewardText: string): ProjectRecord` (1F's `wokenAt` = now)
  - `class ProjectDb extends DbStorageApi` with `getActive(): Promise<ProjectRecord | null>`, `getAll(): Promise<ProjectRecord[]>`, `save(record: ProjectRecord): Promise<void>`, `lastOfType(typeId): Promise<ProjectRecord | null>` (latest `cleared`); store `"__projects"`; `getProjectDb()`
- [ ] **Step 1: Write the failing tests**: `newProjectRecord` copies the tower's floors and windows, marks 1F woken, status `active`, `reward.seenBy` and `creditsSeenBy` empty; `ProjectDb` round-trips a record, `getActive` returns only the `active` one, `lastOfType` the newest cleared run of a type; `BACKUP_STORES` contains `"__projects"`.
- [ ] **Step 2: Run** both specs. Expected: FAIL.
- [ ] **Step 3: Implement** following `FamilySettingsDb.ts`'s pattern (Storage with `driverOrder: [Drivers.IndexedDB, Drivers.LocalStorage]`, lazy singleton).
- [ ] **Step 4: Run** both specs and `tests/unit/BackupService.spec.ts`. Expected: PASS.
- [ ] **Step 5: Lead commits** `feat(projects): the project record and the __projects store`.

