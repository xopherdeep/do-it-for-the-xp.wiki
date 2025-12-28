# Temple System

> The Temple System is the core dungeon engine that powers training grounds, raids, and structured gameplay sessions.

---

## Overview

Temples are **structured dungeon environments** that transform household areas into explorable game spaces. They follow a room-based navigation model inspired by classic games like *The Legend of Zelda*, where players move between connected rooms encountering monsters, finding treasures, and progressing toward boss battles.

### Key Concepts

| Concept | Description |
|---------|-------------|
| **Temple** | A complete dungeon with multiple floors and rooms |
| **Floor** | A single 2D grid of rooms (e.g., 1F, 2F, B1) |
| **Room** | Individual cell with type, doors, and encounters |
| **Door** | Connection between rooms; can be locked |

---

## Architecture

The Temple System is built across several layers:

```
src/lib/engine/
├── core/dungeons/           # Core dungeon engine
│   ├── TempleSystem.ts      # Main temple logic & state
│   ├── DungeonManager.ts    # Multi-floor management
│   ├── ChestSystem.ts       # Treasure chest logic
│   ├── TempleAdapter.ts     # Legacy temple adapter
│   ├── types.ts             # TypeScript interfaces
│   └── importAllTemples.ts  # Temple loader
├── dungeons/                # Room configuration
│   ├── roomTypes.ts         # Room type definitions
│   ├── roomIcons.ts         # Visual icons per type
│   └── templeIcons.ts       # Template-specific icons
└── temples/                 # Pre-built temple configs
    ├── water-temple.ts
    ├── fire-temple.ts
    ├── wind-temple.ts
    ├── earth-temple.ts
    ├── ice-temple.ts
    ├── light-temple.ts
    ├── shadow-temple.ts
    ├── moon-temple.ts
    └── storm-temple.ts
```

---

## Temple Types

Each temple has an **elemental theme** that influences aesthetics and chore associations:

| Temple | Element | Associated Chores |
|--------|---------|-------------------|
| 🌊 **Water** | Water | Dishes, laundry, mopping, bathrooms |
| 🔥 **Fire** | Fire | Kitchen, cooking cleanup, oven cleaning |
| 💨 **Wind** | Wind | Dusting, vacuuming, air freshening |
| 🌍 **Earth** | Earth | Yard work, gardening, sweeping |
| ❄️ **Ice** | Ice | Refrigerator, freezer organization |
| ☀️ **Light** | Light | Windows, mirrors, general tidying |
| 🌑 **Shadow** | Shadow | Closets, hidden spaces, decluttering |
| 🌙 **Moon** | Moon | Bedtime routines, night tasks |
| ⚡ **Storm** | Storm | Quick cleanup sessions, time challenges |

---

## Room Types

Rooms are categorized into functional groups:

### Combat Rooms
| Type | Icon | Description |
|------|------|-------------|
| `monster` | 💀 | Standard enemy encounter |
| `miniboss` | 🐲 | Mid-dungeon challenge |
| `boss` | 👑 | Final temple boss |
| `trap` | ⚠️ | Hidden danger room |

### Resource Rooms
| Type | Icon | Description |
|------|------|-------------|
| `loot` | 📦 | Treasure chest room |
| `shop` | 🛒 | In-dungeon merchant |
| `key` | 🔑 | Contains a key |
| `master_key` | 🗝️ | Contains the master key |

### Recovery Rooms
| Type | Icon | Description |
|------|------|-------------|
| `health` | ❤️ | HP restoration |
| `mana` | 💧 | MP restoration |
| `savepoint` | 💾 | Save progress |

### Navigation Rooms
| Type | Icon | Description |
|------|------|-------------|
| `entrance` | 🚪 | Temple entry point |
| `exit` | 🏁 | Temple exit |
| `stairs_up` | ⬆️ | Go to next floor |
| `stairs_down` | ⬇️ | Go to previous floor |
| `teleport` | ✨ | Instant transport |
| `secret` | ❓ | Hidden room |

### Structure Rooms
| Type | Icon | Description |
|------|------|-------------|
| `empty` | ⬜ | Passthrough room |
| `wall` | ⬛ | Impassable |
| `puzzle` | 🧩 | Logic challenge |

---

## State Management

The temple system uses reactive Vue state via the `TempleSystem` singleton:

```typescript
interface TempleState {
  hasMap: boolean;           // Player has found the map
  hasCompass: boolean;       // Player has found the compass
  playerKeys: number;        // Current key count
  currentPosition: [number, number];  // [row, col]
  currentLevel: string;      // Floor ID (e.g., "1F")
  visitedRooms: Set<string>; // Coordinate strings
}
```

### Map Visibility

The map visibility system determines what players can see:

| Visibility | Condition | Display |
|------------|-----------|---------|
| `NONE` | No map item | Room hidden |
| `LAYOUT_ONLY` | Has map, not visited | Room shape only |
| `FULL_DETAILS` | Visited OR has compass | Room type + icon |

---

## Using the Temple Hook

The `useTemple` composable provides Vue components access to temple functionality:

```typescript
import { useTemple } from '@/hooks/useTemple';

const {
  // State
  currentRoom,
  position,
  templeState,
  showMap,
  
  // Movement
  move,           // (direction: 'north' | 'south' | 'east' | 'west')
  
  // Interactions
  unlockDoor,     // (direction)
  processChestItems,
  handleTeleport,
  
  // Map
  toggleMap,
  getRoomVisibility,
  isCurrentRoom,
} = useTemple('water-temple', [0, 0]);
```

---

## Temple Creator (Game Master)

The Game Master can create custom temples via the **Temple Creator** in the compendium:

**Location**: `src/views/App/SideMenu/XpGameMaster/XpTemples/`

### Current Features
- ✅ Room type selection modal
- ✅ Cardinal door system (N/E/S/W)
- ✅ Lock toggle per door
- ✅ Adjacent room detection
- ✅ Monster room beast selector
- ✅ Loot room configuration (Treasures, GP, Items, Mimics)
- ✅ Shop room connection (ShopsDb integration)
- ✅ Room navigation (prev/next)
- ✅ Smooth navigation return paths (Scroll & Highlight)
- ✅ Contextual focus (Accordion tier isolation)

### In Progress
- 🔄 Chest rarity settings
- 🔄 Health/Mana restoration settings

### Pending
- ⏳ Shop room inventory/pricing
- ⏳ Health/Mana restoration settings
- ⏳ Teleport destination linking
- ⏳ Boss/Miniboss loot tables

---

## DSL Approach (Planned)

The future Temple Engine will use a Domain-Specific Language for efficient temple definition:

### Spatial Palette (4-Character Tokens)
```
____  Empty room
_XX_  Wall/blocked
$__$  Loot room
[__]  Locked room
M__M  Monster room
B__B  Boss room
```

### Blueprint Example
```typescript
const waterTemple = `
  ____  ____  $__$  ____
  ____  _XX_  _XX_  ____
  [__]  ____  M__M  ____
  ____  ____  B__B  ____
`;
```

---

## Related Documentation

- [Battle System Engine](./Battle-System-Engine.md) - Combat mechanics
- [Battleground Design](./battleground-design.md) - UI/Visual design
- [Roadmap](./Roadmap.md) - Temple Creator progress
