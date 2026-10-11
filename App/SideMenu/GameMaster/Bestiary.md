# Bestiary

The Bestiary is a comprehensive catalog of all monsters, enemies, and creatures that players can encounter throughout the XP app. Game Masters use this tool to create, manage, and balance the game's combat challenges.

## Bestiary Overview

The Bestiary provides:
- A searchable database of all creatures
- Detailed stats for each monster
- Visual representations of enemies
- Combat behavior patterns
- Information on drops and rewards

## Monster Creation

Game Masters can add new creatures with:

### Basic Information
- **Name** - The creature's identifier
- **Type** - Category (Beast, Undead, Elemental, etc.)
- **Description** - Lore and background information
- **Visual** - Sprite or model representation

### Stats and Attributes
- **HP** - Health points determining survival
- **MP** - Magic points for special abilities
- **Attack** - Physical damage capability
- **Defense** - Physical damage resistance
- **Magic** - Magical damage capability
- **Magic Defense** - Magical damage resistance
- **Speed** - Turn order and evasion chance
- **Level** - Overall power level

### Behavior
- **Attack Patterns** - Sequence of actions
- **Special Abilities** - Unique attacks or skills
- **Weaknesses** - Elemental or attack-type vulnerabilities
- **Resistances** - Damage types the monster resists
- **AI Type** - Aggressive, defensive, support, etc.

### Rewards
- **XP Value** - Experience points awarded on defeat
- **GP Value** - Gold points awarded on defeat
- **Item Drops** - Equipment, consumables, or key items
- **Drop Rates** - Percentage chance for each drop

## Bestiary Management

Game Masters can:
- Create new monsters from scratch
- Edit existing monster stats
- Duplicate and modify creatures
- Group monsters into families or types
- Set encounter rates in different areas

## Using the Bestiary

Bestiary entries should be balanced for:
- **Area appropriate** - Match monster strength to area level
- **Challenge tiers** - Provide varied difficulty within areas
- **Group dynamics** - Consider how monsters work together
- **Reward scaling** - Balance rewards with challenge

## Fallback and Demo Encounters

When no configured beasts exist in the Bestiary or during quick test battles:
- Encounters fall back to the Training Dummy enemy.
- A random avatar is selected from the 93 beast portraits in `src/assets/images/beasts` (074 onward are the chore beasts drawn by `tools/art/beasts.py`).
- Battle background layers (bg1 and bg2) are randomized across valid indices (0 to 325) for each encounter.

## Related Pages
- [[Beasts & Challenges]]
- [[Battle System]]
- [[Temple Battles]]
- [[Boss Battles]]
- [[Difficulty Levels]]