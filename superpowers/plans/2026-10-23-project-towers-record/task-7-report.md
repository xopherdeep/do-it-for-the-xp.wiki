# Task 7 report: the project record and its store (board #1546, @sonnet-pt7)

Status: DONE_WITH_CONCERNS (one scope extension, below).

## What I built

- `src/lib/services/projects/projectRecord.ts` (pure): `ProjectStatus`, `ProjectFloor`, `ProjectReward`, `ProjectRecord` exactly as the brief's interfaces, and `newProjectRecord(tower, input, rewardText)`.
  - `id` = `input.projectId`, `typeId` = `input.type.id`, `templeId` = `tower.record.id`, `status: "active"`, `startOn` = first window's `opensOn`, `endOn` = last window's `dueOn`.
  - `floors` copy the tower's floors (floorKey, phaseId, window, questIds), bottom to top, roof last; only the first (1F) floor carries `wokenAt` = `input.now.toISOString()`, the same instant `questOf` writes on the 1F quests.
  - `house`, `chores`, every window and every questIds array are copies (the record outlives the wizard's answers; editing it cannot reach the tower or input).
  - `reward = { text, seenBy: [] }`, `creditsSeenBy = []`; no `clearedAt`, `multiplier`, `bonusPaidAt`.
  - Throws "The project has no dates for its phases" for an input with no windows (cannot happen after `buildProjectTower`, which throws first; guards direct callers).
- `src/lib/databases/ProjectDb.ts`: `projectStorage` (`new Storage({ name: "__projects", driverOrder: [IndexedDB, LocalStorage] })`), `class ProjectDb extends DbStorageApi`, `getProjectDb()` lazy singleton, default export, following `FamilySettingsDb.ts`. Records keyed by `id`.
  - `getAll()` reads every key and keeps only values that are objects with string `id` and `status` (null/garbage/arrays skipped).
  - `getActive()` = the `active` record; with two, the newest by `startOn` (pinned by a test).
  - `lastOfType(typeId)` = newest `cleared` record of the type by `clearedAt` (a cleared record with no `clearedAt` sorts behind dated ones).
  - Ties in either are broken by the later `id`, so the answer never depends on the storage's key order (two types can start on the same day: `moving-out-2027-04-03` vs `spring-cleaning-2027-04-03`).
  - `save(record)` = `set(record.id, record)` (base class flattens through JSON, so the store keeps its own copy and emits the record-written signal).
- `src/lib/services/core/BackupService.ts`: imported `projectStorage`, added `{ name: "__projects", label: "Projects", storage: projectStorage }` right after `__templeProgress` (after `__temples` and `__achievements` it points at, before the logs), and extended the order comment.
- `src/lib/services/sync/syncScopes.ts`: added `{ store: "__projects", scope: "family" }` in the same position (see Concerns).

## Specs

- New: `tests/unit/projectRecord.spec.ts` (10 tests), `tests/unit/ProjectDb.spec.ts` (17 tests: fake in-memory storage like `FamilyEventsDb.spec.ts`; round trip, replace on same id, stored copy, junk skipped, getActive incl. two-active pin and same-day tie, lastOfType incl. by-clearing-not-start, ignores active/abandoned/other types, null; `_config.name` is `__projects`, singleton; BACKUP_STORES line, storage identity, order after temples and quests).
- Updated: `tests/unit/BackupService.spec.ts` (mock for ProjectDb, import, `__projects` in the expected order, storage-on-its-line assertion), `tests/unit/syncScopes.spec.ts` (`__projects: "family"`).

## TDD evidence

RED (before any source existed), `NODE_PATH=$PWD/node_modules/.pnpm/node_modules chemx test tests/unit/projectRecord.spec.ts`:
```
✖ Test suite failed to run
  tests/unit/projectRecord.spec.ts:6:54
  6 import { newProjectRecord, type ProjectRecord } from "@/lib/services/projects/projectRecord";
```
and `tests/unit/ProjectDb.spec.ts`:
```
tests/unit/ProjectDb.spec.ts:7:50 - error TS2307: Cannot find module '@/lib/services/projects/projectRecord' or its corresponding type declarations.
```
(BackupService.spec and syncScopes.spec were edited to expect `__projects` at the same time; they would fail on the missing module / order until the source landed.)

GREEN (same command per spec):
```
projectRecord  ✔ All tests passed (10 passed in 15432ms)
ProjectDb      ✔ All tests passed (17 passed in 12181ms)
BackupService  ✔ All tests passed (76 passed in 12222ms)
syncScopes     ✔ All tests passed (8 passed in 12653ms)
```

## Files changed

- Created: `src/lib/services/projects/projectRecord.ts`, `src/lib/databases/ProjectDb.ts`, `tests/unit/projectRecord.spec.ts`, `tests/unit/ProjectDb.spec.ts`
- Modified: `src/lib/services/core/BackupService.ts`, `src/lib/services/sync/syncScopes.ts`, `tests/unit/BackupService.spec.ts`, `tests/unit/syncScopes.spec.ts`

No git changes made; locks released; board comment posted on #1546 (not marked done).

## Self-review

- Compound booleans are named (`isObject`, `hasIdAndStatus`, `isGroundFloor`); functions are small; comments say why.
- `ProjectDb.getAll` overrides the base's `Promise<any[]>` with `Promise<ProjectRecord[]>` and calls `super.getAll()`; target is `esnext`, so async `super` is fine. I did not run typecheck (house rule), so the lead's gate is the first tsc look at: the override, `(isObject ? value : {}) as Partial<ProjectRecord>`, and the spec's `(record.house.rooms as Record<string, number>).kitchen = 99`.
- No copy strings added (no in-world text), no hex literals, no em dashes.

## Concerns

1. Scope extension: adding a store to `BACKUP_STORES` breaks `tests/unit/syncScopes.spec.ts` ("lists every backup store but Settings") unless `SYNC_STORES` has a rule for it, so I added `{ store: "__projects", scope: "family" }` to `src/lib/services/sync/syncScopes.ts` and the matching line in the spec. "family" matches `__temples` / `__packs` (a project is the whole family's, not one hero's). Effect: Family Sync will carry project records once its paired phones are on a version that knows the store. If you would rather keep projects out of sync for now, the alternative is excluding `__projects` in both lists, but the spec's current rule ("every backup store but Settings") then needs a second exception; I judged the family rule the smaller and more honest change. Please confirm.
2. I ran only the four specs named or created. Other specs import the real `BACKUP_STORES` (`StarterWorld.spec`, `FamilyEventsDb.spec`, `HeroDeviceDb.spec`, `syncStore.spec` area); none enumerate the store names (grep for `__latePenalties` / `__packs` in tests finds only BackupService and syncScopes specs), so I expect them unaffected, but they are for the lead's gate.
3. `ProjectDb` writes through `DbStorageApi.set`, which emits `emitRecordWritten` for the store; since `__projects` is now a synced store, saves will be announced to Family Sync (intended).
