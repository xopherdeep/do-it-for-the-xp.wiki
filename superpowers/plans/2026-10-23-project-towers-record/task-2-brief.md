### Task 2: Project types as data

**Files:**
- Create: `src/lib/services/core/packs/projects/projectTypes.ts`, `springCleaning.ts`, `movingOut.ts`, `index.ts`
- Test: `tests/unit/projectTypes.spec.ts`

**Interfaces:**
- Consumes: `MovingRoomId`, `MOVING_TEMPLATES`, `MOVING_PHASES` (`packs/movingPack.ts`); `PackBand` (`packCommon.ts`).
- Produces:
  - `type ProjectTypeId = "spring-cleaning" | "moving-out"`
  - `interface ProjectChoreSuggestion { slug: string; name: string; rooms: readonly MovingRoomId[] | "house"; difficulty: number; who: PackBand | "any" | "team"; beastId?: string; minutes?: number }`
  - `interface ProjectPhase { id: string; name: string; share: number; chores: readonly ProjectChoreSuggestion[] }`
  - `interface ProjectType { id: ProjectTypeId; name: string; towerName: string; element: string; defaultDays: number; phases: readonly ProjectPhase[]; finale: ProjectChoreSuggestion }`
  - `PROJECT_TYPES: Readonly<Record<ProjectTypeId, ProjectType>>`, `projectTypeOf(id: string): ProjectType | undefined`

- [ ] **Step 1: Write the failing tests** (`it.each(Object.values(PROJECT_TYPES))`): shares sum to 1 (to 1e-9); every phase has at least one chore; slugs are unique within a type; every difficulty is on the Fibonacci slider (1, 2, 3, 5, 8, 13); `finale.difficulty >= 8`; `springCleaning` has phases `["declutter", "deep-clean", "organize", "final-inspection"]` with shares `[0.3, 0.4, 0.2, 0.1]`, `defaultDays` 14, `towerName` "The Spring Spire", finale name "The Final Inspection"; `movingOut` has phases `["declutter", "quiet", "living", "last"]` (the Moving House pack's own phases, `unpack` and `camp` left out), `defaultDays` 28, finale name "Hand Over the Keys" with the `load-van` template's difficulty and beast.
- [ ] **Step 2: Run** `chemx test tests/unit/projectTypes.spec.ts`. Expected: FAIL (module missing).
- [ ] **Step 3: Implement.** `movingOut.ts` maps `MOVING_TEMPLATES` of those four phases into suggestions (template `rooms` to `rooms`, a template with no rooms to `"house"`, `who` as is); shares `[0.3, 0.3, 0.3, 0.1]`; element `"earth"`. `springCleaning.ts` is new content: 4-8 chores per phase across kitchen, bathroom, bedroom, living, garage, storage and `"house"`, sized by band (e.g. little: "Match the socks" 1; kid: "Clear under the bed" 3; grown-up: "Deep clean the oven" 8); element `"wind"`; finale `who: "team"`, difficulty 8.
- [ ] **Step 4: Run** the spec. Expected: PASS.
- [ ] **Step 5: Lead commits** `feat(projects): Spring Cleaning and Moving Out project types as data`.

