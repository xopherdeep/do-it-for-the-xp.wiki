## Global Constraints

- Work on a branch `feat/project-towers` in a worktree off `origin/master`; symlink the main checkout's `node_modules` into it. Builders never run git; the lead commits each task with explicit paths.
- Tools: `chemx read` / `chemx q` for reading; run only the spec a task touches with `chemx test tests/unit/<Name>.spec.ts`; no `chemx typecheck`, `chemx verify`, lint or build until the lead's gate after the last task; never raw `pnpm`/`npx`/`jest`.
- Game rules live in pure modules with jest specs; screens stay thin. New components use `<script setup lang="ts">`. Name compound booleans (`isX`, `hasX`): the audit flags inline ones.
- Rewards: `rewardsFor(d)` from `packs/packCommon.ts` (`xp = d*100`, `gp = d*10`, `ap = d`). Bands from `heroBandFor`: little difficulty 1-2, kid 2-5, grown-up 5-13. A kid's chore of difficulty 5 or more requires approval (the Moving House pack's rule).
- Due time of every project chore: `PROJECT_DUE_TIME = "20:00"`.
- Floor bonus: ×1 at the due day rising linearly to ×2 for a floor cleared within the first half of its phase; rounded to one decimal; applies to XP and GP only (never AP); split evenly among the heroes who did at least one of the floor's chores; a remainder goes to the hero who finished the floor's last chore. The bonus changes rewards only, never fights (the game never grows harder).
- One active project per family. Abandoning keeps paid chores, deletes the project's open quests and the tower, leaves no trophy.
- In-world copy goes through the copy catalogue in three voices (`copyFor(key, voice, vars)`); no em dashes in new copy; toasts use `cssClass: "rpg-toast"`, position `middle`; reveal prompts, not Ionic alerts, for in-world moments.
- Loads merge, never wipe family data. New stores join `BACKUP_STORES` (`src/lib/services/core/BackupService.ts`).
- Credits privacy gate (spec section 7): `src/lib/services/copy/credits.ts` with the makers' names and birth years is committed only after the owner confirms in chat that the names and ages may be public (the repository is public).

## Review Focus

1. **Nobody walks upstairs after a floor clears.** If the next floor only woke on arrival, its chores would never reach the board and its dates would pass unseen. Expected: the next floor wakes the moment the floor below clears (and on arrival, whichever comes first; waking twice changes nothing). Pinned in Task 8 ("wakes the next floor when a floor clears").
2. **A kid's chore needs approval.** The kid finishes on time, the Game Master approves two days later. Expected: the floor's clear day is the latest claim time (`completedAt`) of its chores, not the approval day, so the kid keeps the bonus. Pinned in Task 8 ("dates the clear by the claim, not the approval").
3. **The Game Master deletes a project chore** from the quest list mid-project. Expected: a deleted quest no longer counts, so the floor can still clear. Pinned in Task 8 ("ignores a deleted chore").
4. **The same floor settles twice** (a second approval, two phones). Expected: the bonus is paid once and the next floor wakes once. Pinned in Task 8 ("settles a floor once").
5. **An end date too close or in the past.** Expected: the wizard refuses an end date before `minimumEndOn` (one day per phase) and extending refuses a date before today. Pinned in Task 3 and Task 9.

