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

The battle menu gains **Item** between Defend and Run Away. It opens the same bottom sheet style as the task
menu, listing the two hands: name, MP cost, one line of what it does here, and a reason when it can't be used
("Not enough MP", "Already used this fight", "Does nothing here"). Using one costs the MP, plays a sound,
shows one dialog line, and hands the move back to the hero (it does not end the turn).

| Item | MP | In battle | Engine call (new, public, tested) |
| --- | --- | --- | --- |
| Ice Wand | 50 | Freezes the clock's ice: **+10 minutes** on the deadline clock. | `extendClock(ms)` |
| Chronos' Clock | 100 | **Pauses the clock for 15 minutes** (the beast cannot strike while paused). Once per fight. | `freezeClock(ms)` |
| Thor's Hammer | 60 | The beast is stunned: **it skips its next strike** (the clock restarts full after the skipped strike). | `skipNextStrike()` |
| Silver Arrow | 25 | **Sends one chore back to the board**: the fight has one fewer task, the beast's health shrinks by that slice. The chore is not completed, only postponed. Opens the task picker. | `postponeTask(taskId)` |
| Sol's Flare | 100 | **Halves the beast's attack** for the rest of the fight. Once per fight. | `weakenEnemy(0.5)` |
| Fire Wand | 50 | Burns the fuse: **each chore earns 1.5× the minutes** on the clock for the rest of the fight. Once per fight. | `scaleCooldown(1.5)` |
| Bottles | 0 | **Heals 25 % of max HP.** Once per fight. | `updateUserHP` via the store |
| Everything else (Lantern, Bombs, Hook Shot, Pegasus Boots, Wind Whistle, Tesla's Bolt, Gaia's Quake, Night's Light, Gale's Wind, X's Invisibility, the navigation items) | — | "Does nothing here." The sheet shows it greyed with that line. | — |

`useBattleItem(item, ctx)` is pure apart from the store and the service: it returns `{ ok, line, sound }` like
`ItemUse.useItem` does, and `BattleItems.spec.ts` covers every row above plus MP refusal and once-per-fight.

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

| Class | Passive |
| --- | --- |
| Warrior | Braces like a wall: Defend takes a quarter of the strike instead of half. |
| Mage | Items and abilities cost 25 % less MP; wins restore 10 % MP. |
| Thief | +25 % GP from quests and chests; Run Away succeeds 90 % against monsters. |
| Monk | Each chore earns +1 minute on the clock; +1 AP on every win. |
| Paladin (Warrior 10 + Monk 10) | Warrior's brace, and wins heal 10 % HP. |
| Ninja (Thief 10 + Warrior 10) | Thief's run, and the beast's first strike of every fight is skipped. |
| Sage (Mage 10 + Monk 10) | Mage's discount doubled (50 %), and Monk's minute. |

Rules: `calculateLevelUp` adds the class level bonus (`getClassStatBonus`) to max HP/MP on a normal level-up
too. Paladin, Ninja and Sage become pickable in the profile's class picker once `JOB_UNLOCK_REQUIREMENTS`
are met (the class levels are on the hero: `classLevels[jobClass]`); the picker shows them locked with the
requirement until then. Tests: a spec per passive on the pure function and on the engine hooks that read it.
