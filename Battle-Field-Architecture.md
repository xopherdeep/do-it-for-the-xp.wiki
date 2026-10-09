# Battle Field Architecture (rebuilt 2026-10-08)

> How a chore becomes a fight, how the fight ends, and where the code lives.
> Gameplay rules (Task-ATB, HP, rewards) are in [Battle-System-Engine](./Battle-System-Engine.md); this page is the implementation map.

---

## The loop (unchanged, now reliable)

1. A beast is a chore. Its checklist items are the hero's **attacks**.
2. **Attack** opens the checklist; confirming an item deals `maxHealth / tasks` damage.
3. A visible **attack timer** runs (one minute per remaining chore). When it empties the beast strikes, the damage is shown, and it lands when the hero taps through the message.
4. Last item checked = beast defeated. **Rewards are credited immediately**, the outcome is recorded, and only then the Earthbound-style victory text plays.
5. Every exit (victory, escape, game over) returns to where the fight started.

Battles never award 0 XP any more, multi-beast fights hand the next beast forward, and leaving early cannot lose a reward.

---

## Routes

| Kind | Route | Comes from | Returns to |
|------|-------|-----------|------------|
| quest | `/battle/:userId/quest/:questId` | Quest Log → "Fight!" on a beast quest | Quest Log, quest shown as Tamed |
| temple | `/battle/:userId/temple/:templeId/:level/:x/:y` | Temple room → "Fight" | The same temple room, now cleared |
| free | `/battle/:userId/free/:beastIds?` | Room editor "Test Fight", random encounters later | Home Town |

Build links only through `questBattleRoute`, `templeBattleRoute`, `freeBattleRoute` in `battle/battleContext.ts`. `x` is the column, `y` the row.

---

## Code map (`src/app/Console/BattleField/`)

```
BattleField.vue / .ts / _BattleField.scss   thin page: wires the pieces below
battle/
  battleContext.ts     BattleContext from the route; return-route + link helpers
  encounterLoader.ts   quest / temple room / beast ids -> Encounter {enemies, rewards, quest, background}
  battleRewards.ts     GM-authored rewards win, otherwise the health-based formula (+AP)
  battleMenu.ts        BattleMenuAction type
composables/
  useBattleDialog.ts     typing queue, tap-to-advance, append mode (level ups)
  useBattleOutcome.ts    victory (commit + record + celebrate), defeat, escape, leave
  useBattleBackground.ts earthbound-battle-backgrounds canvas; room overrides beat beast layers
  useBattleAudio.ts      SFX + battle / victory BGM
  useAtbDisplay.ts       chores-left bar and timer bar view models
components/
  BattleDialogBox.vue    message box with the command menu inside it
  BattleEnemyStage.vue   name plate, sprite, chores-left bar, attack timer
  XpBattleTaskMenu.vue   the checklist ("Attack")
hud/XpHpMpHud/           hero HP/MP (unchanged)
hooks/useBattlePlayer.ts the HUD's player view model (unchanged)
__tests__/BattleField.spec.ts  a full free fight through the real UI, intro to walk home
```

Engine: `src/lib/services/battle/BattleService.ts` (per-battle reactive state, Task-ATB timer, defend/run, pending damage). Beasts: `BestiaryService` converts a Bestiary beast into an `Enemy`.

Outcomes written elsewhere: quest victories call `recordBattleCompletion` (Quest Log, see [Roadmap](./Roadmap.md) v1 plan); temple victories call `TempleSystem.markRoomCleared` (session memory, not persisted yet).

---

## Deliberate omissions

- **Goods / Abilities** are not on the battle menu. They used to navigate away and silently abandon the fight; they return when items and abilities have in-battle effects ([Equipment-Mechanics](./Equipment-Mechanics.md)).
- **In-page dev tools** (FABs, BattleroomDevTools, battleroom config) were removed; the room editor's "Test Fight" is the way to try a beast.
- **Random encounters** still only tick a counter; wiring them to `freeBattleRoute` is a follow-up.
- Battle music tracks are remote URLs (starmen.net) and are silent offline; local tracks are needed before a native release.
