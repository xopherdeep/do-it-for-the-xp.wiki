# Task 2 report: project types as data (board #1541, @sonnet-pt2)

Status: DONE_WITH_CONCERNS (two small decisions for the lead, below).

## What I built
All under `src/lib/services/core/packs/projects/`, pure data, no Vue, no storage.

- `projectTypes.ts`: `ProjectTypeId`, `ProjectChoreSuggestion`, `ProjectPhase`, `ProjectType` exactly as the brief types them; `PROJECT_TYPES` (`Readonly<Record<ProjectTypeId, ProjectType>>`); `projectTypeOf(id)` (own-key check, so `"toString"` and `"constructor"` give `undefined`).
- `springCleaning.ts`: `SPRING_CLEANING`, new content (table below).
- `movingOut.ts`: `MOVING_OUT`, built from `MOVING_TEMPLATES` and `MOVING_PHASES` (the four kept phases: 5 + 9 + 6 + 9 = 29 chores); exports `nearestDifficulty` (the R7 helper).
- `index.ts`: re-exports `PROJECT_TYPES`, `projectTypeOf` and the four types.
- `tests/unit/projectTypes.spec.ts`: 39 cases.

Moving Out details:
- Phase ids `declutter, quiet, living, last`, shares `[0.3, 0.3, 0.3, 0.1]`, names with the leading number stripped ("Declutter and Donate", "Pack the Quiet Rooms", "Bedrooms and Living Rooms", "Kitchen and Bathrooms Last"). `day`, `unpack` and `camp` are left out.
- Suggestion: `slug` = template slug, `name` = `quest`, `rooms` = a copy of the template's `rooms` or `"house"`, `who` as is (a per-hero template keeps its band; the interface has no per-hero flag), `minutes` = the template's base `minutes`.
- `beastId` = `beast-move-<slug>`: the template's `beast` field is a display name ("Tape Gremlin"); the id the pack gives the quest's beast is built inside `buildMovingPack` as `` `beast-move-${slug}` ``, so a later task adopting the same beast uses that id. The format is duplicated in a local `movingBeastId` helper (movingPack.ts does not export it; I did not touch that file).
- R7: `nearestDifficulty` rounds to the nearest of 1, 2, 3, 5, 8, 13, a tie rounds up (2.5 gives 3, 4 gives 5, 6.5 gives 8). Every current template is already on the slider, so today it changes nothing.
- Finale: slug `hand-over-the-keys`, "Hand Over the Keys", `rooms: "house"`, `who: "team"`, difficulty `Math.max(8, nearestDifficulty(load-van.difficulty))` = 13, `beastId` `beast-move-load-van`, minutes 180 (the van's). element `"earth"`, `defaultDays` 28.
- A missing phase or `load-van` template throws a clear error at import (a content bug the spec would show at once).

Spring Cleaning: id `spring-cleaning`, name "Spring Cleaning", `towerName` "The Spring Spire", element `"wind"`, `defaultDays` 14, phases Declutter 0.3, Deep Clean 0.4, Organize 0.2, Final Inspection 0.1 (ids `declutter, deep-clean, organize, final-inspection`). No chore has a `beastId` (the library picks). Finale: "The Final Inspection", slug `the-final-inspection`, `rooms: "house"`, team, difficulty 8, 60 min.

## Spring Cleaning chore list (30 chores + the finale; fix round 1 moved the window chore to a kid and added Fluff the Cushions)

Band ranges follow `heroBandFor`: little 1-2, kid 2-5, grown-up 5-13. A kid chore of 5 needs approval in the pack's rule (Vacuum the Floors is the only one).

| Phase (share) | Chore | Room | Who | Size | Min |
|---|---|---|---|---|---|
| Declutter (0.3) | Sort Your Toys | bedroom | little | 2 | 15 |
| | Clear Under the Bed | bedroom | kid | 3 | 20 |
| | Bag the Outgrown Clothes | bedroom | kid | 3 | 30 |
| | Give Away Old Books | living | kid | 3 | 30 |
| | Toss the Expired Food | kitchen | grown-up | 5 | 45 |
| | Sort the Storage Boxes | storage | grown-up | 8 | 90 |
| | Sort the Garage Pile | garage | grown-up | 8 | 120 |
| | Make the Donation Run | house | grown-up | 5 | 60 |
| Deep Clean (0.4) | Wipe the Doorknobs and Switches | house | anyone | 2 | 15 |
| | Shine the Sink and Mirror | bathroom | kid | 3 | 25 |
| | Vacuum the Floors | house | kid | 5 | 45 |
| | Deep Clean the Oven | kitchen | grown-up | 8 | 90 |
| | Scrub the Tub and Tiles | bathroom | grown-up | 8 | 75 |
| | Wash All the Bedding | bedroom | grown-up | 5 | 90 |
| | Wash the Windows | house | team | 8 | 120 |
| | Shampoo the Carpet and Couch | living | grown-up | 13 | 180 |
| Organize (0.2) | Match the Socks | bedroom | little | 1 | 10 |
| | Fill the Toy Bins | bedroom | little | 2 | 15 |
| | Straighten Your Closet | bedroom | kid | 3 | 30 |
| | Put the Books in Order | living | kid | 3 | 30 |
| | Label the Storage Boxes | storage | kid | 3 | 30 |
| | Organize the Pantry | kitchen | grown-up | 5 | 60 |
| | Organize the Bathroom Cabinet | bathroom | grown-up | 5 | 30 |
| | Set Up the Garage Shelves | garage | grown-up | 8 | 120 |
| Final Inspection (0.1) | Fluff the Cushions | living | little | 1 | 10 |
| | Open the Windows for Fresh Air | house | kid | 2 | 5 |
| | Make the Beds Tight | bedroom | kid | 2 | 15 |
| | Take Out the Last Trash | house | kid | 3 | 20 |
| | Give the Kitchen a Last Wipe | kitchen | grown-up | 5 | 30 |
| | Spot Check Every Room | house | grown-up | 5 | 45 |
| Roof (finale) | The Final Inspection | house | team | 8 | 60 |

The brief's three examples are in as written: Match the Socks (little, 1), Clear Under the Bed (kid, 3), Deep Clean the Oven (grown-up, 8). "Wipe the Doorknobs and Switches" is the one "anyone" chore (size 2, which fits a little or a kid).

## TDD evidence
RED (spec written first, no implementation):
```
$ CHEMX_AGENT_ID=@sonnet-pt2 chemx test tests/unit/projectTypes.spec.ts
  ✖ Test Failures (1 failed out of 1)
    ✖ Test suite failed to run
      tests/unit/projectTypes.spec.ts:7:68 ... error TS2307: Cannot find module '@/lib/services/core/packs/projects' or its corresponding type declarations.
```
GREEN (after the implementation, and again after the final chore-name tweaks):
```
$ CHEMX_AGENT_ID=@sonnet-pt2 chemx test tests/unit/projectTypes.spec.ts
  ✔ All tests passed (39 passed in 11850ms)
```
The spec runs `describe.each(Object.values(PROJECT_TYPES))` for: shares sum to 1 (1e-9), every phase has a chore and a name, unique slugs (finale included), every difficulty on 1/2/3/5/8/13, finale difficulty at least 8 and team, rooms are real room kinds or "house", each chore fits its band's range, names short with no em or en dashes, minutes 5-180. Then the Spring Cleaning and Moving Out specifics from the brief, `projectTypeOf`, and `nearestDifficulty` (including ties). The spec carries the same DB mock block as `movingPack.spec.ts`, because `movingOut.ts` imports the pack, which pulls in `BackupService`.

## Files changed (all new, nothing existing edited, so no locks were needed)
- `/home/xopher/www/x/do-it-for-the-xp/.claude/worktrees/feat+project-towers/src/lib/services/core/packs/projects/projectTypes.ts`
- `/home/xopher/www/x/do-it-for-the-xp/.claude/worktrees/feat+project-towers/src/lib/services/core/packs/projects/springCleaning.ts`
- `/home/xopher/www/x/do-it-for-the-xp/.claude/worktrees/feat+project-towers/src/lib/services/core/packs/projects/movingOut.ts`
- `/home/xopher/www/x/do-it-for-the-xp/.claude/worktrees/feat+project-towers/src/lib/services/core/packs/projects/index.ts`
- `/home/xopher/www/x/do-it-for-the-xp/.claude/worktrees/feat+project-towers/tests/unit/projectTypes.spec.ts`

## Self-review
- Matches the brief's interfaces field for field. No typecheck or lint run (house rules); I wrote the types to the pack's real signatures (`PackBand`, `MovingRoomId`, `(typeof MOVING_TEMPLATES)[number]`) so the gate should be clean.
- Import cycle avoided: `projectTypes.ts` holds the registry and imports the two data files; the data files import only types from it (erased). The slider steps therefore live in `movingOut.ts` as a private constant, not exported from `projectTypes.ts`.
- No compound inline booleans, functions are tiny, no hex or em dashes.

## Concerns for the lead
1. **Moving Out `towerName`** is not in the brief or the spec; I chose "The Moving Keep" (a keep is a tower, and you hand over the keys). It is one string in `movingOut.ts` if the owner wants another.
2. **Per-hero chores** (a template with `hero: true`, one quest for each hero of the band) lose that flag: `ProjectChoreSuggestion` has no field for it, and the brief fixes the interface. Task 3's "pre-assigned by age" step can still make one chore per hero of the `who` band, but if the builder should mirror the pack (one "Keep, Donate, Trash" per kid) it needs a `perHero?: boolean` field added later. Also `minutes` is the template's base time (the pack adds minutes for each extra room via `scale`; I did not carry that).
3. **`beast-move-<slug>`** is a duplicated string format (see above). If a later task would rather share it, export a small `movingBeastId` from `movingPack.ts` and import it here.

---

# Fix report (lead's rulings on the concerns)

Status: DONE. Rulings 1 (keep "The Moving Keep") needed no change.

## What changed
- **Per-hero flag (ruling 2).** `ProjectChoreSuggestion` in `projects/projectTypes.ts` gains `perHero?: boolean` ("One chore for each hero of the band, not one shared"). `movingOut.ts` sets `perHero: true` on every suggestion whose template has `hero: true` (the key is left out otherwise). New spec case "marks a chore that is one for each hero as perHero, and no other": each Moving Out suggestion has `perHero` true exactly when its template has `hero: true`, and at least one such template is in the four kept phases.
- **Beast id helper (ruling 3).** `movingPack.ts` (locked first with `CHEMX_AGENT_ID=@sonnet-pt2 chemx team lock acquire`) now exports `movingBeastId = (slug) => \`beast-move-${slug}\`` beside `backgroundsFor`, and `buildMovingPack`'s `addBeast` uses it (`const id = movingBeastId(slug);`; the daily beasts go through the same function). `movingOut.ts` imports it from `../movingPack` and its local copy is deleted. The only edit to `movingPack.ts` is those 4 added and 1 changed lines.

## Commands and results
```
$ CHEMX_AGENT_ID=@sonnet-pt2 chemx test tests/unit/projectTypes.spec.ts
  ✔ All tests passed (40 passed in 13296ms)
$ CHEMX_AGENT_ID=@sonnet-pt2 chemx test tests/unit/movingPack.spec.ts
  ✔ All tests passed (25 passed in 13955ms)
```

## Files changed in this fix
- `src/lib/services/core/packs/movingPack.ts` (export `movingBeastId`, use it in `addBeast`)
- `src/lib/services/core/packs/projects/projectTypes.ts` (`perHero?`)
- `src/lib/services/core/packs/projects/movingOut.ts` (set `perHero`, import `movingBeastId`)
- `tests/unit/projectTypes.spec.ts` (one new case)

The chore list (a later task) expands `perHero` chores per hero; nothing here builds that.

---

# Fix report, round 1 (review finding: a little hero opening upstairs windows)

Status: DONE.

## Change
- `springCleaning.ts`: "Open the Windows for Fresh Air" is now `kid`, difficulty 2 (was `little`, 1; a child of 8 or under should not open every window of the house). Added a safe little chore to Final Inspection: "Fluff the Cushions" (slug `fluff-cushions`, living, little, difficulty 1, 10 min). The phase now has 6 chores (limit 4-8), and the Spring Cleaning list is 30 chores plus the finale; the table above is updated.
- `projectTypes.spec.ts`: one new case, "keeps a little chore on the Final Inspection floor, and the window chore with a kid".

## Command and result
```
$ CHEMX_AGENT_ID=@sonnet-pt2 chemx test tests/unit/projectTypes.spec.ts
  ✔ All tests passed (41 passed in 13023ms)
```

Files changed in this round: `src/lib/services/core/packs/projects/springCleaning.ts`, `tests/unit/projectTypes.spec.ts`.
