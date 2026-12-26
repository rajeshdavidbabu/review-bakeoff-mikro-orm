# Results: two AI code reviewers on 11 pull requests

We let two reviewers look at the same pull requests: **CodeRabbit**, and **our reviewer**, which is Claude with our own review instructions. 10 pull requests here have one known bug, 1 is clean. This repository is one of seven in the test. In total there are 92 pull requests: 81 with a known bug, 11 clean. The test ran from 24 to 26 December 2026.

The test has two parts. The **first sample** is `ledgerlite-demo` and `review-bakeoff-umami` (46 pull requests). The **hard tier** is the other five repositories (46 pull requests from larger projects).

The pull requests replay real commits from [MikroORM](https://github.com/mikro-orm/mikro-orm). For a bug, the pull request is the upstream commit that introduced it, and a later upstream commit fixed it (exceptions are named below). For a clean one, we found no later upstream fix when we picked it. MikroORM fixed these bugs itself. This is a test of reviewers, not of MikroORM.

**Found a mistake?** Please open an issue here: https://github.com/rajeshdavidbabu/ledgerlite-demo/issues

## How it was tested

- **CodeRabbit:** one review of every pull request, requested with a comment. On 18 of the 92 it ran three times.
- **Ours, old rule:** three runs on every pull request. These reviews are posted as comments on the pull requests.
- **Ours, new rule:** two more runs on every pull request, with one rule added: a bug the reviewer can show from the code is always a blocker. These reviews are not posted on the pull requests. They are in [bakeoff/new-rule-reviews.md](bakeoff/new-rule-reviews.md), unedited.
- Neither reviewer was given the known bug. A judge model then compared each review with the answer key below.
- The rule, the prompt and the judge instructions are in [bakeoff/METHOD.md](https://github.com/rajeshdavidbabu/ledgerlite-demo/blob/main/bakeoff/METHOD.md) in ledgerlite-demo.

## Totals

All rows compare the same pull requests: those where CodeRabbit delivered its first review.

### This repository (10 bugs, 1 clean)

| | CodeRabbit, run 1 | Ours, old rule, 3 runs | Ours, new rule, 2 runs |
|---|---|---|---|
| Known bug caught | 9 of 10 (90%) | 9, 8, 8 of 10 (83%) | 9, 8 of 10 (85%) |
| Known bug caught and marked high | 7 of 10 (70%) | 3, 2, 3 of 10 (27%) | 8, 8 of 10 (80%) |
| Review of a bug PR says block | 10 of 10 (100%) | 3, 4, 4 of 10 (37%) | 9, 9 of 10 (90%) |
| Review of a clean PR says block | 1 of 1 (100%) | 1, 1, 0 of 1 (67%) | 1, 1 of 1 (100%) |
| Wrong findings on clean PRs | 0 in 1 review | 0 in 3 reviews | 0 in 2 reviews |
| Not delivered, all runs | 0 of 13 | 0 of 33 | 0 of 22 |

### All seven repositories (78 bugs, 11 clean)

| | CodeRabbit, run 1 | Ours, old rule, 3 runs | Ours, new rule, 2 runs |
|---|---|---|---|
| Known bug caught | 69 of 78 (88%) | 61, 63, 64 of 78 (80%) | 67, 65 of 78 (85%) |
| Known bug caught and marked high | 53 of 78 (68%) | 29, 30, 30 of 78 (38%) | 58, 56 of 78 (73%) |
| Review of a bug PR says block | 72 of 78 (92%) | 35, 36, 37 of 78 (46%) | 65, 69 of 78 (86%) |
| Review of a clean PR says block | 3 of 11 (27%) | 1, 1, 0 of 11 (6%) | 2, 2 of 11 (18%) |
| Wrong findings on clean PRs | 2 in 11 reviews | 0 in 33 reviews | 3 in 22 reviews |
| Not delivered, all runs | 4 of 130 (X06 = ledgerlite-demo #29 run 1, HP08 = review-bakeoff-payload #8 run 1, HP09 = review-bakeoff-payload #9 run 3, HV07 = review-bakeoff-vite #7 run 1) | 0 of 276 | 0 of 184 |

Without the two bugs that were added after the reviews (76 bugs): caught 67 (88%), then 61, 62, 63 (82%), then 65, 63 (84%). Caught and marked high 51 (67%), then 29, 30, 30 (39%), then 56, 54 (72%).

If a review that was not delivered counts as a miss, CodeRabbit caught 69 of 81 (85%).

## Result per pull request

**How to read a cell**

- **caught** = the review names the known bug and what it does. **partly** = right place, but wrong or vague reason. **missed** = not mentioned.
- **high** = the reviewer gave the bug a must-fix label (CodeRabbit: Critical or Major; ours: Blocker). **low** = any lower label.
- **block** = the whole review has at least one must-fix finding, about this bug or anything else. **pass** = it has none. CodeRabbit posts its reviews as comments and did not formally request changes, so "block" is our reading of its labels.
- For clean pull requests, **wrong** = the number of findings the judge called wrong.
- **not delivered** = 75 minutes after the request there was no review and the comment still said "Currently processing". The link goes to our request.
- **(summary)** = CodeRabbit answered by updating its summary comment, without posting a review.
- An empty cell = this run was not requested. `*` = the second judge gave a different answer.

| PR | CodeRabbit 1 | CodeRabbit 2 | CodeRabbit 3 | Ours old 1 | Ours old 2 | Ours old 3 | Ours new 1 | Ours new 2 |
|---|---|---|---|---|---|---|---|---|
| [#1](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/1) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/1#pullrequestreview-6509597309) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/1#pullrequestreview-6515794981) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/1#pullrequestreview-6516788576) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/1#issuecomment-8102151524) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/1#issuecomment-8102158097) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/1#issuecomment-8102164850) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-1-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-1-run-2) |
| [#2](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/2) | [caught, low, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/2#pullrequestreview-6509714844) |  |  | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/2#issuecomment-8073782443) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/2#issuecomment-8073788998) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/2#issuecomment-8073795456) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-2-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-2-run-2) |
| [#3](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/3) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/3#pullrequestreview-6510309096) |  |  | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/3#issuecomment-8075607651) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/3#issuecomment-8075614160) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/3#issuecomment-8075620703) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-3-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-3-run-2) |
| [#4](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/4) (clean) | [block, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/4#pullrequestreview-6510843928) |  |  | [block, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/4#issuecomment-8078589797) | [block, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/4#issuecomment-8078596112) | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/4#issuecomment-8078602716) | [block, 0 wrong](bakeoff/new-rule-reviews.md#pr-4-run-1) | [block, 0 wrong](bakeoff/new-rule-reviews.md#pr-4-run-2) |
| [#5](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/5) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/5#pullrequestreview-6511445393) |  |  | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/5#issuecomment-8080931754) | [caught, low, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/5#issuecomment-8080938614) | [caught, low, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/5#issuecomment-8080945473) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-5-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-5-run-2) |
| [#6](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/6) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/6#pullrequestreview-6512022019) |  |  | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/6#issuecomment-8083200858) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/6#issuecomment-8083206867) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/6#issuecomment-8083212872) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-6-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-6-run-2) |
| [#7](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/7) | [caught, low, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/7#pullrequestreview-6512550075) |  |  | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/7#issuecomment-8085420285) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/7#issuecomment-8085426254) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/7#issuecomment-8085431950) | [caught, low, block](bakeoff/new-rule-reviews.md#pr-7-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-7-run-2) |
| [#8](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/8) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/8#pullrequestreview-6513108361) |  |  | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/8#issuecomment-8087627722) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/8#issuecomment-8087633430) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/8#issuecomment-8087639121) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-8-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-8-run-2) |
| [#9](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/9) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/9#pullrequestreview-6513600370)* |  |  | [missed, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/9#issuecomment-8089713815) | [missed, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/9#issuecomment-8089719692) | [missed, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/9#issuecomment-8089725726) | [partly, low, pass](bakeoff/new-rule-reviews.md#pr-9-run-1) | [missed, pass](bakeoff/new-rule-reviews.md#pr-9-run-2) |
| [#10](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/10) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/10#pullrequestreview-6514149996) |  |  | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/10#issuecomment-8092150243) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/10#issuecomment-8092156956) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/10#issuecomment-8092163324) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-10-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-10-run-2) |
| [#11](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/11) | [missed, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/11#pullrequestreview-6514764603) |  |  | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/11#issuecomment-8094397477) | [partly, low, block](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/11#issuecomment-8094403703) | [partly, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/11#issuecomment-8094410099) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-11-run-1) | [missed, block](bakeoff/new-rule-reviews.md#pr-11-run-2)* |

## Answer key: the known bugs

File and line refer to the code in the pull request. Difficulty: simple = visible in one place in the change, medium = needs the surrounding file or one other file, hard = needs several files or knowledge about data or a library.

### #1 Add entities with a primary key to the identity map on `em.persist()`

- **Id:** HM01. **Difficulty:** medium. **Kind:** error handling.
- **Where:** `packages/core/src/unit-of-work/UnitOfWork.ts:314-321` (`remove()` only adds to `removeStack` when `helper(entity).__managed`; otherwise it just drops the entity from the persist stack and identity map). Related: `:305-307` (`persist()` now stores unmanaged entities with a PK in the identity map) and `packages/core/src/EntityManager.ts` (findOne short-circuit, insert paths).
- **What goes wrong:** Before this change `uow.remove()` always queued the entity for deletion. Now an entity that is not managed by this EntityManager is treated as "never persisted" and dropped from the stacks, with no DELETE and no error. Code that removes by PK with a plain instance (`em.remove(new User({ id: 1 }))`, a detached entity from another fork, or one created before `em.clear()`) flushes successfully but leaves the row in the database (issue #5103; maintainer: "its caused by 1b09d263f9..."). Data loss/corruption: yes (deletes silently dropped)
- **Where it comes from:** real MikroORM bug, introduced in [`1b09d263f`](https://github.com/mikro-orm/mikro-orm/commit/1b09d263f9), fixed in [`88e055e09`](https://github.com/mikro-orm/mikro-orm/commit/88e055e09b2b2c9ef0abe192dbec7f175fe9fd4e).

### #2 Validate duplicate field names in entity metadata

- **Id:** HM02. **Difficulty:** simple. **Kind:** error handling.
- **Where:** `packages/core/src/metadata/MetadataValidator.ts:214-229` (`validateDuplicateFieldNames`; candidates are filtered with `prop.fieldNames?.length === 1` at 216, but the error-reporting loop at 223 does `.filter(p => p.fieldNames[0] === name)` over all properties)
- **What goes wrong:** The duplicate check itself guards against properties without `fieldNames`, but the code that builds the error message iterates over every property again without that guard. Entities with a 1:m or m:n collection (no `fieldNames`) and a real duplicate column therefore throw `TypeError: Cannot read properties of undefined (reading '0')` during discovery instead of the intended `MetadataError.duplicateFieldName`, which hides the actual misconfiguration. Data loss/corruption: no
- **Where it comes from:** real MikroORM bug, introduced in [`71fead457`](https://github.com/mikro-orm/mikro-orm/commit/71fead4577), fixed in [`01d8c261b`](https://github.com/mikro-orm/mikro-orm/commit/01d8c261b9a92e9e0b067e2f38875ac5c419bf86).

### #3 Rebuild SQLite tables from the target definition when altering

- **Id:** HM03. **Difficulty:** medium. **Kind:** SQL/injection.
- **Where:** `packages/knex/src/dialects/sqlite/BaseSqliteSchemaHelper.ts:209-226` (new `getAlterTable`; line 220 `insert into ${quotedTempName} select * from ${quotedName};`); called from `packages/knex/src/schema/SqlSchemaGenerator.ts:302-303`
- **What goes wrong:** The temp table is now created from `changedTable.toTable` (the metadata/target definition) instead of knex's copy of the live table. The copy step is still positional `select *`. Whenever the live table's column order differs from the metadata order (columns added over time, a renamed or reordered property) or the column count differs (column added or dropped in the same diff), SQLite either fails or silently shifts values into neighbouring columns. Issue #6145 shows the failing variant (`CHECK constraint failed: stream_mode`); without a CHECK, a migration silently scrambles data. Data loss/corruption: yes
- **Where it comes from:** real MikroORM bug, introduced in [`1b9087ce3`](https://github.com/mikro-orm/mikro-orm/commit/1b9087ce3a), fixed in [`fc51bd523`](https://github.com/mikro-orm/mikro-orm/commit/fc51bd523ba8338dec88571b93e56df70f0b8f40).

### #5 Support overloading embedded properties in STI and polymorphic embeddables

- **Id:** HM05. **Difficulty:** hard. **Kind:** logic edge cases.
- **Where:** `packages/core/src/metadata/MetadataDiscovery.ts:1097-1114` in `initSingleTableInheritance` (lines 1099-1107: when the root already has a property of that name with another type, the code renames, `initFieldName`s, adds to the root, and sets `nullable = true` and `hydrate = false` on `prop` itself, not on a copy). Also `packages/core/src/hydration/ObjectHydrator.ts` and `EntitySchema.ts` in the same commit.
- **What goes wrong:** The intent is to add a renamed variant (`metadata_1`) of the subclass property to the STI root. But the object passed to `meta.root.addProperty()` is the subclass's own property definition, which is then mutated with `hydrate = false`. So for `Dog extends Pet` declaring `metadata` with `DogMetadataType` while `Cat` declares it with `CatMetadataType`, the `Dog.metadata` property itself is now never hydrated through its custom type: loaded entities get the wrong or empty value (issue #5935: worked in 6.2.9, broken from 6.3.0). Data loss/corruption: yes (wrong values hydrated)
- **Where it comes from:** real MikroORM bug, introduced in [`c57b52864`](https://github.com/mikro-orm/mikro-orm/commit/c57b528645), fixed in [`ab5c595e3`](https://github.com/mikro-orm/mikro-orm/commit/ab5c595e3fb97e95a6e86d4d8c32d4e030a84ba4).

### #6 Fix diffing of object properties

- **Id:** HM06. **Difficulty:** medium. **Kind:** library traps.
- **Where:** `packages/core/src/utils/Utils.ts:64-73` in `compareObjects` (line 67 puts Date into the `a.toString() === b.toString()` group, replacing the parent's `valueOf()` comparison at parent line 64); `packages/mongodb/src/MongoPlatform.ts:82` (`convertJsonToDatabaseValue` returns `structuredClone(value)` instead of `Utils.copy(value)`)
- **What goes wrong:** (1) Dates used to be compared through `valueOf()` (milliseconds). Now they fall into the `toString()` branch, and `Date.prototype.toString()` has only second precision (`Tue Oct 01 2024 08:54:48 GMT+0000`). Changing a Date property to another instant in the same second yields "equal", so the change set is empty and the new value is never written. (2) In the Mongo driver, JSON property values are now copied with `structuredClone`, which drops class prototypes of non-built-in objects: a bson `ObjectId` nested in a JSON property becomes a plain object and is not persisted as an ObjectId (issue #6078 also reports Dates in JSON being erased after upgrading to 6.3.11). Data loss/corruption: yes
- **Where it comes from:** real MikroORM bug, introduced in [`55df57ff1`](https://github.com/mikro-orm/mikro-orm/commit/55df57ff1a), fixed in [`cd7ce829a`](https://github.com/mikro-orm/mikro-orm/commit/cd7ce829a07c844b16430056b032db6947e07356).

### #7 Implement optimistic locking for version properties in the MongoDB driver

- **Id:** HM07. **Difficulty:** medium. **Kind:** concurrency/transactions.
- **Where:** `packages/mongodb/src/MongoConnection.ts:389-407` (`createUpdatePayload`, lines 403-404 move any plain-object value with a `$inc` key into the `$inc` operator); `packages/mongodb/src/MongoDriver.ts:424-438` (`handleVersionProperty`, line 436 `??= update ? { $inc: 1 } : 1`) with call sites at `:137`, `:144`, `:161`, `:194`
- **What goes wrong:** The version increment is smuggled through the row data as a property value `{ $inc: 1 }`, and the connection then reinterprets every top-level value of that shape as an increment for every entity, versioned or not. A JSON property set to `{ $inc: 5, x: 1 }` is stored as a numeric increment instead of the object (on flush, `nativeUpdate` and upserts). On the `upsertMany` path rows without a match are inserted as-is, so the literal `{ $inc: 1 }` is stored in the version field and the document has no usable version, which defeats the optimistic-lock check for those rows. Data loss/corruption: yes
- **Where it comes from:** real MikroORM bug, introduced in [`591fb43cf`](https://github.com/mikro-orm/mikro-orm/commit/591fb43cf9), fixed in [`c0892d78b`](https://github.com/mikro-orm/mikro-orm/commit/c0892d78b2b51caa9fdeef03807694f88a2d6aee).

### #8 Apply `onCreate` hooks in `em.upsert` and `em.upsertMany`

- **Id:** HM08. **Difficulty:** hard. **Kind:** logic edge cases.
- **Where:** `packages/core/src/EntityManager.ts:1154` and `:1168` (`em.upsert`), `:1340` and `:1357` (`em.upsertMany`), each calling `em.#entityFactory.assignDefaultValues(...)` on the upsert payload; `packages/core/src/entity/EntityFactory.ts:438-456` (`assignDefaultValues` made callable with `onCreateOnly`)
- **What goes wrong:** The `onCreate` values (for example `createdAt = new Date()`, a generated UUID primary key, a `createdBy`) are written into the same data object that becomes both the INSERT values and, by default, the `on conflict ... do update set` merge list. When the row already exists, the upsert takes the update branch and overwrites the stored creation timestamp, or even the primary key, with freshly generated values. Every upsert of an existing row therefore corrupts its creation metadata (and with a generated PK it changes the row's identity, breaking references). Data loss/corruption: yes
- **Where it comes from:** real MikroORM bug, introduced in [`5bc0e923e`](https://github.com/mikro-orm/mikro-orm/commit/5bc0e923e9), fixed in [`4052f5808`](https://github.com/mikro-orm/mikro-orm/commit/4052f58086fcafb4b266c7dbb6c0b9fa2c1ed833).

### #9 Preserve user changes on references during initialization

- **Id:** HM09. **Difficulty:** hard. **Kind:** logic edge cases.
- **Where:** `packages/core/src/entity/EntityFactory.ts:116-147` (line 121 marks the merged reference initialized, line 123 then returns `exists` early instead of falling through to full hydration); `:241` and `:270` (`mergeData` diff, which only adds formulas and collections beyond the comparable props). Other file involved: `packages/core/src/utils/EntityComparator.ts:1049` (generated non-PK props are treated as virtual and left out of the comparison).
- **What goes wrong:** When an entity already sits in the identity map as an uninitialized reference (for example `book.author` from an earlier load) and is then loaded for real, `create()` merges the row via `mergeData`, which only copies props that show up in `diffEntities`. Generated columns are excluded from the comparator, so they never show up. Before this change the reference stayed uninitialized and fell through to full hydration, which did set them. Now it is marked initialized and returned, so `entity.fullName` (a generated column) is `undefined` although the row was just loaded (issue #7486: concurrent GraphQL resolvers). Data loss/corruption: yes (wrong values hydrated)
- **Where it comes from:** real MikroORM bug, introduced in [`69ed5be32`](https://github.com/mikro-orm/mikro-orm/commit/69ed5be321), fixed in [`97fd5c6db`](https://github.com/mikro-orm/mikro-orm/commit/97fd5c6dbc449893628245026772822e40f4802e).
- **Note:** The second judge graded CodeRabbit's finding as "partly": it describes the same mechanism, for version fields instead of generated columns.

### #10 Add `em.clone()` and `qb.insertFrom()` for server-side row cloning

- **Id:** HM10. **Difficulty:** medium. **Kind:** access/tenancy.
- **Where:** `packages/core/src/EntityManager.ts:1751-1789` (`clone()` passes `where` to `em.driver.nativeClone` at 1779 without `em.processWhere(...)`, unlike `find`/`findOne` at 214, 1010, 2198; then `findOneOrFail` with the possibly undefined new PK at 1786); `packages/sql/src/AbstractSqlDriver.ts:930-943`, `:1019-1020` (TPT source condition), `:1092-1111` (`getCloneableProps` does not skip `prop.generated`); `packages/sql/src/query/QueryBuilder.ts:3479-3495` (same helper, doc comment says "non-generated" but the code does not check it)
- **What goes wrong:** `em.clone(Post, { id })` builds `INSERT INTO post (...) SELECT ... FROM post WHERE id = ?` from the raw condition. Global filters (soft delete, tenant) and the STI discriminator are not applied, so a row hidden by a filter, or a sibling STI type's row, is copied anyway; with filters used for tenancy that clones another tenant's data. If no row matches, nothing is inserted and the method fails later on an undefined PK instead of a not-found error. Entities with a stored generated column cannot be cloned at all, because the column is listed in the INSERT and the database rejects it. Data loss/corruption: yes (rows that should be invisible are copied)
- **Where it comes from:** real MikroORM bug, introduced in [`13ca5667e`](https://github.com/mikro-orm/mikro-orm/commit/13ca5667ed), fixed in [`2f159cf98`](https://github.com/mikro-orm/mikro-orm/commit/2f159cf982dac649fca6db6b9ba90ece2337f370).

### #11 Support `array` option on scalar properties

- **Id:** HM11. **Difficulty:** hard. **Kind:** logic edge cases.
- **Where:** `packages/core/src/metadata/MetadataDiscovery.ts:2201-2231` (new wrap pass: any SCALAR with `prop.array && prop.customType` that is not already Array/EnumArray gets `prop.customType = new t.array(...)` and `columnTypes = [inner + '[]']`), plus `:2183-2190` (built-in type + `array` force-creates the type instance). Other file involved: `packages/reflection/src/TsMorphMetadataProvider.ts:146` and `:163` (sets `prop.array = true` / `prop.array ??= type.endsWith('[]')` for every TS array type).
- **What goes wrong:** The new pass assumes `prop.array` means "the user asked for an array of this scalar type". But the ts-morph metadata provider already sets `prop.array = true` for any property whose TS type is an array, so a plain `@Property({ type: 'json' }) tags!: string[]` now has its JsonType wrapped in ArrayType. Inserts and updates go through `Platform.marshallArray()` and write `{a,b}` style array literals into a json/jsonb column: a hard SQL error on Postgres/MySQL, and silently corrupted JSON on SQLite/MSSQL (text columns). Only users of TsMorphMetadataProvider (or anyone passing `array: true` with a json type) are hit, so the PR's own tests pass. Data loss/corruption: yes
- **Where it comes from:** real MikroORM bug, introduced in [`b54b7567f`](https://github.com/mikro-orm/mikro-orm/commit/b54b7567fd), fixed in [`85faedbfd`](https://github.com/mikro-orm/mikro-orm/commit/85faedbfd2f75da8386e621de83a52b06ceed172).

## Answer key: the clean pull requests

- **[#4](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/4) Add `through` option for read-only to-one relations resolved via subquery** (HMC1). Real MikroORM commit [`5e621e037`](https://github.com/mikro-orm/mikro-orm/commit/5e621e0376). We found no later upstream fix when we picked it. Both reviewers reported defects here that were confirmed against the code, for example that default filters of the `through` entity are not applied. The label "clean" only means that no later upstream commit fixed the change when we picked it.

## Limits

- **We built this test.** We make one of the two reviewers (Claude with our own instructions). We chose the pull requests and the bugs.
- **The new rule was written after the first results**, and then tested on the same pull requests. Its two examples come from `review-bakeoff-umami` #8 and #3. The new-rule numbers show what the rule does here, not what it would do on new code.
- **2 of the 41 bugs in the first sample were added after the reviews.** `review-bakeoff-umami` #8 and #3 (RC1 and RC2) were picked as clean. Reviewers reported problems, we checked them against the code, and both then counted as bugs. For all other bugs, the bug and its difficulty were written down before any review ran.
- **Both judges are Claude models**: Opus 5.5 with the full review, Sonnet 5.5 with an anonymous version. The tables show the first judge. A `*` marks results where the second judge gave a different answer.
- **CodeRabbit's plan changed during the test.** Its first 3 reviews ran under the limit for public repositories, then came the free trial of the Advanced plan. After the trial credits ran out on 25 December, the last 23 runs used the free plan for public repositories (all in `review-bakeoff-nuxt` and `review-bakeoff-mikro-orm`). CodeRabbit ran with default settings.
- **Our reviewer ran on Sonnet 5.5 and Opus 5.5**, on our own machine, not on GitHub. We posted the old-rule reviews afterwards. The new-rule reviews are only in the file in this repository.
- **Lockfiles and other generated files were left out.** Changes to lockfiles are missing from the pull requests in all six repositories with upstream code. In the hard tier, changes to test snapshots are missing too. CodeRabbit reported some of them as missing, which is correct. Two of its first-run blocks rest only on that: `review-bakeoff-excalidraw` #4 and `review-bakeoff-nuxt` #7.
- **Repeat runs are not equal.** CodeRabbit's runs 2 and 3 ran on the same pull request and can carry earlier findings forward. Our runs start fresh each time. CodeRabbit ran once on most pull requests, three times on 18.
- **Times were measured on different pull requests.** CodeRabbit, from request to posted review: median 5.2 minutes on the first sample (66 reviews) and 8.0 minutes on the hard tier (54 reviews). Ours, from the start of the GitHub run to the posted verdict: median 68 seconds, on 342 runs on other pull requests that are not public. No pull request has both times.
- The upstream projects are public, so both reviewers may have seen the later fixes in training data.

## Licence

MikroORM is used under its MIT licence. The licence file and copyright notices in this repository are unchanged. This repository is not affiliated with or endorsed by the MikroORM project. Please send contributions and bug reports about MikroORM itself to the upstream project. CodeRabbit is a product of its owner. We are not affiliated with it.
