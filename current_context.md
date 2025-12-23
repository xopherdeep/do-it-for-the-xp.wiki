# Current Context

> **Last Updated**: 2025-12-23  
> **Focus Area**: Temple Creator / Room Editor

---

## Project State Overview

**Do It For The XP** is a gamified chore management application built with Vue 3, Ionic 7, and Capacitor. The application transforms household tasks into RPG-style quests where children become "Bounty Hunters" and parents become "Game Masters."

---

## Recent Development Focus

### Temple Creator (In Progress)
The primary development focus is building out the **Temple Creator** - a dungeon-maker style tool for Game Masters to design custom training dungeons.

**Location**: `src/views/App/SideMenu/XpGameMaster/XpTemples/`

**Current State**:
- ✅ Room type selection modal complete
- ✅ Cardinal door system (N/E/S/W) with locks
- ✅ Adjacent room detection for wall limiting
- ✅ Monster room beast selector integration
- ✅ Room navigation within editor
- 🔄 Loot room configuration (in progress)

**Active Files**:
- `XpTempleCreator/` - Main creator component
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

## Immediate Next Steps

1. **Loot Room Configuration** - Complete treasure chest reward selector
2. **Room Data Persistence** - Ensure room edits save to temple
3. **Room Validation** - Must have entrance, boss for temples
4. **Template Rooms** - Pre-configured room types

---

## Known Issues / Blockers

- Battle dialog may show duplicate intro messages (recently fixed)
- Wall icons occasionally show wrong icon type (recently fixed)
- Floor editor grid size needs custom dimensions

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
