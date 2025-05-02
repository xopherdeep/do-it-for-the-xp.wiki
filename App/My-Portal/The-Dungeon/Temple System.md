# Temple System

Temples are structured environments where players face more challenging beasts representing significant tasks. Each temple corresponds to a specific life category and terrain type, offering specialized challenges and rewards.

## Temple Structure

Each temple consists of multiple floors with increasing difficulty:

```
┌─────────────────────────────┐
│          ENTRANCE           │
└───────────────┬─────────────┘
                │
┌───────────────▼─────────────┐
│        FLOOR 1 ROOMS        │
│  ┌─────┐  ┌─────┐  ┌─────┐  │
│  │ 1-1 │──│ 1-2 │──│ 1-3 │  │
│  └──┬──┘  └─────┘  └──┬──┘  │
│     │                 │     │
│  ┌──▼──┐          ┌──▼──┐  │
│  │ 1-4 │──────────│ 1-5 │  │
│  └──┬──┘          └──┬──┘  │
└─────┼───────────────┼─────┘
      │               │
┌─────▼───────────────▼─────┐
│     FLOOR 1 MINI-BOSS     │
└───────────┬───────────────┘
            │
┌───────────▼───────────────┐
│        FLOOR 2 ROOMS      │
└───────────┬───────────────┘
            ⋮
┌───────────▼───────────────┐
│       TEMPLE GUARDIAN     │
│        (FINAL BOSS)       │
└─────────────────────────────┘
```

### Temple Components

1. **Entrance Hall**: Information about the temple, difficulty rating, and current challenges
2. **Room**: Contains a beast battle (locked once entered until battle concludes)
3. **Corridor**: Connects rooms, may contain items or restore points
4. **Mini-Boss Chamber**: Mid-temple challenge that must be defeated to progress
5. **Guardian Chamber**: Final boss battle representing the most challenging task in this category

## Temple Progression

### Floor Structure
- **Lower Floors (1-2)**: Contain beasts of difficulty level 3-5
- **Middle Floors (3-4)**: Contain beasts of difficulty level 5-7
- **Upper Floors (5+)**: Contain beasts of difficulty level 7-10

### Room Navigation
- Players can see what beast awaits in each room before entering
- Once a room is entered, the doors lock until the battle is completed
- Some rooms may be optional, while others are required for progression
- Certain paths may be more difficult but offer better rewards

## Temple Rewards

### Standard Rewards
- Each defeated beast provides XP, GP, and AP
- Higher difficulty beasts offer greater rewards
- Mini-bosses and guardians provide significant reward bonuses

### Special Rewards
- **Temple Keys**: Allow access to locked areas in this or other temples
- **Temple Artifacts**: Enhance abilities related to the temple's task category
- **Temple Badges**: Award achievements for temple completion
- **Temple Abilities**: Unique skills only available by defeating temple guardians

## Temple Reset Mechanics

After completing a temple:
1. The temple "resets" with new beasts after a cooldown period (1-7 days)
2. Players can re-challenge temples for additional rewards
3. Temple difficulty may increase based on player level and previous completions

## Temple Categories

Each temple focuses on a specific category of tasks, with themed environments, beasts, and challenges:

| Temple | Focus | Guardian Title | Special Mechanic |
|--------|-------|----------------|------------------|
| Forest Temple | Yard/Garden Work | Overgrowth Overlord | Plant-based obstacles that regrow |
| Island Temple | Kitchen Tasks | Culinary Kraken | Water hazards and humidity effects |
| Plains Temple | Bedroom/Personal | Chaos Chimera | Room organization challenges |
| Swamp Temple | Bathroom Tasks | Mildew Monarch | Status effect focus |
| Mountain Temple | Work/Office Tasks | Deadline Demon | Time-limited challenges |
| Desert Temple | Financial Tasks | Gold Guardian | Resource management focus |
| City Temple | Social Obligations | Event Emperor | NPC assistance mechanics |
| Volcano Temple | Health/Exercise | Vitality Valkyrie | Endurance-based challenges |
| Ruins Temple | Education | Ancient Archivist | Knowledge puzzles |
| Crystal Temple | Digital Tasks | Cyber Sentinel | Connection-based mechanics |

## Temple Accessibility

Temples become available based on:
1. Player level (minimum level requirement)
2. Previous temple completions (some temples require others to be completed first)
3. Special requirements (quest completions, abilities learned, etc.)
4. Time constraints (some temples are only accessible during specific times)