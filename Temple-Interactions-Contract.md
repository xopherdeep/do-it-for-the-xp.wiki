# Temple interactions v2 (2026-10-10): every room type does something, every equipped item works

Files: src/app/Console/TempleGrounds/TempleGrounds.{vue,ts,scss}, src/hooks/temples/useTemple.ts, src/lib/engine/core/dungeons/TempleSystem.ts (only if a room effect needs engine state), a NEW service src/lib/services/temples/RoomInteractions.ts and src/lib/services/temples/ItemUse.ts, tests under tests/unit/. Room vocabulary: src/lib/engine/dungeons/roomTypes.ts; layouts: src/lib/engine/temples/*.ts; progress per hero: TempleSystem (cleared rooms, keys, map, compass, position). Sounds via `play$fx(key)` (valid keys: see src/assets/fx/index.ts: restoreHP, restoreMP, damage, useKey, openChest, takeItem, secret, teleport? (if absent use "okdesuka"), error, loot, yes, no, fillPoints). Toasts are themed already; use `position: "top"`. Hero stats through `useUserStore()` (updateUserHP, updateUserGP, persistUser; add `updateUserMP` if missing, mirroring updateUserHP).

## Room action sheets (`showRoomActions` in TempleGrounds.ts; move the per-type logic into RoomInteractions.ts so it is testable)
Every type gets a header in the temple's voice, one or two actions, and an effect. "Once" means once per hero per temple visit (remember in TempleSystem progress or a per-session map keyed by temple+level+position).
- entrance: header "The way out is behind you." Actions: Leave Temple (exists; keep the world-return routing).
- empty: "An empty room. Dust and echoes." Actions: Look around → once, 1 in 3 chance to find 1-5 GP ("You found 3 GP under a stone!") else a flavour line.
- gate: "A great gate, sealed." If the temple's boss room is cleared OR the hero holds the master key: action Open the gate → mark the temple cleared for this hero (TempleSystem: add `markTempleCleared`), award the temple's reward (xp 150 / gp 50 / ap 3 unless the layout defines content.reward), play `secret`, show a victory toast, return to the world. Otherwise: "It will not budge. The master key, or the beast that guards it, must come first."
- health (H__P): "A spring of clear water." Action: Drink → once: restore content.healthPoints (default 10) HP, `restoreHP`, toast "+10 HP". After: "The spring is still."
- mana (M__P): same with MP and `restoreMP`.
- camp (CAMP): "A safe place to rest." Action: Make camp → once: restore HP and MP to full, `restoreAll`.
- trap (_XX_, FPIT): ON ENTERING (not the sheet): if content.avoidable, the sheet opens first with "Jump across" (agility >= 8 or 50%: safe, else damage) / "Walk through" (damage); otherwise damage lands immediately: content.damage (default 5) HP via updateUserHP, `damage`, a screen shake class on the game area for 400 ms, toast "The {trapType} trap bites: -5 HP". Once per visit. At 0 HP the hero is admitted to the Hospital like a lost battle (`hurtHero` calls `admitToHospital`: full HP and MP, the flat bill, the family told; the temple says "You were carried to the Hospital." and then routes to the `hospital` screen with `?admitted=1`). The `game-over` splash is no longer used.
- puzzle (PUZL): "Glyphs cover the wall." Action: Study the glyphs → a riddle alert: 3 riddles keyed by content.puzzleType (fallback: a generic one) each with 3 choices; correct → unlocks every locked door of this room and the rooms it leads to (TempleSystem unlockDoor), `secret`, toast "The glyphs fade. A door unlocks."; wrong → -3 HP, "Wrong. The wall glows hot."; solved once.
- teleport: exists. Header "A shimmering circle." Keep.
- shop: "Can I interest you in my wares?" Action: View wares → an alert listing content.specialItem (and "Potion of Vigor: restore 20 HP, 15 GP" always) with the hero's GP; buying deducts GP (updateUserGP negative wallet), gives the effect (potion = heal now; special item = added to `user.inventory` as `{ name, source: templeId }`), plays `buyItem`; not enough GP → `error` + "Not enough GP".
- loot / key / master-key / map / compass: chests exist (processChestItems); keep. Header per chest content: "A chest!" / "An old chest, already opened."
- monster / miniboss / boss: Fight exists. When cleared: header "Nothing left here but the smell." Action: Search the room → once, 1 in 2 chance of 2-8 GP.
- stairs up/down (ST_U/ST_D): "Stairs lead {up|down}." Action: Climb → change level via TempleSystem (there is a level concept: currentLevel); if the layout has no such level, "The stairs are blocked by rubble."
- pit (PIT_): on entering: fall to the floor below if it exists (-5 HP, `damage`), else -5 HP and stay.
- void: unreachable (movement already blocks it); if reached, "Nothing but dark." no actions.
- secret (SCRT): hidden on the map until entered; header "A hidden chamber!" with a one-time chest of 20 GP.
- save (SAVE): "A quiet alcove." Action: Save → TempleSystem persists position (already does on every move): toast "Your journey is saved."
Unknown type → header "Something strange." and only Cancel.

## Equipment from the dungeon footer
- Footer hand slots show the ITEM NAME (short: strip apostrophe names to <= 12 chars with an ellipsis) instead of "Left"/"Right"; empty slots keep "Left"/"Right" dimmed.
- Tapping a slot calls `useItem(item, context)` from ItemUse.ts with `{ userId, templeId, level, position, room, exits }`:
  - navigation items (My Quests, Book Of Spells, Goods, Wallet, Portal Home): run their existing `click` from useEquipmentItems() (look the definition up by faIcon: the stored copy has no functions).
  - Lantern: grants the temple map and compass for this hero (TempleSystem has `hasMap`/`hasCompass` style progress; set both), `secret`, toast "The lantern shows the way: map and compass revealed." Costs 10 MP; refuse with `error` and "Not enough MP" when short.
  - Bottles: restore 25% of max HP (`restoreHP`), once per temple visit; after: "Your bottles are empty."
  - Bombs: if the hero faces a locked door (any locked side of the current room), unlock the first one, `explosion`-like sound (use `damage`), shake, costs 15 MP; else "Nothing to blow up here."
  - Hook Shot: if an adjacent room is a pit/void with a room beyond it in the same direction, jump to that room (TempleSystem moveToPosition skipping the hazard); else "Nothing to latch onto."
  - Fire Wand / Ice Wand / Sol's Flare / Tesla's Bolt / Gaia's Quake / Thor's Hammer / Silver Arrow: toast "{name} wants a fight: use it in battle." (no battle wiring in this task).
  - Pegasus Boots, Wind Whistle, Chronos' Clock, Night's Light, Gale's Wind, X's Invisibility: toast with the item's description and "(coming soon)".
  - MP costs: parse the leading "NNMP" from the item's desc when present, else the costs above.
- Hand slot tap feedback: `play$fx("select")` then the effect's own sound.

## Tests
tests/unit/RoomInteractions.spec.ts: for every room type listed, `roomActions(room, context)` returns the header and action labels specified; effects (drink once, gate sealed vs open, puzzle right/wrong, trap damage, shop purchase and refusal) mutate the Pinia user store as specified. tests/unit/ItemUse.spec.ts: navigation runs click, Lantern grants map+compass and charges MP, Bombs unlock a locked side, Bottles heal once, wands refuse. Keep `pnpm typecheck` clean, `pnpm lint` 0 errors, `pnpm test` green (the existing temple specs must stay green).
