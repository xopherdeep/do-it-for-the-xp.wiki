### Task 3: Schedule and floor bonus math

**Files:**
- Create: `src/lib/services/projects/projectSchedule.ts`, `src/lib/services/projects/floorBonus.ts`
- Test: `tests/unit/projectSchedule.spec.ts`, `tests/unit/floorBonus.spec.ts`

**Interfaces:**
- Produces:
  - `interface PhaseWindow { phaseId: string; opensOn: string; dueOn: string }` (YYYY-MM-DD, both inclusive)
  - `phaseWindows(phases: readonly { id: string; share: number }[], startOn: string, endOn: string): PhaseWindow[]`
  - `minimumEndOn(phaseCount: number, startOn: string): string` (the start plus `phaseCount - 1` days)
  - `extendWindows(windows: readonly PhaseWindow[], shares: Readonly<Record<string, number>>, clearedIds: ReadonlySet<string>, today: string, newEndOn: string): PhaseWindow[]` (throws `RangeError` when `newEndOn` is before `today` or too close for the uncleared phases)
  - `ROOF_PHASE_ID = "roof"`; the roof's window is the last phase's window
  - `floorMultiplier(window: PhaseWindow, clearedOn: string): number`
  - `floorBonusPool(quests: readonly { xp: number; gp: number }[], multiplier: number): { xp: number; gp: number }` (floors `(m - 1) * sum`)
  - `splitFloorBonus(pool: { xp: number; gp: number }, workerIds: readonly string[], lastWorkerId: string): Record<string, { xp: number; gp: number }>`

- [ ] **Step 1: Write the failing tests**
  - `phaseWindows(SPRING_SHARES, "2027-04-03", "2027-04-16")` (14 days, shares 0.3/0.4/0.2/0.1) gives day counts `[4, 6, 3, 1]` (cumulative share × total, rounded, each at least 1 day), the first opening 2027-04-03, each next opening the day after the previous `dueOn`, the last `dueOn` 2027-04-16.
  - 4 phases from 2027-04-03 ending 2027-04-04 throws `RangeError`; `minimumEndOn(4, "2027-04-03")` is "2027-04-06".
  - `extendWindows`: with phase 1 cleared, moving the end to 2027-04-23 on 2027-04-08 keeps phase 1's window and spreads the other three from 2027-04-08 to 2027-04-23 by their shares (renormalised); a new end before today throws.
  - `floorMultiplier({opensOn: "2027-04-03", dueOn: "2027-04-06"}, x)` (4 days): "2027-04-06" → 1, "2027-04-05" → 1.5, "2027-04-04" → 2, "2027-04-03" → 2, "2027-04-08" (late) → 1.
  - `floorBonusPool([{xp: 300, gp: 30}, {xp: 500, gp: 50}], 1.5)` → `{xp: 400, gp: 40}`.
  - `splitFloorBonus({xp: 400, gp: 41}, ["a", "b", "c"], "b")` → a `{133, 13}`, b `{134, 15}`, c `{133, 13}`.
- [ ] **Step 2: Run** both specs. Expected: FAIL.
- [ ] **Step 3: Implement.** Dates are local calendar days (`dateKey`, `parseLocalDate` from `packCommon.ts`); `floorMultiplier = round1(1 + clamp(daysEarly / (phaseDays / 2), 0, 1))` where `phaseDays = dueOn - opensOn + 1` and `daysEarly = dueOn - clearedOn` in whole days.
- [ ] **Step 4: Run** both specs. Expected: PASS.
- [ ] **Step 5: Lead commits** `feat(projects): phase windows, extend, and the floor bonus`.

