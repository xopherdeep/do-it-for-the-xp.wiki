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
- [ ] **Component Architecture**: Establish a clear `atoms` -> `molecules` -> `organisms` hierarchy to reduce code duplication in `src/components`.
- [ ] **Legacy State Cleanup**: Complete removal of all Vuex modules and dependencies in favor of Pinia.
    - *Goal*: Streamline the codebase and remove redundancy.

### Phase 2: Performance & Quality
- [ ] **Unit Testing**: Increase coverage for core logic (Battle System, GP calculations).
- [ ] **E2E Testing**: Expand Cypress tests for critical flows (Login -> Task Completion -> Reward).
- [ ] **Asset Optimization**: Review `assets` folder size and implement lazy loading for images/audio.

---

## 🚀 Feature Roadmap (The "New Frontiers")

### Quarter 1: Deepening the Gameplay
- [ ] **Enhanced Battle System**:
    - Add "Boss Battles" for major milestones.
    - Visual polish for battle animations.
- [ ] **Hometown Expansion**:
    - **Bank**: Implement interest/investment mechanics for GP.
    - **Hospital**: Add "Wellness" checks and HP recovery mechanics.
- [ ] **Temple Creator**: Finish the `XpTempleCreator` to allow GMs to build custom training regimens.

### Quarter 2: Social & Connectivity
- [ ] **Multiplayer Parties**: Allow multiple "Bounty Hunters" to join a party and tackle quests together.
- [ ] **Cloud Sync**: Robust offline-first data sync (if not already fully implemented via PouchDB/etc).
- [ ] **Push Notifications**: "Quest Available" or "Battle Started" alerts via Capacitor.

### Quarter 3: Player Customization
- [ ] **Avatar Builder**: Expand the character customization options.
- [ ] **Housing System**: Allow players to spend GP to decorate "My Home".
