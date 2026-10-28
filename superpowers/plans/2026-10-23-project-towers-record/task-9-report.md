# Task 9 report: the Start a Project wizard

Status: DONE_WITH_CONCERNS (concerns below are decisions for the lead, none blocks the gate).

## What I built

- `src/lib/services/projects/projectWizard.ts` (pure, no Vue, no storage): `ProjectDraft`, `PROJECT_WIZARD_STEPS` (ids `type | house | chores | dates | build`), `projectWizardSteps(voice, todayOf)` (the same steps in a voice and on the wizard's own clock; the constant is the adventure voice on the real clock), `newProjectDraft(today)`, `projectIdOf(typeId, startOn)` (ruling 1), `withType`, `withHouse`, the list edits (`renameChore`, `resizeChore`, `reassignChore`, `addChore`, `dropChore`, `choresOfPhase`), `towerInputOf`, and the small readers the modal needs (`heroesFrom`, `whoLabel`, `windowLines`, `dayText`, `isRerun`, `isRealDay`, `roomCount`, `draftType`, `projectTypeIcon`).
- `src/app/SideMenu/XpSettings/components/XpProjectWizardModal.vue` (+ sibling `_XpProjectWizardModal.scss`): thin `<script setup>` modal on `XpWizardShell`. Type cards; house (rooms stepper / checkboxes mirrored from the Moving House dialog, plus the basement tick); chores grouped by floor with the roof's finale last (name input, Fibonacci slider, assignee chip, drop, "Add a chore" per floor); dates (each floor's days above, end date and family reward in the bottom bar); build summary. Build calls `startProject` once and closes. With a project running it shows "Finish or abandon <tower name> first." and no Build/Next.
- `src/lib/services/copy/catalog/projectWizard.ts` (+ registered in `catalog/index.ts`): all visible copy, three voices for the guides, problems, rerun note, summary and toasts; no em dashes (the spec checks it).
- `PacksSettings.vue`: a "Family projects" card right after the Moving House card, opened through the same `openBuilder` (behind `allowedToManagePacks()`), which now takes `"moving" | "home" | "project"`. The Moving House card and its flow are unchanged.
- Rulings: 1 `projectIdOf`; 2 the family's heroes (`PackHero[]` via `heroesFrom(userStore.usersAz)`, `heroBandFor`) go to the suggestions, the re-run AND `ProjectTowerInput.heroes`; 3 every chore and the house are fresh copies; 4 `WHOLE_HOUSE_ID` is exported from `projectChores.ts` (and so is a new `rehomeChores`, see below), the draft re-homes a re-run, the finale stays on the roof; 5 every phase including the last needs a chore, the finale is not counted; 6 `startOn` is today, `endOn` must be a real `YYYY-MM-DD` (`isRealDay`, round trip through `dateKey`) before `minimumEndOn` is asked, the message names the earliest date; 7 reward text is asked on the **dates** step (see below); 8 the slider is an index over `FIBONACCI_STEPS` (no copy of the steps), edits snap with `nearestDifficulty`, reassigning keeps the size; 9 the blocked line uses the active project's tower name (falls back to the record id for a type this build does not know); 10 copy in the catalogue, no hex literals, controls at the bottom; 11 the Packs entry beside the Moving House one; 12 `projectProgress.ts` names `isRunning`; 13 the modal reads `getProjectDb().getActive()` on open, `startProject` only guards.

### Which step asks the reward text

The **dates** step (as the spec's step 4 reads: "the end date and the family reward"). Its rule is `rewardText.trim() !== ""`, after the date rules. Build is the shell's last-step verb, which needs every step valid (`isReady`), so Build is blocked while the reward is empty and the "why" line says so. The `build` step is the summary and is valid once a type is chosen.

## Choices worth a look

- **Chores are filled when a type is chosen and again when the rooms change** (rooms before chores in the flow). `withHouse` rebuilds only when the room ids changed (a basement tick leaves the edited list alone). Going back to change the rooms therefore replaces edits made on the chores step; a re-run rebuilds from the last run so a room that comes back gets its chores back.
- A last run that no longer fits the type (no chores, a floor the type lost, not exactly one finale) is not used; the suggestions fill in. Otherwise `checkChores` in the builder would throw at Build.
- `rehomeChores(chores, house)` now lives in `projectChores.ts` and `projectTower.ts`'s private `rehomed` calls it, so the wizard and the builder share one rule and one id (`WHOLE_HOUSE_ID`) instead of a second copy. Behaviour of the builder is unchanged (`projectTower.spec.ts` green).
- The `chores` step also refuses a chore with a blank name ("Every beast needs a name"); a nameless quest would otherwise be built. Names are trimmed in `towerInputOf`.
- `endOn` for a chosen type is `today + defaultDays` days, literally as the brief says (so a 14-day type ends on the 15th calendar day counting today). If the lead wants it inclusive, it is `defaultDays - 1` in one line (`endOnFor`).

## TDD evidence

RED (specs first, before any implementation):

```
$ NODE_PATH=$PWD/node_modules/.pnpm/node_modules chemx test tests/unit/projectWizard.spec.ts
  ✖ Test Failures (1 failed out of 1)
    ✖ Test suite failed to run
      tests/unit/projectWizard.spec.ts:16:3 - error TS2305: Module '"@/lib/services/projects/projectChores"' has no exported member 'rehomeChores'.

$ NODE_PATH=$PWD/node_modules/.pnpm/node_modules chemx test tests/unit/XpProjectWizardModal.spec.ts
  ✖ Test Failures (1 failed out of 1)
    ✖ Test suite failed to run
      Could not locate module @/app/SideMenu/XpSettings/components/XpProjectWizardModal.vue
```

GREEN, in the order it happened:

```
projectWizard.spec.ts            ✔ All tests passed (59 passed)   first run after the module and the catalogue existed
XpProjectWizardModal.spec.ts     1 failed of 21: "tells the Game Master the list came from the last run"
                                 (my fixture gave the last run no chores; the rule rejects an empty run on purpose,
                                 so I fixed the fixture and added a test that an empty run falls back to suggestions)
XpProjectWizardModal.spec.ts + projectWizard.spec.ts   ✔ All tests passed (22 and 61)
related: projectProgress, projectChores, projectTower, voices   ✔ All tests passed (430 passed)   after the three edits to existing files + the catalogue
after the compaction refactor, the two wizard specs        ✔ All tests passed (88 passed in 50084ms)
final run, after the last edit (the `setRooms` typing change):
  NODE_PATH=$PWD/node_modules/.pnpm/node_modules chemx test tests/unit/XpProjectWizardModal.spec.ts tests/unit/projectWizard.spec.ts \
    tests/unit/projectProgress.spec.ts tests/unit/projectChores.spec.ts tests/unit/projectTower.spec.ts tests/unit/voices.spec.ts
  ✔ All tests passed (518 passed in 76817ms)
```

`chemx check` (the read-only one-file audit, not the repo gate) reports 0 hazards for `projectWizard.ts`, `XpProjectWizardModal.vue` (462 lines, under the 500 line budget), the catalogue file, `PacksSettings.vue` and `projectProgress.ts`. I did not run typecheck, lint, verify or a build, as instructed.

## Files

Created: `src/lib/services/projects/projectWizard.ts`, `src/app/SideMenu/XpSettings/components/XpProjectWizardModal.vue`, `src/app/SideMenu/XpSettings/components/_XpProjectWizardModal.scss`, `src/lib/services/copy/catalog/projectWizard.ts`, `tests/unit/projectWizard.spec.ts`, `tests/unit/XpProjectWizardModal.spec.ts`.
Modified: `src/lib/services/copy/catalog/index.ts` (register the file), `src/lib/services/projects/projectChores.ts` (export `WHOLE_HOUSE_ID`, new `rehomeChores`), `src/lib/services/projects/projectTower.ts` (use them, drop its own `"house"` constant), `src/lib/services/projects/projectProgress.ts` (`isRunning`, ruling 12), `src/app/SideMenu/XpSettings/components/PacksSettings.vue` (the card, `showProject`, `openBuilder("project")`).

## Self-review

- Rules are in the pure module; the modal only holds the draft, the opening reads (`getActive`, each type's `lastOfType`, once, so a tap on a type needs no wait; a failed read reads as nothing, and `startProject` still refuses while one runs) and the step bodies. Every edit returns a new draft; the type's data and the last run are never mutated (specs check JSON before and after).
- Compound conditions are named; every function is small. `VERDICTS` is a table, not an if-chain.
- The slider thumb always matches the draft: it is an index over the six steps, so a drag can never rest between two sizes.
- Build is single-flight (`isBuilding`, plus the shell's `busy`); a failure toasts and stays open.
- Opening ticket guards a slow read from an earlier open overwriting a later one.

## Concerns

1. **Floors question not asked.** The spec says the house step reuses "rooms, floors and basement" from the Moving House dialog, but `ProjectHouse` (Task 4) holds only `rooms` and `basement`, so the wizard asks rooms and basement. A floors question would need a field on `ProjectHouse` and the builder to read it.
2. **Mirrored, not shared.** The rooms markup is mirrored in the new modal rather than lifted out of `MovingHouseModal.vue`: that dialog's markup carries e2e hooks (`data-cy`), `moving-*` scoped styles and hex colours that the ratchet counts, so lifting it would have touched a file this task should leave alone.
3. **Sibling SCSS file** is not in the brief's file list. It follows the repo convention (`_XpQuestWizardModal.scss`) and keeps the `.vue` under the audit's 500 line budget; say so if you would rather have inline styles.
4. **Edits are replaced when the rooms change** (see above). Acceptable because rooms come before chores, but a GM who goes back loses their chores-step edits.
5. **"Add a chore" per floor** sits at the end of each floor's group in the scrolling list (a per-floor control cannot live in the bottom bar); the end date and the reward are in the bottom bar.
6. `PacksSettings.vue` has no spec; the wiring is a card and three assignments in `openBuilder`.
7. Not run by instruction: typecheck, lint, build, the full suite. The `.vue` types (`Object.values(PROJECT_TYPES)`, `Partial<Record<...>>` for the last runs, slot typing for `above-nav`) are the likeliest places for a typecheck note.
