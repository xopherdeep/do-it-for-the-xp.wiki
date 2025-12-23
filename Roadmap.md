# 🗺️ Do It For The XP - Project Roadmap

> **Mission**: Transform mundane chores into epic quests, making productivity an adventure for families and individuals.

---

## 🏗️ Current Landscape

The application is currently divided into three main pillars:

### 1. 🛡️ The Game Master (Admin/Parent)
*Located in `src/views/App/SideMenu/XpGameMaster`*
- **Dashboard**: High-level overview of the game state.
- **Compendium**: Database management for the game world.
    - **Achievements**: Quests and tasks.
    - **Bestiary**: Enemies (represented by tasks/challenges).
    - **Abilities & specialized Magic**: Rewards and tools for players.
    - **Accessories**: Items to equip.
    - **Temples**: Training grounds.
- **Do This, Not That**: Habit tracking/correction system.
- **Chat**: Communication Channel (likely for GM <-> Player messaging).

### 2. ⚔️ The Player (Bounty Hunter)
*Located in `src/views/Console/MyPortal`*
- **My Portal**: The central hub for the player.
    - **My Home**: Personal space (Calendar, Cooking, Posts, Growth).
    - **My Party**: Team management.
    - **Hometown**: Virtual town hub (Shop, Hospital, Bank, Temple).
    - **World Map**: Navigation and exploration.
    - **My Profile**: Stats and progress tracking.

### 3. ⚙️ Core Mechanics
- **Battle System**: The "Gamified" task completion engine.
- **Currency System**: GP (Gold), XP (Experience), AP (Ability Points).
- **Tech Foundation**: Vue 3, Ionic 7, Capacitor, TailwindCSS.

---

## 🚧 Technical Roadmap (The "Under the Hood" Quests)

These items are critical for long-term stability and developer experience.

### Phase 1: Standardization & Cleanup
- [x] **Service Refactor**: Organize `src/lib/services` into feature modules (e.g., `features/battle`, `features/economy`).
- [x] **State Management Evolution**: Migrated complex Vuex modules to **Pinia** for better TypeScript support and modularity. (Phase 1 Complete)
- [x] **Component Architecture**: Establish a clear `atoms` -> `molecules` -> `organisms` hierarchy to reduce code duplication in `src/components`. ✅
- [x] **Legacy State Cleanup**: Complete removal of all Vuex modules and dependencies in favor of Pinia. ✅
    - ✅ Core components migrated (App.ts, Router, BattleService)
    - ✅ Battle views migrated (BattleField.ts, useBattleEngine.ts)
    - ✅ Dev tools & Test utilities migrated
    - ✅ Vuex uninstalled and store files deleted

### Phase 2: Performance \u0026 Quality
- [x] **Player Stats \u0026 Leveling System**: Implemented proper HP/MP calculation based on level, job class, and special stats. See [Player-Stats-Leveling.md](./Player-Stats-Leveling.md)
    - ✅ Base stats per job class (Warrior, Mage, Thief, Monk)
    - ✅ Level-based HP/MP growth formulas
    - ✅ Special stats contribution (Endurance → HP, Intelligence/Wisdom → MP)
    - ✅ XP requirements per level (quadratic scaling)
    - ✅ `PlayerStatsService` for centralized calculations
    - ✅ `useBattlePlayer` hook for battle HUD integration
- [x] **Profile Persistence**: Current user profile now persists to localStorage across page reloads
- [ ] **Unit Testing**: Increase coverage for core logic (Battle System, GP calculations).
- [ ] **E2E Testing**: Expand Cypress tests for critical flows (Login → Task Completion → Reward).
- [ ] **Asset Optimization**: Review `assets` folder size and implement lazy loading for images/audio.

---

## 🚀 Feature Roadmap (The "New Frontiers")

### Quarter 1: Deepening the Gameplay
- [x] **Enhanced Battle System**: ✅ Core system complete
    - ✅ Battle intro dialog with Earthbound-style typing
    - ✅ Integrated action menu within dialog box (replaced FAB)
    - ✅ Player HUD with animated HP/MP bars
    - ✅ Battle music integration
    - [ ] Add "Boss Battles" for major milestones (pending)
    - [ ] Visual polish for battle animations (ongoing)

- [ ] **Hometown Expansion**:
    - **Bank**: Implement interest/investment mechanics for GP.
    - **Hospital**: Add "Wellness" checks and HP recovery mechanics.
- [/] **Temple Creator**: Finish the `XpTempleCreator` to allow GMs to build custom training regimens.
  
  #### 🏰 Room Editor Roadmap (Dungeon Maker Style)
  > Inspired by Link's Awakening dungeon maker - each room is fully configurable by the Game Master.
  
  **✅ Completed:**
  - [x] Room type selection modal with categories (Combat, Resources, Recovery, Navigation, Structure)
  - [x] Cardinal door system (N/E/S/W) with lock toggle
  - [x] Adjacent room detection for wall limiting
  - [x] Monster room beast selector integration
  - [x] Lock-on-enter toggle for combat rooms
  - [x] Room navigation (prev/next) within editor
  - [x] Battle dialog integration with card menu actions
  - [x] RPG-styled menus (XpRpgMenu atomized component)
  - [x] Wall icon consistency (using temple element icons)
  - [x] Floor grid size configuration (custom X/Y dimensions)
  - [x] Floor deletion with 1F protection
  - [x] Clear cell action in floor editor context menu
  - [x] Room data save/reload with toaster confirmation
  
  **🎯 In Progress:**
  - [/] **Loot Room Configuration**
    - [ ] Treasure chest reward selector (items, gold, XP)
    - [ ] Chest rarity/tier settings
    - [ ] Mimic chance toggle (trap chest)
    - [ ] Auto-open vs interact-to-open mode
  
  **📋 Pending Room Configurations:**
  
  | Room Type | Config Options | Priority |
  |-----------|----------------|----------|
  | **Shop** | Item inventory, pricing | High |
  | **Health/Mana** | Restoration %, cooldown | Medium |
  | **Key/Master Key** | Key ID, door targets | High |
  | **Trap** | Damage type, amount, visibility | Medium |
  | **Puzzle** | Puzzle type, reward | Low |
  | **Teleport** | Destination room link | Medium |
  | **Secret** | Unlock condition (bomb, key, etc.) | Low |
  | **Boss/Miniboss** | Boss selection, loot table | High |
  
  **🔧 Technical Improvements:**
  - [ ] **Temple Engine Architecture (The DSL Approach)**
    - [ ] Establish the **Spatial Palette**: 4-character tokens (e.g., `____`, `_XX_`, `$__$`) for monospaced grid design.
    - [ ] Implement the **Hydrator**: A loader that converts static blueprints (Flyweight) into mutable room instances (Instance).
    - [ ] Develop the **Interaction Controller**: Handles movement, reciprocal door locking logic, and state synchronization.
    - [ ] Create the **Core Game Loop**: Integration of Load -> Render -> Input -> Update.
  - [ ] Room data persistence to temple save
  - [ ] Room preview in grid view
  - [ ] Room validation (must have entrance, boss for temples)
  - [ ] Template rooms (pre-configured room types)

### Quarter 2: Social & Connectivity
- [ ] **Multiplayer Parties**: Allow multiple "Bounty Hunters" to join a party and tackle quests together.
- [ ] **Cloud Sync**: Robust offline-first data sync (if not already fully implemented via PouchDB/etc).
- [ ] **Push Notifications**: "Quest Available" or "Battle Started" alerts via Capacitor.

### Quarter 3: Player Customization
- [ ] **Avatar Builder**: Expand the character customization options.
- [ ] **Housing System**: Allow players to spend GP to decorate "My Home".
