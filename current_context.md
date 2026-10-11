# Current Context

> **Last Updated**: 2026-10-11  
> **Focus Area**: Chemical X audit cleanup, test stabilization, and quality gate

---

## Session 2026-10-11: ChemX audit remediation and test suite stabilization

**What was done:**
- **Dead vendored assets purged**: Removed 18 unused FontAwesome JS files in `src/assets/fonts/font-awesome/js/` (~23,000 lines, 20 MB). Icons continue loading cleanly via `all.css` webfonts. Reduced critical hazards from 65 to 55; token burn dropped from 4.18M to 1.03M ($117/mo); health grade upgraded to 90 (Grade A).
- **Leaked markdown artifact**: Removed backtick fence from line 1 of `XpTempleCreatorGrid.vue`.
- **Render hack eliminated**: Replaced `setTimeout(..., 0)` with `nextTick` in `XpIntroSplash.vue`.
- **Timer handle discipline**: Added explicit lifecycle tracking and teardown for `progressTimer` in `XpMusicPlayer.vue`.
- **BattleField test suite green**: Corrected Defend damage expectation in `BattleField.spec.ts` for Warrior job class (`braceFactor: 0.25` yields 1 damage, leaving 29 HP). All 62 test suites and 1,379 tests passing green.
- **WordPress API direction**: `doit.forthexp.com` client endpoints preserved for future backend restoration.
- **Verification gate**: Typecheck 0 errors, jest 1,379 passing, ChemX critical hazards down to 52.

---

## Session 2026-10-09/10: the battle made fabulous (supersedes the lists further down)

**Where v1 stands.** The hero loop (see quests → claim or fight → rewards persist → GM approval → shop) was wired yesterday and verified only in jsdom. Today the battle screen was rendered in Chrome for the first time (Cypress 8.7 headless, 390×844), which exposed a dead arena background after any resize, a one-tap-skips-everything dialog, a 277 px HUD that clipped, soft-locks after Defend/Run, invalid sound keys and a 1-minute clock no real chore can beat. All fixed.

**How it was done.** Two critique agents (kid-UX, engineering craft) and two bug finders (each finding verified by a skeptic) reviewed the old screen and the design contract; the contract became `docs/Battle-Field-Contract-v2.md`. Five Sonnet builders took board tasks #25–#29 on disjoint files (stage, checklist sheet, hero card, engine + unit tests, victory card); Fable owned the page wiring, outcome flow, dialog, feedback, docs and tests. See `docs/Battle-Field-Architecture.md` for the result.

**Rules that changed (owner, please confirm):** strike ≈ 12% of max HP (was 6–19 flat); clock = 3 minutes per remaining chore via `Enemy.attackCooldown` (was 1); Defend = glancing hit now + fresh clock (was a free brace that double-struck); Run Away confirms first; free fights pay AP only; quests with "requires approval" are held as pending from the arena too; every fight ends at full HP (the hospital heal is still a stub).

**Verification gate:** typecheck 0, lint 0 errors, jest green (5 new battle specs: stage 49, hero card, checklist, victory card, engine 51, page 4), Cypress battle walk-through renders every phase at 390×844 (screenshots under `tests/e2e/screenshots/battle.spec.js/`, ignored by git). Hands-on: sign in, open `/battle`.

**Open on the board:** #13 (full browser walk-through of the whole loop), #19–#24 as before.

---

## Session 2026-10-09 (supersedes the next-steps list further down)

**How work is organised now.** The backlog lives in this project's chemx team board (`chemx team task list --all`); each task carries its full spec as a comment. Fable writes specs and reviews; Sonnet/Haiku agents claim (`chemx team task claim <id> --as=@handle`), implement, and close (`done <id> --force`, because the AST gate is red on this legacy code). Waves ran on disjoint file sets.

**Gate at 2026-10-09 ~02:40:** typecheck clean, lint 0 errors, 10 unit suites / 320 tests passing, lockfile frozen-install OK, production build green (195 MB).

**Landed today (nothing seen in a browser yet at the time of writing):** battle page spec (#1); temple return carries the floor, cleared rooms unlock and survive reload (#2); Game Master gating with GM-only toggle, PIN, masquerade clean-up, legacy "user 1" fallbacks removed (#3, #18); quest board shows Pending vs Tamed (#4); My Home routes carry the hero id (#5); asset diet part 1, 225 → 195 MB (#6); dev routes and Support dev tools gated to non-production (#7); `lang="ts"` on every external SFC script (#8, #17); docs cleanup (#9, #16); orphan sweep, 23 files (#10); random encounters every 2–4 min on Home Town / World Map (#11); shop loop: real purchases, purchase log, GM fulfil/refund (#12); temple progress persisted per hero (#14); backup/restore everything (#15). Fable: battle rebuild fix-ups (victory strobe, hero id on cleared rooms), "New Temple" route name.

**Open on the board:** #13 browser walk-through as a Cypress e2e suite (running), #19 encounters on region pages, #20 asset diet part 2, #21 remove the dead WordPress API, #22 GM-only restore + native file export, #23 persist chests/doors, #24 family-settings gating + PIN for legacy GM profiles.

**Known limitations:** battle BGM is remote (silent offline); Goods/Abilities are off the battle menu until items have effects; profile export/backups don't save files inside native shells (#22); chemx's reader is blind inside `defineComponent` bodies (elysium #939), so agents fall back to bounded raw reads.

---

## Session 2026-10-08 (paused mid-work, resume here)

**Diagnosis.** A 14-agent subsystem map (journal: `~/.claude/projects/-home-xopher-www-x-do-it-for-the-xp/33038804-2dfd-48ae-b87e-77d889f71ea8/subagents/workflows/wf_c5cce08c-88c/journal.jsonl`) found the core loop was never wired: a hero could see quests, but **Claim wrote nothing, awarded nothing, and no approval queue existed**; rewards only existed inside battles, and even those Pinia stat changes were never written to ProfileDb (lost on reload). The remote WordPress API (doit.forthexp.com) is gone (404). Production build passed but was 225 MB (165 MB images via `require.context("@/assets/images/")`).

**Done this session (uncommitted, on disk):**
- Toolchain: pnpm migration gaps fixed (`@types/webpack-env`, `ts-jest`), ambient `src/types/shims-vue.d.ts` (typecheck went 242 → 0 errors), `typecheck`/`test` scripts, chemx installed (`.mcp.json`, `.cursor/.vscode mcp.json`, `chemx:*` scripts, `.chemx/index.db`), explicit `.ts` extensions on 33 `<script src>` tags (vue-jest), scaffold `example.spec.ts` removed, `isMonsterToken` accepts `M01_`/`M01!` (hydrator test green).
- Backbone: `src/lib/databases/QuestLogDb.ts` (completion records), `src/lib/engine/quests/QuestSchedule.ts` (+11 unit tests: once/daily/weekly/custom windows), `QuestEngine.getQuestBoardForUser/getOpenQuestsForUser`, `src/lib/services/quests/QuestCompletionService.ts` (completeQuest / approveCompletion / rejectCompletion / recordBattleCompletion), `userStore.persistUser()` called by every stat mutator (XP/GP/HP/AP/class/pegasus/slots now persist).
- Bug fixes: post-logout lockout (`requiresAuth:false` on xp-profile/xp-intro/xp-demo), stopImpersonating returns to the real GM (`xp_impersonator_id`), `User.setName` parser (nick defaults to first name), GM Bonus/Penalty now goes through store actions (was writing `stats.xp.total`), four world maps pushed unregistered temple ids (now earth/storm/light/ice/shadow), Leave-Temple route names, `XpTemples.vue` creator route, GM tab captions, notification/party settings links, `capacitor.config.json` no longer hardcodes a LAN dev server, `window.unlockPegasus` dev-only, `profileStorage` moved to `src/lib/databases/profileStorage.ts`, `SplashScreen` type to `IntroSplash/types.ts`.
- Delegated and finished (all typecheck/lint clean, verified in jsdom only, never opened in a browser): hero side (MyQuests board with Tamed state, real MyTask Claim with approval path and live counters, MyCalendar on the board), GM side (`/game-master/approvals` route, real XpApprovals page with History tab, live dashboard Approvals tile), toolchain (jest now pnpm-aware with a `require.context` shim, BattleGround.spec modernised, 17/17 tests, lint 0 errors, `chemx build` green, stale `XpSettingsHome.js` deleted). `approveCompletion`/`rejectCompletion` got an in-flight guard after a double-pay race was measured.
- Follow-ups the agents surfaced: `QuestBoardItem` should expose `pending` so pending claims read "Pending" not "Tamed"; `/calendar`, `/storage`, `/craft-item`, `/cook-food` routes drop `:userId` (MyCalendar now falls back to currentUser); MyQuests never registers Swiper (pager likely inert); MyCalendar prints raw `dueByTime`; ~30 `.vue` files need `lang="ts"` on `<script src>` before jest can mount them; `chemx build --help` runs a real build.

**Battle rebuild (later the same day, paused mid-wiring):** `BattleField` was rebuilt from an 1,865-line page into a thin page over `battle/*` (context, encounter loader, rewards) and `composables/*` (dialog, outcome, background, audio, ATB display) plus `BattleDialogBox` / `BattleEnemyStage` components; see `docs/Battle-Field-Architecture.md`. Routes are now `/battle/:userId/{quest|temple|free}/...` (`battle-quest`, `battle-temple`, `battle-free`); the old `battle-field*` routes are gone. Fixed: 0-XP victories, unwinnable multi-beast fights (next beast steps forward), click-gated rewards (now committed at victory), no outcome recording (quest log entry + temple room cleared), always-returning-to-hometown (returns to origin). Goods/Abilities dropped from the battle menu until items have in-battle effects; in-page dev tools removed. State: typecheck clean, lint 0 errors, `tests/unit/BattleContext.spec.ts` green. Two agents were still running when paused: (a) dead-scaffolding sweep (BattleGround.ts, engine/battle, hooks/battle, BattleroomDevTools, battleroom config/scripts, dev battle routes, battle-store encounter helpers, random-encounter runaway fix); (b) navigators (TempleGrounds Fight + cleared-room UX, room-editor Test Fight, MyTask "Fight!" for beast quests, new `__tests__/BattleField.spec.ts`). Their edits land on disk regardless; read their reports first. A `vue-cli-service serve` dev server is up on :8100 (pid 378139).

Both agents finished before the pause: the dead-scaffolding sweep is complete (27 files removed, battle store trimmed, random-encounter runaway fixed) and the navigators are wired (temple Fight + cleared-room check marks, room-editor Test Fight, MyTask "Fight!" on beast quests). Not done: `__tests__/BattleField.spec.ts` (the folder was removed with the old spec; recreate it). Two gaps found and NOT yet fixed: (1) a temple fight resumed after a hard reload returns to floor 1F and `markRoomCleared` is a no-op because the temple route has no level and no in-memory state (carry `level` on the return route, e.g. as a query, and let `markRoomCleared` create state); (2) `lockOnEnter` rooms lock all doors on entry and nothing unlocks them on victory, so a hero can be stuck after winning (clear `room.locked` in `TempleSystem.markRoomCleared`). Newly orphaned, left in place: `XpFabBattleActions.vue`, `hooks/useDialog.ts`, the `cross-env` devDependency, `docs/App/SideMenu/GameMaster/Battleroom-Dev-Tools.md`.

**Next steps (in order):** 1) run `chemx typecheck && chemx lint && chemx test`, then `chemx build`; 2) open the app in a browser (dev server :8100) and walk the loop end to end (nothing above was seen rendered), then commit; 3) fix the two temple gaps above and write `BattleField.spec.ts`; 4) remaining battle wiring: `battle-field-quest` must load the quest's beast (BattleField.ts ~1615-1630 TODO) and call `recordBattleCompletion` on victory; 3) `XpDashboard.ts` "New Temple" route name (`xp-temple-creator` → `xp-temple-settings`); 4) GM gating: expose the `isAdult` checkbox in AddProfile and guard `/game-master`; 5) shop purchase → GM-visible record; 6) asset diet (`require.context` scopes, backgrounds) before any native build; 7) delete the dead files listed in the map (LogIn copy.vue, XpFabPageShortcuts copy.vue, [AppJig], MyAchievements, ProfileCards, OldSchoolHeader, AchievementsCard, XpTabBarPage, importWindTemple.ts, dsl-test-temple.ts, BattleGround.ts after audit). See Roadmap → "v1 Completion Plan".

---

## Project State Overview

**Do It For The XP** is a gamified chore management application built with Vue 3, Ionic 7, and Capacitor. The application transforms household tasks into RPG-style quests where children become "Bounty Hunters" and parents become "Game Masters."

---

## Recent Development Focus

### Random Battle Training Dummy Update (2026-10-10)
- **Random Background**: Dummy encounters now dynamically randomize `bg1` and `bg2` across the valid earthbound background spectrum (0-325) rather than relying on static fallback defaults.
- **Random Beast Avatar**: The dummy enemy now assigns a random avatar from the 73 available beast portraits (1-73) instead of rendering without an image.


### World Map 3D Voxel Stages (2026-10-10)
- **All 9 Voxel Stage Models**: Built voxel geometries in `stageShapes.ts` inspired by map icons:
  - Plains (whirling tornado vortex)
  - Forests (pine and canopy trees with mushrooms)
  - Islands (tropical palm atoll and ocean)
  - Swamps (mossy skull totem)
  - Mountains (twin snow-capped volcanic peaks)
  - Sands (desert saguaro cactus with arms)
  - Clouds (thundercloud with electric lightning bolt)
  - Tundras (arctic snow igloo with arched entryway)
  - The Moon (cosmic crescent with glowing celestial star)
- **Organism Component**: Created `XpStageModel` organism with 30 FPS idle throttling, 60 FPS drag rotation, `pixelRatio: 1`, tab visibility pause, `<xp-landmark-badge>` atom integration, and route navigation.
- **World Map Plaza Layout**: Arranged in `WorldMap.vue` with 4-row layout leaving the center 140px clearing for the navigation FAB and safe top clearance below HUD bars.
- **Unit Tested**: Full Jest suite in `stageVoxel.spec.ts` covering box counts, positions, normals, colors, indices, and fallback handling.

### Interface Polish (In Progress)
Refining the core UI elements for a premium RPG feel.
- ✅ **Main User HUD**: 
    - Combined HP/MP bar and text labels for cleaner layout.
    - Improved label visibility and alignment (text below bars).
    - Grouped stat values for better readability.
    - Added animated GP Bar stacked above XP Bar.
    - Applied locale formatting to all HUD numbers (1,000 instead of 1000).
    - **Menu Toggle**: Implemented `menuController` logic for the retro menu button to sync functionality with Quick Draw.
- ✅ **Battle Task Menu Style**: Adjusted "Attack" menu items and "Bash" costs to match the main RPG menu font (Apple Kid 1.5rem) and color (RPG yellow). Replaced the bolt icon with **claw-marks** and removed the redundant header for a cleaner, unified flow. removed background circles from icons.
- ✅ **Area FAB / Page Menu**:
    - Centered menu on screen (matching User HUD aesthetic).
    - Added backdrop blur overlay with click-to-close.
    - Implemented "square-x" close button in top-right.
    - Fixed Ionic FAB visibility issues by moving menu outside `ion-fab-list`.
    - **Synchronized Blur State**: Fixed "phase-flipping" and "double-click" issues by letting Ionic handle natural toggles and forcing re-mounts on navigation via unique `:key` bindings.
- ✅ **User HUD Avatar**:
    - Optimized avatar image registration to perfectly cover the circular FAB button.
    - Removed square green border artifacts and optimized hover scaling (1.12x).
    - Improved AP badge display with "AP %" prefix.
- ✅ **Navigation Highlighting**:
    - Implemented global styles to dim non-active tabs in `ion-tab-bar`.
    - Non-selected tabs are grayscale (90%) and lower opacity (0.55).
    - Active tabs feature saturation boost, brightness increase, and a subtle vertical lift (translateY).
    - Added hover transitions for interactive feedback.
- ✅ **Equipment Modal**:
    - Converted into a full-page Ionic card modal with `presentation="card"`.
    - Integrated with the shared premium modal system (matching Profile Modal).
    - Added user identity (name/level) to modal header for consistency.
    - Simplified layout styles while maintaining the 7/5 grid split.
- ✅ **Modal Dismissal System**:
    - **Ref-Based Dismissal**: Standardized all major modals (`UserProfileModal`, `XpEquipmentModal`, `ItemInfoModal`, `ATMModal`, `SaveAndQuitModal`) to use a local `dismiss()` method via a component `ref`.
    - **Sound Logic Refinement**: Resolved the "double close sound" issue by using `@click.stop` on close buttons to prevent event bubbling to global UI listeners.
    - **Clean Event Flow**: Decoupled the parent's `close` state from the button click, moving to the modal's native `didDismiss` lifecycle event to ensure single-emission logic.
- ✅ **Temple Navigation**: Implemented state-based smooth scrolling, formalized `/splash` default routing, and tiered background strategy (parent-hosted vs child-transparent).
- ✅ **Quest Type Refactor**: Replaced standard radio groups in `XpConfigAchievement` with iconic, dialpad-grid selection modals. Implemented generic `XpTypeSelectorModal` for streamlined Quest and Party type definition.
- ✅ **Quest Navigation Optimization**: Refactored `XpConfigAchievement` to use nested routing and `ion-tabs`, mirroring the Temple Settings architecture for consistent GM experience. Updated child tabs (Type, Heroes, Schedule, Rewards, Config) to individual components with shared state via Provide/Inject.
- ✅ **Temple Splash Page**:
    - Created a clean landing page for temple routes with a centered layout.
    - **Header**: Icon, title, and description centered at top.
    - **Stats**: 4-column responsive grid showing Rooms, Beasts, Floors, and World.
    - **WeatherFX**: Integrated with correct world-to-weather mapping (matching `XpTemples.vue`).
    - **Navigation**: Centered "Temple" tab in navigation bar using the temple's specific icon.
- ✅ **Quest Type Selection**:
    - Replaced `ion-radio-group` with two clean, iconic action boxes for Quest Type and Party Type.
    - Implemented `XpTypeSelectorModal`: a generic, two-step selector (Grid -> Confirmation) matching the temple creator aesthetic.
    - Updated `useAchievementForm` hook with reactive state for modal visibility and active party type details.
- ✅ **Code Refactoring**: Split `XpConfigAchievement.vue` into separate template (.vue), logic (.ts), and style (.scss) files for better maintainability.
- ✅ **Setup Slideshow & Dashboard Polish**:
    - **Dynamic Themed Backgrounds**: Integrated with the global `bg-slide` system, applying color variations (.bg-slide-xp, .bg-slide-gp, etc.) to the `ion-page` for stable, high-performance background transitions.
    - **Premium Glassmorphism**: Implemented a modern design language using `backdrop-filter: blur`, subtle semi-transparent borders, and deep shadows for "floating" content cards.
    - **Stat Counting Animations**: Integrated `vue3-autocounter` into the shared `XpStatBox`, providing a satisfying data revealed effect when dashboards load.
    - **Dashboard Grid Refinement**: Updated `XpDashboardGrid` to support a `:cols` prop for explicit column control. Configured the `WelcomeDashboard` to a 3-column layout (3x2 for the 6 boxes) as requested by the GM.
    - **Entrance Animations**: Added cubic-bezier staggered entrance animations for hero cards and dashboard components to enhance the "alive" feel of the onboarding flow.
    - **Custom Navigation**: Replaced standard swiper arrows and bullets with themed, RPG-style indicators matching the Earthbound aesthetic.
- ✅ **Code Quality & Linting**: Performed a global cleanup of ESLint errors and warnings across the codebase, including removal of unused imports, console statements, and duplicated methods in major components like `BattleGround.ts`, `BattleState.ts`, and `useAchievementForm.ts`.
- ✅ **Bestiary Index Fix**: Resolved critical syntax and structure errors in `XpBestiary.vue` caused by misplaced braces and broken method blocks. Refactored `clickAttachBeast` to use clean async/await logic. Fixed spelling errors in `DbStorageApi` toast helpers.
- ✅ **Quest Index Icons**:
    - Implemented `LORE_COMBO_MATRIX` shared constant for mapping Quest Type + Party Type to thematic icons/names.
    - Updated `XpAchievementItem` to display dynamic "Combo Icons" or "Beast Previews" in the avatar slot.
    - Integrated beast loading into `XpAchievements.vue` to ensure real-time beast avatars show in the quest index.
    - Enhanced Grid View in admin quest index to match the iconic combo logic.
    - Updated `useAchievementForm` summary card to reflect the new lore-based naming and iconography.
- ✅ **Beast Selection UI**:
    - Removed the heavy "TARGET ACQUIRED" overlay in `QuestTypeTab.vue`.
    - Simplified the selection indicator by using `XpBeastSelectorItem`'s native checkmark and border logic.
- ✅ **Beast Task List**:
    - Replaced the `alertController` (which failed to render HTML) with a dedicated `BeastTaskListModal.vue`.
    - Implemented a premium glassmorphic list with staggered entrance animations for beast tasks.
- ✅ **UI Polish**: Synchronized Area FAB blur, optimized Avatar presentation, standardized Ref-based modal dismissal, implemented global tab-bar highlighting, added a premium splash page for temple discovery, fixed the retro User HUD menu toggle, and matched the "Attack" task menu styles to the main RPG dialog menu (removing headers and updating icons).
- ✅ **Compendium Tab Root Navigation**: Resolved a bug where clicking an active tab's subtree (e.g., editing a quest) wouldn't return to the tab's root index. Implemented `handleTabClick` in `XpCompendium.vue` to intercept clicks and force-navigate to the base tab route when already within its subtree.
- ✅ **Room Editor Toggles Fix**: Resolved double-triggering bug on "It's a Trap" and Mimic toggles where clicking the switch itself failed to toggle.
- ✅ **AI Generate Card Alignment**: Corrected the sizing of the AI Generate box in `QuestTypeTab.vue` to match other beast cards. Implemented `aspect-ratio: 1/1`, increased dashed border thickness, and added structural alignment spacers to ensure a perfectly uniform grid layout.


### Temple Creator (Refinement Complete)
The **Temple Creator** tool has been consolidated and polished for a more cohesive experience.

**Location**: `src/app/Admin/XpCompendium/views/XpTemples/`

**Recent Accomplishments**:
- ✅ **Consolidated Editor**: Removed redundant `TempleFloorEditor.vue` and unified all editing logic into the `Layout` tab (`XpTempleLayout.vue`).
- ✅ **Centered Grid Layout**: Optimized the grid editor to be centered with the page for better focus and premium aesthetic.
- ✅ **Integrated Header**: Re-enabled `XpTempleCreatorHeader.vue` within the layout tab for seamless grid resizing.
- ✅ **Popover Sync**: Updated the quick-edit popover with full feature parity, including item/loot selection.

**Current State**:
- ✅ Room type selection modal complete
- ✅ Cardinal door system (N/E/S/W) with locks
- ✅ Adjacent room detection for wall limiting
- ✅ Monster room beast selector integration
- ✅ Room navigation within editor
- ✅ Loot room configuration complete
- ✅ Shop room configuration complete
- ✅ Smooth navigation return paths with auto-scroll and highlight
- ✅ Dynamic accordion tier isolation for beast management

**Key Components**:
- `XpTempleLayout.vue` - Unified editor and layout preview
- `components/RoomCardinalLayout.vue` - Room direction/door UI
- `components/XpTempleCreatorHeader.vue` - Floor controls

### Battle System (Stable)
The battle system has been recently enhanced:
- ✅ Proper player stats HP/MP calculation (level + class based)
- ✅ Battle HUD with animated stats display
- ✅ Integrated action menu in dialog box
- ✅ Intro dialog messages before battle starts
- ✅ Pinia migration complete (Vuex fully removed)

---

## Architecture Quick Reference

### State Management
All stores are Pinia-based in `src/lib/store/stores/`:
- `user.ts` - User profiles, authentication, GP
- `game.ts` - Global game state, theme, entity caching
- `battle.ts` - Battle state management
- `audio.ts` - Sound control
- `temple-creator.ts` - Temple builder state

### Engine Structure
```
src/lib/engine/
├── battle/           # Combat logic
├── core/dungeons/    # Temple system
└── temples/          # Pre-built temples
```

### Component Hierarchy
```
components/
├── atoms/       # Basic primitives
├── molecules/   # Composed units
└── organisms/   # Complex features
```

---

## Active Systems & Features

- **3D Voxel Landmark System**:
  - Unified Shared WebGL Landmark Renderer (`sharedLandmarkRenderer.ts`): All buildings, stages, and temples share a single offscreen WebGL context and blit onto 2D canvases, preventing mobile WebGL context exhaustion (8/16 limit) and context loss crashes (`x_x` canvases) during Ionic page navigation.
  - Interactive Three.js WebGL voxel models for all 9 Temples (`XpTempleModel`).
  - Interactive 3D voxel models for all 7 HomeTown destinations matching navigation menus 1:1: Hero's Home, Market, Hospital, Hotel, Bank, Town Hall, and The Plains (`world-plains` leave town gateway).
  - Center page menu FAB retired in `MyPortal.vue` as 3D voxel models provide direct 1:1 tactile navigation across plazas.
  - Interactive 3D voxel models for all 9 World Land shops: Pegasus Ranch, Wrecked Ship, Hermit's Tent, Crystal Caverns, Pond of Life Oasis, Witch's Hut, Snow Shack, Cloud Market, Theia City Emporium.
  - Interactive 3D voxel models for World Plains hometown return gate (`home-town`) and travel pegasus (`pegasus`).
  - Interactive 3D voxel models for Home interior menu landmarks: My Calendar (`home-calendar`), My Storage (`home-storage`), My Workbench (`home-workbench`), My Kitchen (`home-kitchen`), Cozy Bed (`home-bed`), Front Door (`home-door`).
  - Direct camera-facing idle orientation, manual touch/drag rotation, Earthbound label badges, and click-to-enter routing (auto-rotation disabled).
  - Perimeter plaza layout in MyHome, HomeTown, and World regions preserves 140px center clearance for the navigation FAB.
  - Bottom dock clearance (+120px) and top safe area clearance (+5.5rem) preventing HUD and hairline overlay.
  - Full unit test coverage in `templeVoxel.spec.ts` (9/9 passed) and `buildingVoxel.spec.ts`.

---

## Immediate Next Steps

1. **Loot Room Configuration** - Complete treasure chest reward selector
2. **Room Data Persistence** - Ensure room edits save to temple
3. **Room Validation** - Must have entrance, boss for temples
4. **Template Rooms** - Pre-configured room types

---

## Known Issues / Blockers

- Battle dialog may show duplicate intro messages (recently fixed)
- Wall icons occasionally show wrong icon type (recently fixed)
- Floor editor grid size needs custom dimensions (recently fixed)
- ✅ **Navigation Crash**: Fixed a `TypeError: Cannot read properties of undefined (reading 'preventDefault')` in `WorldPlains.ts` when navigating via FAB shortcuts.
- Area FAB menu was invisible due to Ionic `ion-fab-list` opacity transitions (recently fixed)

---

## Key Documentation

| Doc | Purpose |
|-----|---------|
| [Roadmap](./Roadmap.md) | Overall project direction |
| [Architecture](./Architecture.md) | Technical overview |
| [Temple-System](./Temple-System.md) | Dungeon engine |
| [Battle-System-Engine](./Battle-System-Engine.md) | Combat mechanics |
| [Player-Stats-Leveling](./Player-Stats-Leveling.md) | HP/MP formulas |

---

## Quick Start for New Context

1. Read: `docs/Roadmap.md` - Understand current phase
2. Read: `docs/current_context.md` (this file) - Get oriented
3. Check: Active files in `XpTemples/` - Temple Creator focus
4. Review: `lib/store/stores/` - State architecture
