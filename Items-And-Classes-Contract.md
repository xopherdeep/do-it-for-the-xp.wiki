# Items and Classes Contract (2026-10-10)

What every equipped item does, where, and what each hero class changes. Rule zero, which keeps the family's
trust in the app: **no item and no class ever completes a chore.** Items change time, pressure, order and the
hero's own body; the chore is still done in the real world and still approved by the Game Master.

Shared facts: items live in `UserHud/components/equipment/EquipmentItems.ts` (catalogue), on the profile as
plain copies (`user.equipment.leftHand[0]` / `rightHand[0]`), and the live hands come from
`src/hooks/useHeroEquipment.ts`. Temple use is `src/lib/services/temples/ItemUse.ts`. MP costs are the number
the description starts with (`mpCostOf`). The battle engine is `src/lib/services/battle/BattleService.ts`
(chores are the hero's swings, the beast strikes on a clock, the beast keeps 1 HP until the last chore).

## A. In battle (task 32) — `src/lib/services/battle/BattleItems.ts`

The battle menu is Tackle | Defend, Powers | Goods, Run Away. **Goods** (the old Item) opens the Equipment bag in
battle mode (`XpEquipmentModal mode="battle"`, the same bag as everywhere else): **any unlocked item can be used,
not only the ones held in the hands**. Tapping a tile opens its card: name, MP cost, one line of what it does here,
and a **Use** button, disabled with a reason when it can't be used ("Not enough MP", "Already used this fight",
"Can't use that in a fight.", or the unlock hint of a locked item). Using one costs the MP, plays a sound, shows one
dialog line, and hands the move back to the hero (it does not end the turn). The effects live in one shared table,
`BattleEffects.ts`, so a Power and its matching item behave the same; **once per fight is per effect, whoever
cast it** (Chronos' Clock and the Stop Power share one Time Stop). The full rules, the effect table and the sheets
are in `docs/superpowers/specs/2026-10-12-battle-powers-and-bag-design.md`, and the fight contract is section H of
`docs/Battle-Field-Contract-v2.md`.

| Item | MP | In battle | Engine call (new, public, tested) |
| --- | --- | --- | --- |
| Ice Wand | 50 | Freezes the clock's ice: **+10 minutes** on the deadline clock. | `extendClock(ms)` |
| Chronos' Clock | 100 | **Pauses the clock for 15 minutes** (the beast cannot strike while paused). Once per fight. | `freezeClock(ms)` |
| Thor's Hammer | 60 | The beast is stunned: **it skips its next strike** (the clock restarts full after the skipped strike). | `skipNextStrike()` |
| Silver Arrow | 25 | **Sends one chore back to the board**: the fight has one fewer task, the beast's health shrinks by that slice. The chore is not completed, only postponed. Opens the task picker. | `postponeTask(taskId)` |
| Sol's Flare | 100 | **Halves the beast's attack** for the rest of the fight. Once per fight. | `weakenEnemy(0.5)` |
| Fire Wand | 50 | Burns the fuse: **each chore earns 1.5× the minutes** on the clock for the rest of the fight. Once per fight. | `scaleCooldown(1.5)` |
| Bottles, Goods | 0 | Open the **potion sheet**: Health Potion, Mana Potion, Ether and Elixir heal or restore and are **spent from the pack**. No MP, no once-per-fight limit. | `drinkPotion` (`BattlePotions.ts`) |
| Book Of Spells | 0 | Opens the **Powers sheet** (the hero's in-game Powers, cast with MP). | `castBattlePower` (`BattlePowers.ts`) |
| Everything else (Lantern, Bombs, Hook Shot, Pegasus Boots, Wind Whistle, Tesla's Bolt, Gaia's Quake, Night's Light, Gale's Wind, X's Invisibility, the navigation items) | — | "Can't use that in a fight." The Use button is disabled and shows that reason. | — |

`useBattleItem(item, ctx)` is pure apart from the store and the service: it returns `{ ok, line, sound }` like
`ItemUse.useItem` does, runs the item's effect through `applyBattleEffect` and charges the MP only on ok.
`BattleItems.spec.ts` and `BattleEffects.spec.ts` cover every row above plus MP refusal and once-per-fight, and the
Cypress walk-through (`tests/e2e/specs/battle.spec.js`) uses the Ice Wand, a Health Potion and the Stop Power.

## B. On the quest board (task 33) — `src/lib/services/quests/ItemEffects.ts`

Tapping an equipped item from the portal nav (outside a temple or a fight) runs its board effect. Items that
target one quest open a quest picker (the hero's open quests) first.

| Item | MP | On the board |
| --- | --- | --- |
| Ice Wand | 50 | Extends one quest's deadline by 24 hours. |
| Chronos' Clock | 100 | Pauses every deadline for 1 hour (stored as a `pausedUntil` on the hero; the schedule service skips the paused time). |
| Silver Arrow | 25 | Snoozes one quest to tomorrow (same as postpone). |
| Hook Shot | 15 | Pulls one future quest into today. |
| Bombs | 40 | Splits one quest into three sub-quests of a third of the rewards each (needs the Game Master's quest model: create three child achievements, hide the parent). |
| Thor's Hammer | 60 | Marks one quest "half done": the Game Master sees a note and the battle slice for it is halved. It does not complete it. |
| Lantern | 5 | Lists every overdue or forgotten quest. |
| Tesla's Bolt | 100 | For 1 hour quests claimed skip the approval queue **only if the Game Master enabled "trusted hour"** in family settings; otherwise it says the Game Master has not allowed it. Recharge 2 h. |
| Gaia's Quake | 100 | Shuffles the order of today's quests. Recharge 24 h. |
| Night's Light | 100 | Removes the bedtime lock for one night (a family setting). Recharge 3 d. |
| Gale's Wind | 300 | Hides all chores for 24 h (a day off; the Game Master is told). Recharge 7 d. |
| X's Invisibility | 300 | No random encounters for 24 h. Recharge 2 d. |
| Pegasus Boots / Wind Whistle / navigation items | 0 | As today (menu style, travel, pages). |

Recharge is stored per hero as `itemCooldowns[name] = readyAt`. Locked items: the equipment modal shows items
the hero has not unlocked greyed with a lock and the unlock hint from `itemRegistry.ts` (purchase, temple chest,
Pegasus); the hands cannot equip a locked item. The Game Master can unlock any item for a hero from the
Compendium.

## C. Classes (task 35) — `src/lib/services/stats/ClassPassives.ts`

Each class gets one passive that the loop feels. `classPassive(jobClass)` returns a typed object the engine reads.
The class tree is 4 base classes, 8 advanced classes (one base parent each, unlocked at that parent's class level 10)
and 3 crown classes (two advanced parents each, both at class level 10). An advanced class is its parent's passive
plus one nudge made only of existing `ClassPassive` fields, so no engine changed for them.

| Class | Passive |
| --- | --- |
| Warrior | Braces like a wall: Defend takes a quarter of the strike instead of half. |
| Mage | Items and abilities cost 25 % less MP; wins restore 10 % MP. |
| Thief | +25 % GP from quests and chests; slips away: the parting strike of a Run Away lands at half (the brace factor). |
| Monk | Each chore earns +1 minute on the clock; +1 AP on every win. |
| Knight (Warrior 10) | Warrior's wall (brace 0.25), and every win heals 5 % HP. |
| Berserker (Warrior 10) | Brace 0.35 (Defend takes 35 % of the strike), and every win heals 15 % HP. |
| White Mage (Mage 10) | Mage's 25 % MP discount; wins restore 20 % MP and heal 10 % HP. |
| Black Mage (Mage 10) | 35 % off every MP cost; wins restore 10 % MP. |
| Assassin (Thief 10) | Slips away like the Thief (the parting strike lands at half); +30 % GP from quests and chests. |
| Ranger (Thief 10) | +25 % GP from quests and chests; each chore earns +1 minute on the clock. |
| Martial Artist (Monk 10) | Each chore earns +2 minutes on the clock; +1 AP on every win. |
| Mystic (Monk 10) | +2 AP on every win; wins restore 10 % MP. |
| Paladin (Knight 10 + Mystic 10) | Warrior's brace, and wins heal 10 % HP. |
| Ninja (Assassin 10 + Berserker 10) | Thief's slip-away, and the beast's first strike of every fight is skipped (so is the parting strike, if it is still owed). |
| Sage (White Mage 10 + Mystic 10) | Mage's discount doubled (50 %), and Monk's minute. |

Run Away (QR8, docs/Quest-Rooms-Spec.md 5.6): a run always works for every class. It costs one **parting strike**
(a full beast strike) unless the fight is free. `runChance` stays on the table only as a flag: a class that has it
set (Thief, Assassin, Ninja) slips away, so the parting strike is softened through the brace factor (half, or less
with trained guts), once, even when the hero was also bracing. The number itself is no longer read, and
`escapeChanceAgainst` and its 75/90/50/25 odds are gone. The Ninja's `skipFirstStrike` dodges the parting strike
while it is still owed.

Rules: `calculateLevelUp` adds the class level bonus (`getClassStatBonus`) to max HP/MP on a normal level-up
too. The eight advanced classes and Paladin, Ninja and Sage become pickable in the Class Codex once
`JOB_UNLOCK_REQUIREMENTS` are met (the class levels are on the hero: `stats.classes[jobClass].level`, keyed by the
class name exactly as spelled, spaces included); the Codex shows them sealed with the requirement until then.
Paladin, Ninja and Sage keep their passives when the parents changed (they used to unlock from two base classes);
a hero who already plays one keeps it, and one who met only the old pair may find it sealed again (no migration).
Tests: a spec per passive on the pure function (`tests/unit/ClassPassives.spec.ts`), the tree rules in
`tests/unit/ClassTree.spec.ts`, and the engine hooks that read the passives.
