### Task 9: The Start a Project wizard

**Files:**
- Create: `src/lib/services/projects/projectWizard.ts`, `src/app/SideMenu/XpSettings/components/XpProjectWizardModal.vue`
- Modify: `src/app/SideMenu/XpSettings/components/PacksSettings.vue` (an entry beside `openBuilder("moving")`, L106, behind `allowedToManagePacks()`)
- Test: `tests/unit/projectWizard.spec.ts`, `tests/unit/XpProjectWizardModal.spec.ts`

**Interfaces:**
- Consumes: `XpWizardShell` (`src/components/organisms/WizardShell/XpWizardShell.vue`, props `steps`, `draft`, slots per step id), `WizardStep<Draft>` (`src/lib/services/wizard/wizardSteps.ts`); Tasks 2-4, 8.
- Produces: `interface ProjectDraft { typeId?: ProjectTypeId; house: ProjectHouse; chores: ProjectChore[]; endOn: string; rewardText: string }`; `PROJECT_WIZARD_STEPS: readonly WizardStep<ProjectDraft>[]` with ids `"type" | "house" | "chores" | "dates" | "build"`; `newProjectDraft(today: string): ProjectDraft`.
- [ ] **Step 1: Write the failing tests**: `type` is valid only with a type chosen; `house` needs at least one room; `chores` needs at least one chore in every phase and names the empty phase in its message; `dates` refuses an `endOn` before `minimumEndOn(phases, today)` with a message naming that date; choosing a type sets `endOn` to today + `defaultDays` and fills `chores` from `suggestChores` (or `choresFromLastRun` when `ProjectDb.lastOfType` has a run); the modal's Build calls `startProject` once and closes; a second active project shows "Finish or abandon <name> first" and no Build.
- [ ] **Step 2: Run** both specs. Expected: FAIL.
- [ ] **Step 3: Implement.** The house step reuses the Moving House dialog's rooms markup (`MovingHouseModal.vue` L40-77) as a small shared component if it lifts cleanly, else mirrors it. The chores step groups by phase, each row editable (name, size slider, assignee chip) with "Add a chore" per phase. Copy in the catalogue, three voices.
- [ ] **Step 4: Run** both specs. Expected: PASS.
- [ ] **Step 5: Lead commits** `feat(projects): the Start a Project wizard`.

