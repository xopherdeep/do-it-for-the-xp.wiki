# Temple System Architecture

The Temple System is built on a Domain Specific Language (DSL) approach implemented directly in JavaScript/TypeScript. It prioritizes Developer Experience (DX), spatial logic, and visual debugging.

## Architectural Reasoning

### 1. The "Visual Debugger" (Spatial Locality)
By forcing a monospaced, 4-character grid tokens, we removing a layer of abstraction. You don't need to run the code to see if a path is blocked; your eye catches the `____` wall immediately. This optimizes for iteration speed.

### 2. Blueprint vs. Instance (Flyweight + Factory)
- **Static Config (Blueprint)**: The heavy, immutable ROM.
- **Engine State (Instance)**: The lightweight, mutable RAM.
Separating them is necessary for save states, retries, and clean memory management.

### 3. Reciprocal Logic (Graph Consistency)
In a grid, "North" for Tile A is "South" for Tile B. They share an "Edge." The controller must enforce synchronization so states don't desynchronize (e.g., getting stuck because one side thinks it's locked while the other doesn't).

## Core Concepts

### 1. Spatial Locality (The 4-Letter Rule)
The palette establishes valid 4-character tokens. These are used in the `maze` grid to provide a visual representation of the dungeon.

**The Palette:**
```typescript
const ____ = "WALL";  // The void/walls
const EXIT = "EXIT";  // The start/end
const BOSS = "BOSS";  // The big bad
const MINI = "MINI";  // Mini-boss
const SHOP = "SHOP";  // Merchant
const _XX_ = "MNST";  // Standard Enemy (Dead eyes)
const $__$ = "CHST";  // Treasure Chest
const HEAL = "HEAL";  // Fairy fountain / Hearts
const SAVE = "SAVE";  // Save point
const MAP_ = "MAP_";  // Dungeon Map
const COMP = "COMP";  // Compass
```

### 2. Blueprint vs. Instance (Flyweight Pattern)
To manage state effectively, we separate the static configuration from the mutable engine state.

- **The Config:** A heavy, static asset (the "ROM").
- **The Engine State:** A lightweight, mutable instance (the "RAM").

This allows for easy "Resets" and clean memory management without reloading the page.

### 3. Graph Consistency (Reciprocal Logic)
In a grid, "North" for Tile A is "South" for Tile B. The engine enforces synchronization between shared edges (doors/locks) so state doesn't desynchronize.

### 4. Multilevel Floor Architecture (The Z-Axis)
Dungeons can be flat (2D array) or multilevel (Object of levels). This allows us to handle basements, roofs, and inter-floor travel.

**Standard (1F):**
```javascript
maze: [ [____, _00_, ____], ... ]
```

**Multilevel (Named Floors):**
*Note: We recommend ordering the keys from top-to-bottom (e.g., Roof -> 2F -> 1F -> B1) so the code matches developer intuition.*

```javascript
maze: {
  "2F": [ ... ],
  "1F": [ [____, _00_, ST_D], ... ],
  "B1": [ [____, PIT_, ____], ... ]
}
```

### 5. Inter-Floor Travel (Teleports & Stairs)
When using the Multilevel architecture, rooms like `ST_U`, `ST_D`, and `TELE` use a `targetLevel` and `targetCoords` to handle the jump. 

- **Stairs**: Logical adjacent z-axis movement (Up/Down).
- **Teleports**: Discrete coordinate jumps.
- **Twin Linking**: If two `TELE` rooms exist on a floor with no specific targets, the engine automatically "twins" them.

---

## Technical Implementation

### The Hydrator
The `hydrateDungeon` function converts the static config into a live, mutable grid state, now supporting multilevel floor mapping.

```javascript
function hydrateDungeon(dungeonConfig) {
    const rawMaze = dungeonConfig.maze;
    const definitions = dungeonConfig.rooms;
    
    // Normalize maze to an object for consistent iteration
    const floors = Array.isArray(rawMaze) ? { "1F": rawMaze } : rawMaze;
    const liveDungeon = {};

    Object.entries(floors).forEach(([floorId, floorGrid]) => {
        liveDungeon[floorId] = floorGrid.map((row, y) => {
            return row.map((roomToken, x) => {
                const template = definitions[roomToken];
                const roomInstance = structuredClone(template);
                
                // Inject coordinate data (x, y, z)
                roomInstance.coords = { x, y, z: floorId };
                roomInstance.id = `${dungeonConfig.name}:${floorId}:${x}:${y}`;
                
                return roomInstance;
            });
        });
    });

    return liveDungeon;
}
```

### The Interaction Layer (Controller)
The controller handles player movement and state updates:
1. **Boundaries Check**: Is the move within the array?
2. **Terrain Check**: Is the target a Wall (`____`)?
3. **Locks Check**: Is the current room's door locked?
4. **Key Logic**: If locked, check for keys and sync the adjacent room's state.
5. **Update**: Move the player and trigger room effects.

### The Game Loop
1. **Load**: Hydrate the dungeon.
2. **Render**: Draw the UI based on the active room.
3. **Await Input**: Listen for directional or action commands.
4. **Update**: Change the state and repeat.
