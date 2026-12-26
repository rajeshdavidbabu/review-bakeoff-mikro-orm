# Reviews with the new rule, unedited

These are the 22 reviews that our reviewer (Claude with our own instructions) wrote with the new rule: two runs for each of the 11 pull requests in this repository. They were written on 26 December 2026 and are not posted on the pull requests. The text of each review is unedited, and nothing was left out. Only the heading above each review was added.

The grades are in [RESULTS.md](../RESULTS.md). The rule and the prompt are in [METHOD.md](https://github.com/rajeshdavidbabu/ledgerlite-demo/blob/main/bakeoff/METHOD.md).

## Contents

- PR #1 Add entities with a primary key to the identity map on `em.persist()`: [run 1](#pr-1-run-1), [run 2](#pr-1-run-2)
- PR #2 Validate duplicate field names in entity metadata: [run 1](#pr-2-run-1), [run 2](#pr-2-run-2)
- PR #3 Rebuild SQLite tables from the target definition when altering: [run 1](#pr-3-run-1), [run 2](#pr-3-run-2)
- PR #4 Add `through` option for read-only to-one relations resolved via subquery: [run 1](#pr-4-run-1), [run 2](#pr-4-run-2)
- PR #5 Support overloading embedded properties in STI and polymorphic embeddables: [run 1](#pr-5-run-1), [run 2](#pr-5-run-2)
- PR #6 Fix diffing of object properties: [run 1](#pr-6-run-1), [run 2](#pr-6-run-2)
- PR #7 Implement optimistic locking for version properties in the MongoDB driver: [run 1](#pr-7-run-1), [run 2](#pr-7-run-2)
- PR #8 Apply `onCreate` hooks in `em.upsert` and `em.upsertMany`: [run 1](#pr-8-run-1), [run 2](#pr-8-run-2)
- PR #9 Preserve user changes on references during initialization: [run 1](#pr-9-run-1), [run 2](#pr-9-run-2)
- PR #10 Add `em.clone()` and `qb.insertFrom()` for server-side row cloning: [run 1](#pr-10-run-1), [run 2](#pr-10-run-2)
- PR #11 Support `array` option on scalar properties: [run 1](#pr-11-run-1), [run 2](#pr-11-run-2)

---

## PR 1, run 1

[Pull request #1](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/1): Add entities with a primary key to the identity map on `em.persist()`. Model: claude-sonnet-5-5.

## Summary
This PR stores a new entity that already has a primary key in the identity map when `em.persist()` is called. A later `em.findOne()` by that key then returns the same unmanaged instance without querying. To support this, the PR makes these changes:
- `findOne` returns early for unmanaged entities found in the map.
- `upsert` and `upsertMany` remove the entity from the identity map.
- `merge` and `EntityAssigner` check `__managed`.
- `UnitOfWork.remove()` is split on `__managed`.
- The docs and tests are updated.

None of the four REVIEW.md failure classes (money numbers, cross-organization access, unsafe production writes, secrets) is touched, so no blast-radius list is needed.

## Findings
- **[Blocker]** `[general/data-loss]` `packages/core/src/unit-of-work/UnitOfWork.ts:314-321`: `remove()` now queues the entity for deletion only when `__managed` is true. Otherwise it only drops the entity from the persist stack and identity map. An unmanaged entity that was never persisted is therefore silently ignored, and no DELETE is issued.
  - A caller who builds an instance with a known PK for an existing row (`em.remove(new Book('abc', ...))`) previously got a DELETE on `flush()`. Now the row stays in the database and no error is raised.
  - The same happens to any detached entity, such as one from a cleared or forked EM, or one loaded through a different EM.
  - Only entities that are in the persist stack should be treated as "cancel the pending insert".
  Fix: take the removal path when `helper(entity).__managed || !this.persistStack.has(entity)`. Take the cancel-insert branch only for entities in the persist stack. Add a test that removes a fresh instance with a PK for an existing row and expects a DELETE.

- **[Warning]** `packages/core/src/unit-of-work/UnitOfWork.ts:305-307`: `persist()` calls `identityMap.store(entity)` for an unmanaged entity with a PK without checking whether the map already holds a different instance for that key. `store` overwrites it.
  - If a managed instance was already loaded, it is silently replaced by the unmanaged one.
  - A later `findOne` then returns the new entity, because of the early return in `EntityManager.ts:615`.
  - Flushing the loaded instance's changes could then break.
  Fix: if the map already has an instance for that key, skip the store, or throw if it is a different object. Add a test for persisting a duplicate PK while a managed entity is loaded.

- **[Warning]** `packages/core/src/EntityManager.ts:614-617`: the early return in `findOne` runs before `processWhere`, filters, `refresh`, `lockMode` and `populate` are applied.
  - `findOne(Book, 'abc', { refresh: true })` and filtered or populated calls get the unmanaged instance back unchanged.
  - Global filters are skipped, so `findOne` can return an entity that the filters would have excluded.
  - The comment justifies the shortcut by saying the row "does not exist in the db". That is not guaranteed, because a user can persist an entity with a PK for a row that already exists, such as a duplicate-key or upsert-like flow.
  Fix: limit the shortcut to calls with no `refresh`, `lockMode` or `populate` options, or make the PR's semantics explicit in the docs.

- **[Nit]** `docs/docs/unit-of-work.md`: the second example calls `em.findOne(Author, 1)` after creating an entity without a PK, which does not clearly show the auto-flush behaviour it describes.
  Fix: show how the generated id is obtained, or reword the example.

VERDICT: REQUEST CHANGES

---

## PR 1, run 2

[Pull request #1](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/1): Add entities with a primary key to the identity map on `em.persist()`. Model: claude-sonnet-5-5.

## Summary

This PR changes `em.persist()` so that a new, unmanaged entity with a primary key goes into the identity map right away. A later `em.findOne()` by that PK then returns the same instance without querying.

- **`UnitOfWork.persist` and `remove`:** `persist` stores such an entity in the identity map. `remove` now treats unmanaged entities differently from managed ones.
- **`EntityManager`:** `findOne` returns early for unmanaged identity-map hits. The upsert and `upsertMany` paths call `unsetIdentity` for unmanaged entities. `merge` requires `__managed` before it reuses an entity.
- **`EntityAssigner`:** the nested-update shortcuts now require `__managed`.
- **Tests and docs:** the PR adds one new test file and updates a few existing tests and the docs.

REVIEW.md asks for a blast-radius list only for money or access changes. This PR has neither, so I did not write one.

## Findings

- **[Blocker]** `packages/core/src/unit-of-work/UnitOfWork.ts:314`: `[general/data-loss]` `remove()` now drops any entity that is not `__managed`. It only deletes it from the persist stack and identity map, and never queues a DELETE. A common pattern is `em.remove(new Author(existingId))`, or removing a hand-built instance for a row that already exists in the DB. Before this PR that entity went into `removeStack` and the row was deleted on flush. Now `flush()` does nothing and the row stays, with no error, so the caller believes the delete succeeded. The new test only covers entities that were never inserted. Nothing covers an unmanaged instance for an existing row.
  Fix: only skip the DELETE when the entity was itself added by `persist()` in this unit of work, for example if it is in `persistStack` or was tracked as a new entity. Otherwise keep the old behaviour of adding it to `removeStack`. Add a test that removes an unmanaged instance for an existing row and checks that a DELETE is issued.

- **[Warning]** `packages/core/src/EntityManager.ts:615`: The new early return in `findOne` runs before `processWhere` and `validateEmptyWhere`, and ignores `options.refresh`, `lockMode`, `populate`, `fields` and filters. It also skips `tryFlush`, so other pending changes are not flushed before the read. The comment's reasoning, that the row cannot exist in the DB yet, does not hold for the case in the finding above, where an unmanaged instance stands in for an existing row. A `refresh: true` call, or one with `populate`, would silently get the stale unmanaged instance.
  Fix: take the shortcut only when the entity is still in the persist stack (a pending insert), and only when no `refresh`, `lockMode` or other options conflict with it. Otherwise continue down the normal path.

- **[Nit]** `docs/docs/unit-of-work.md:63`: The second doc example calls `em.findOne(Author, 1)` for an entity created without a PK. That hard-codes id 1, which the example does not guarantee. The trailing space on the line before it is also stray.
  Fix: use the entity's generated id, or reword the example.

VERDICT: REQUEST CHANGES

---

## PR 2, run 1

[Pull request #2](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/2): Validate duplicate field names in entity metadata. Model: claude-opus-5-5.

## Summary
The PR adds a discovery check that fails when two persisted, non-inherited properties of one entity resolve to the same single column. The check runs in `MetadataValidator.validateEntityDefinition`, and setting `discovery.checkDuplicateFieldNames: false` (default `true`) turns it off. The discovery options move into an exported `MetadataDiscoveryOptions` interface. `validateDiscovered` now takes that options object instead of positional booleans, and the upgrade guide has a new section on the check.

The PR changes no money numbers and no access checks, so REVIEW.md does not ask for a blast-radius list. The PR also changes no parsers or regexes.

## Findings
- **[Blocker]** `packages/core/src/metadata/MetadataValidator.ts:223`: `[general/wrong-result]` The code that builds the error message filters `Object.values(meta.properties)` with `p.fieldNames[0]` and no optional chaining. One-to-many properties and inverse many-to-many properties never get `fieldNames`: `initFieldName` at `packages/core/src/metadata/MetadataDiscovery.ts:446-452` skips them. Concrete input: an entity with a `@OneToMany` collection and two `@Property({ name: 'x' })` properties. Discovery then throws `TypeError: Cannot read properties of undefined (reading '0')` instead of the `MetadataError` that lists the clashing properties. Most real entities have a collection, so the PR's main promise ("an error listing the clashing properties") fails for them. This filter also leaves out the `persist !== false` and `!inherited` conditions used to find the duplicates. When it does not crash, the message can therefore list a virtual property or an STI-inherited property that was never part of the clash.
  Fix: build the pairs from the same filtered list used for detection. For example, compute `const props = Object.values(meta.properties).filter(p => p.persist !== false && !p.inherited && p.fieldNames?.length === 1)` once, use it for both `findDuplicates` and the pair lookup, and add a test entity with a 1:m property.
- **[Blocker]** `packages/core/src/errors.ts:228`: `[general/wrong-result]` The template uses `n[0]` (the property name) for both the property and the `fieldName`, so the error always reports each property's own name as its column. In the PR's own test (`tests/MetadataValidator.test.ts:184`), `age` maps to column `name`, but the message says `Foo1.age (fieldName: 'age')`. That misreports the clash the check exists to explain, and the test asserts the wrong text.
  Fix: use `${n[1]}` for the fieldName and change the expectation to `Foo1.age (fieldName: 'name')`.
- **[Warning]** `docs/docs/upgrading-v5-to-v6.md:492`: The "this does not apply to virtual properties" example is not virtual. `@Property({ name: 'parent_id',  })` has no `persist: false`, so it and the `@ManyToOne` both resolve to `['parent_id']` and pass the `persist !== false` filter. Users who copy this example as the allowed pattern get the new error at startup. The stray `,  ` suggests the option was dropped by mistake.
  Fix: change it to `@Property({ name: 'parent_id', persist: false })`.
- **[Warning]** `packages/core/src/metadata/MetadataDiscovery.ts:178`: Synchronous discovery (`initSync` / `discoverEntitiesSync`) used to pass only `warnWhenNoEntities`, so the duplicate table name check was off there. It now passes the full options, and `checkDuplicateTableNames` defaults to `true`, so apps that use synchronous init and have two entities on one table will now fail at startup. This may be the intended consistency fix, but neither the description nor the upgrade guide mentions it.
  Fix: confirm the change is intended and document it in the upgrade guide. Otherwise keep the old behaviour on this path.
- **[Nit]** `docs/docs/upgrading-v5-to-v6.md:462`: The sentence "error will be thrown" is missing its article.
  Fix: change it to "an error will be thrown".

VERDICT: REQUEST CHANGES

---

## PR 2, run 2

[Pull request #2](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/2): Validate duplicate field names in entity metadata. Model: claude-opus-5-5.

## Summary
The PR adds a discovery-time check that throws when two persisted properties of one entity map to the same single column. It adds a `discovery.checkDuplicateFieldNames` option (on by default) and pulls the inline `discovery` options type out into a shared `MetadataDiscoveryOptions` interface. `validateDiscovered` and `validateEntityDefinition` now take that whole options object instead of separate booleans. The upgrade guide gets a new section.

No blast-radius list is needed: the PR doesn't touch money numbers or access control.

## Findings
- **[Blocker]** `packages/core/src/errors.ts:228`: `[general/wrong-result]` The error message uses `n[0]` (the property name) for both slots, so it never shows the real column. For `age` mapped to column `name`, it prints `Foo1.age (fieldName: 'age')`. That points the user to the wrong column, and the message is the whole output of this feature. The test at `tests/MetadataValidator.test.ts:184` asserts this wrong text, so the bug is locked in.
  Fix: use `${className}.${n[0]} (fieldName: '${n[1]}')` and change the expected test string to `Foo1.age (fieldName: 'name')`.
- **[Blocker]** `packages/core/src/metadata/MetadataValidator.ts:223`: `[general/wrong-result]` The second pass builds the clash list from all of `meta.properties` without the filter the first pass used. 1:m and inverse m:n properties have no `fieldNames` (`MetadataDiscovery.ts:441-452` never sets them). So if an entity has a real duplicate and also any `@OneToMany` collection, `p.fieldNames[0]` throws `TypeError: Cannot read properties of undefined`, and the user never sees the intended MetadataError. Because the filter is missing, `persist: false` and `inherited` properties that share the column also end up in the list.
  Fix: filter the candidate properties once (`persist !== false && !inherited && fieldNames?.length === 1`), keep that array, and build both the duplicate list and the clash pairs from it.
- **[Warning]** `docs/docs/upgrading-v5-to-v6.md:493`: The guide says the second example (a `@ManyToOne` with `name: 'parent_id'` next to a `@Property({ name: 'parent_id' })`) is allowed. The code rejects it: both properties are persisted, are not inherited, and have a single field name `parent_id`. Users who copy the "allowed" pattern will fail discovery.
  Fix: add `persist: false` to `parentId` in the example and say "non-persistent" instead of "virtual". Or, if this pattern really is meant to be allowed, change the check to accept it and add a test for it.
- **[Warning]** `packages/core/src/metadata/MetadataDiscovery.ts:178`: This path now passes the full options. Before, it passed only `warnWhenNoEntities`, so `checkDuplicateTableNames` was off. This path covers every setup that lists entities as class references, both sync and async. Those apps now get duplicate-table-name checks they never had (on by default), and an app with two entities on one table will start failing. The PR description and upgrade guide don't mention this.
  Fix: add this to the upgrade guide (with the `checkDuplicateTableNames: false` way out), or keep the old behaviour on this path.
- **[Nit]** `packages/core/src/metadata/MetadataValidator.ts:207`: The `validateIndexes` change from `meta.props` to `Object.values(meta.properties)` changes behaviour but has nothing to do with the PR's purpose, and no test covers it.
  Fix: move it to its own commit with a test, or explain it in the description.

VERDICT: REQUEST CHANGES

---

## PR 3, run 1

[Pull request #3](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/3): Rebuild SQLite tables from the target definition when altering. Model: claude-opus-5-5.

## Summary
On SQLite, when knex would rebuild a table through `_knex_temp_alter` (for example after changing a column's enum items), this PR swaps in a new `BaseSqliteSchemaHelper.getAlterTable()`. That method builds the table from the target definition (`toTable`) using the same `create table` path as schema creation. It then copies the old rows with `insert into temp select * from old`, drops the old table, renames the temp table and recreates the indexes. The table-creation helpers (`createTable`, `createIndex`, `createForeignKey`, `createCheck`, `createSchemaBuilder`, `splitTableName`, `getReferencedTableName`, `dump`) move from `SqlSchemaGenerator` into `SchemaHelper`. `dump` now also accepts raw SQL strings. Tests are an enum-diffing regression test (GH #5672) and a new sqlite schema-generator test.

No blast-radius list is needed: the PR doesn't change money values or access control.

I couldn't run the tests because this checkout has no `node_modules`. The findings come from reading the code.

## Findings
- **[Blocker]** `packages/knex/src/dialects/sqlite/BaseSqliteSchemaHelper.ts:220`: [general/data-loss] `insert into temp select * from old` copies values by column position. The temp table takes its column order from entity metadata (`changedTable.toTable`), but the old table keeps its physical order on disk. Columns added by an earlier schema update are always appended at the end (`alter table add column`), while the entity may declare that property earlier.
  Concrete input: a table created as `(id, name)`, later updated to add `age` (on disk: `id, name, age`), where the entity declares `id, age, name`. A later enum change on that table triggers the rebuild. `name` values are then written into `age` and the reverse. SQLite's loose typing accepts the values, so the data is silently corrupted. The old knex helper copied the table's current definition, so `select *` was safe there.
  Fix: name the columns on both sides, for example `insert into temp (c1, c2, …) select c1, c2, … from old`. Use the columns present in both `fromTable` and `toTable`, map renamed columns from their old names, and leave added columns to their defaults.

- **[Blocker]** `packages/knex/src/schema/SqlSchemaGenerator.ts:302`: [general/broken-query] The whole output of the third `alterTable` builder is replaced by the rebuild whenever it contains `_knex_temp_alter`. That builder also holds the `add column` statements for `diff.addedColumns`, plus renamed columns, FKs and checks. The `add column` statements are thrown away, but `toTable` already includes the new columns.
  Concrete input: one update that adds a property and changes another property's enum items on the same entity. The temp table then has N+1 columns, `select *` returns N, and SQLite fails with "table …__temp_alter has N+1 columns but N values were supplied". The update cannot be applied.
  Fix: the explicit column list from the previous finding also fixes this case. Add a test that combines an added column with an enum change.

- **[Warning]** `packages/knex/src/dialects/sqlite/BaseSqliteSchemaHelper.ts:210`: `wrap` is computed but never used. The rebuild always emits `pragma foreign_keys = on;` at its end. When the script is wrapped (`getSchemaBeginning` turns foreign keys off for the whole script), every statement after the first rebuild runs with foreign-key checks back on, against the intent of `disableForeignKeys`. When the script is not wrapped, it forces foreign keys on even if the caller had turned them off. Inside a migration transaction both pragmas are no-ops, so the `drop table` runs with FK actions enforced.
  Fix: emit the pragmas only when `!wrap`, or restore the previous pragma value instead of forcing it on. Remove the parameter if it stays unused.

- **[Warning]** `packages/knex/src/dialects/sqlite/BaseSqliteSchemaHelper.ts:215`: The rebuild assumes `create table` is the first line of the dump and that it contains exactly `` create table `name` ``. If the replacement doesn't match, for example because the table lives in an attached schema (`withSchema` emits `` `schema`.`table` ``), `String.replace` silently does nothing. The script then tries to create the original table again ("table already exists"). It also renames without the schema prefix. If a check expression or default contains a newline, `split('\n')` cuts the statement apart.
  Fix: build the temp-table DDL directly, for example by passing the temp name to `createTable`, instead of patching strings in the dump. Handle the schema prefix too.

- **[Warning]** `tests/features/schema-generator/SchemaGenerator.sqlite.test.ts:38`: `alter enum [sqlite]` repeats `update empty schema from metadata` line for line and reuses its snapshot name, so it never alters anything. Neither this test nor `enum-diffing.sqlite.test.ts` checks that row data survives the rebuild. That gap is how the two Blockers above went unnoticed.
  Fix: replace the test with one that inserts rows, changes an enum together with an added or reordered column, runs the update and checks the row values.

- **[Nit]** `packages/knex/src/dialects/sqlite/BaseSqliteSchemaHelper.ts:211`: `${(changedTable.toTable.name)}` has redundant parentheses.

VERDICT: REQUEST CHANGES

---

## PR 3, run 2

[Pull request #3](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/3): Rebuild SQLite tables from the target definition when altering. Model: claude-opus-5-5.

## Summary

On SQLite, this PR stops using knex's `_knex_temp_alter` output when a table is altered. Instead, `BaseSqliteSchemaHelper.getAlterTable` rebuilds the table from the target `DatabaseTable` (`toTable`). It uses the same `create table` SQL as schema creation, then copies the rows with `insert into temp select * from old`, drops the old table and renames the new one. `SqlSchemaGenerator.getUpdateSchemaSQL` decides when to do this by looking for knex's `CREATE TABLE \`_knex_temp_alter` text in a builder's output. When it finds it, it throws that builder's whole output away and uses the rebuild instead.

The PR also moves `createTable`, `createIndex`, `createForeignKey`, `createCheck`, `createSchemaBuilder`, `splitTableName`, `getReferencedTableName` and `dump` from `SqlSchemaGenerator` into `SchemaHelper`, and adds `knex`/`options` getters there. I found no name clashes with the dialect helpers.

Blast radius: this PR does not change any money numbers or access rules, so REVIEW.md does not require the list. The only runtime caller of the new path is `SqlSchemaGenerator.getUpdateSchemaSQL` (`packages/knex/src/schema/SqlSchemaGenerator.ts:298-308`). It feeds `orm.schema.updateSchema`, `getUpdateSchemaSQL` and migration generation for the SQLite and libSQL drivers.

## Findings

- **[Blocker]** `packages/knex/src/dialects/sqlite/BaseSqliteSchemaHelper.ts:220`: `[general/data-loss]` `insert into <temp> select * from <old>` copies values by position. The temp table's column order comes from `toTable.getColumns()`, which follows the order of the entity's properties (`DatabaseTable.ts:43`). The old table's order comes from the database, where SQLite always adds a new column at the end (`alter table … add column`).
  - Example: an entity with `id, name` gets an `email` property declared between them. The migration adds `email` as the last column, so the database order is `id, name, email`. A later diff that changes any column on that table (for example the enum change in the new `enum-diffing.sqlite.test.ts`) rebuilds the table with the order `id, email, name`.
  - `name` and `email` values are then swapped in every row. SQLite's loose typing means this usually succeeds without any error.
  - This affects any table whose physical column order differs from the metadata order.
  Fix: list the columns on both sides, by name: `insert into temp (c1, c2, …) select c1, c2, … from old`. Use the columns `toTable` shares with `fromTable`, and map renamed columns through `diff.renamedColumns` (old name → new name).

- **[Blocker]** `packages/knex/src/schema/SqlSchemaGenerator.ts:302-303`: `[general/broken-query]` When knex's temp-alter text shows up, the whole output of that builder is replaced. That builder (lines 413-479) also holds the `alter table … add column` statements for `diff.addedColumns`, so those are thrown away too. `toTable` does include the new columns, so the temp table ends up with more columns than the old table. `insert … select *` then fails with "table … has N columns but N-1 values were supplied".
  - This happens whenever one diff both adds a column and changes another column (type, nullability, default or enum) on the same table, which is a very common migration.
  - The new tests only cover a diff that changes one enum, so they don't catch it.
  Fix: the explicit column list from the previous finding also fixes this: add only columns present in the old table, and let new columns take their defaults. Add a test that adds one column and changes another in the same diff, with rows already in the table.

- **[Warning]** `packages/knex/src/dialects/sqlite/BaseSqliteSchemaHelper.ts:210`, `:218`, `:224`: `wrap` is set at line 210 and never used. `pragma foreign_keys = off;` / `on;` are always emitted.
  - With `wrap: false` (or `disableForeignKeys: false`), the user asked for no FK toggling, but the script toggles it anyway.
  - With `wrap: true`, the `pragma foreign_keys = on;` in the middle of the script turns FK checks back on for every later statement, before `getSchemaEnd()` runs.
  - In migrations that run inside a transaction (the default), SQLite ignores `PRAGMA foreign_keys`. `drop table <old>` then does an implicit delete with FKs on, so child tables with `ON DELETE CASCADE` can lose their rows. This depends on runtime settings, so it is plausible rather than shown.
  Fix: only emit the pragmas when `wrap` is false, since `wrapSchema` already disables FKs when it is true. Or use `pragma defer_foreign_keys = on`, which does work inside a transaction. Add a test with a referencing child table with cascade that runs through the migrator.

- **[Warning]** `packages/knex/src/schema/SqlSchemaGenerator.ts:299-303`: The replacement runs once per builder, not once per table.
  - If knex also emits a temp-alter for the first builder (index/check drops at lines 390-411; knex's SQLite `dropChecks` rebuilds the table), that builder becomes a full rebuild to `toTable`, including added columns. The second builder then still emits its own `add column` statements, or a second rebuild, and fails with duplicate columns.
  - Separately, `preAlterTable` (lines 293-296, `dropForeign`) is not covered at all. Changed or removed FKs still go through knex's state-dependent rebuild, which this PR says it replaces.
  Fix: decide once per `changedTable` whether a rebuild is needed. If so, output only `getAlterTable(changedTable)` for that table: skip its pre-alter and alter builders, but keep the native-enum statements.

- **[Nit]** `packages/knex/src/schema/SqlSchemaGenerator.ts:302`: Deciding by matching the text `'CREATE TABLE \`_knex_temp_alter'` ties correctness to an internal knex string. A change in knex's casing or quoting would silently bring back the old path.
  Fix: decide from the diff itself (changed columns, added/changed FKs, PK or check changes on SQLite) through a helper method such as `helper.requiresTableRebuild(diff)`.

- **[Nit]** `tests/features/schema-generator/SchemaGenerator.sqlite.test.ts:38`: The test is named `alter enum [sqlite]`, but it only updates from an empty schema and never alters an enum.
  Fix: rename it, or make it change an enum on a table that already has rows and check the data afterwards.

VERDICT: REQUEST CHANGES

---

## PR 4, run 1

[Pull request #4](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/4): Add `through` option for read-only to-one relations resolved via subquery. Model: claude-opus-5-5.

I found two real problems. Writing up the review now.

## Summary
The PR adds a `through` option to `ManyToOne` and `OneToOne`, through the decorators (ES and legacy), `defineEntity` and `EntitySchema`. During discovery, `MetadataDiscovery.initThroughRelation` turns the option into a read-only formula relation (`persist: false`). It does this by finding a M:1 on the `through` entity that points back to the owner and, in the pivot case, a second M:1 that points to the target. It also moves `where`/`orderBy` from the property onto the `through` definition. `AbstractSqlPlatform.getThroughRelationFormula` then builds the correlated `select … limit 1` subquery with the QueryBuilder. The PR also adds docs and a test suite for all drivers.

Blast radius: the PR changes no money numbers and no access rules (ownership, org scoping, roles), so REVIEW.md does not require a caller list.

## Findings
- **[Blocker]** `packages/core/src/metadata/MetadataDiscovery.ts:2708`: `[general/wrong-result]` The owner FK is chosen with `fks.find(p => pointsTo(p, meta))`, and the target FK at `:2717` with `fks.find(p => p !== ownerProp && pointsTo(p, targetMeta))`. Whenever the `through` entity has more than one M:1 to the owner type, the code silently takes whichever comes first in declaration order. Users have no option to say which one to use, and there is no ambiguity error. Two concrete inputs:
  - `User.latestReceivedMessage` with `through: () => Message`, where `Message` declares `sender: User` before `recipient: User`: the subquery correlates on `sender_id` and returns the latest *sent* message.
  - A self-referencing pivot, e.g. `Category.parent` with `through: () => CategoryLink` and `CategoryLink { parent: Category; child: Category }` declared in that order: `parent` becomes the owner FK and `child` the target FK, so the relation returns a child, the reverse direction.

  Neither case fails or warns, and the tests (`to-one-through.test.ts`) never use a `through` entity with two FKs to the same type.
  Fix: add an explicit option, for example `throughOwner` / `throughTarget` (property names on the `through` entity), and default to auto-detection only when there is exactly one candidate. Throw a `MetadataError` when more than one M:1 matches the owner, or the target, and no explicit name is given. Add tests for both cases above.

- **[Warning]** `packages/sql/src/AbstractSqlPlatform.ts:76`: The subquery is built with `driver.createQueryBuilder(...)`, which has no `EntityManager` context. As a result, filters defined on the `through` entity (soft delete, tenant/org-scope filters, `@Filter({ default: true })`) are never applied. For example, a soft-deleted `Edge` row still resolves `Customer.account`, and `latestEdge` can return a deleted edge. The docs (`relationships.md`, the "same as loading the `edges` collection" paragraph) promise the opposite, because the `edges` collection does respect those filters. I found no path in this diff that lets one organization read another's data: the subquery is tied to the owner row's FK. So this is a plausible wrong result rather than a shown one.
  Fix: apply the `through` entity's default filters when building the subquery, or document clearly that filters on the `through` entity are ignored. Either way, add a test with a soft-delete filter on the pivot.

- **[Nit]** `packages/sql/src/AbstractSqlPlatform.ts:101`: The check that `where`/`orderBy` only reference own columns of the `through` entity runs inside the formula callback, so the mistake only shows up at the first query (the test at `to-one-through.test.ts:508` relies on this). Other `through` misconfigurations already fail during discovery.
  Fix: run the same check once at the end of discovery, for example by building the formula against dummy columns in `initThroughRelation`, so a misconfigured entity fails at `MikroORM.init()`.

VERDICT: REQUEST CHANGES

---

## PR 4, run 2

[Pull request #4](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/4): Add `through` option for read-only to-one relations resolved via subquery. Model: claude-opus-5-5.

I've finished the review. It found one blocker and four smaller issues.

## Summary
The PR adds a `through` option to `ManyToOne` and `OneToOne`. Such a relation is read-only and has no column of its own. While metadata is being discovered, `MetadataDiscovery.initThroughRelation` turns it into a `persist: false` formula property. It looks up the FK on the `through` entity that points back to the owner and, when the through entity is a pivot, the FK that points to the target. It then moves the relation's `where` and `orderBy` onto the through entity. At query time, `AbstractSqlPlatform.getThroughRelationFormula` builds the correlated subquery `(select <fk|pk> from <through> where <fk = owner> [and where] [order by] limit 1)` with a QueryBuilder that is not attached to an EntityManager. The PR also updates the decorator and `defineEntity` typings (a new `Through` generic), adds three new metadata errors, docs and tests.

No blast-radius list is needed. The change does not move money numbers or change access rules, as REVIEW.md defines them.

## Findings
- **[Blocker]** `packages/sql/src/AbstractSqlPlatform.ts:76`: [general/wrong-result] The subquery runs on a QueryBuilder created through `driver.createQueryBuilder(...)` with no `em`. Filters (`QueryBuilder.applyFilters` at `packages/sql/src/query/QueryBuilder.ts:1459`) only work on a builder attached to an EntityManager, and they are async. So entity filters on the `through` entity are never applied, including default ones such as soft-delete or tenant scoping.
  Concrete input: `Edge` from the test fixture with a default `@Filter({ cond: { deletedAt: null }, default: true })`, and a customer whose newest edge is soft-deleted. `customer.edges` leaves that row out, but `latestEdge` still returns its id. With `populate`, the target is then filtered out, so the relation comes back unresolved or `null` instead of pointing to the newest live edge. This contradicts the docs, which say the relation "picks one row out of what the `edges` collection would hold". The same gap means a tenant filter on the pivot is ignored.
  Fix: apply the through entity's default filters when building the subquery. The `where` conditions are fixed when the subquery is built, so the active filter conditions could be resolved per query and passed into the formula. If that is not possible, reject `through` entities that have default filters at discovery time. At minimum, document that filters are not applied and add a test.

- **[Warning]** `packages/core/src/metadata/MetadataDiscovery.ts:2706`: `fks.find(p => pointsTo(p, meta))` takes the first M:1 on the through entity that points to the owner, or to one of the owner's parents. Line 2717 does the same for the target. A pivot can have two FKs to the owner, for example `start` and `referrer` both pointing to `Customer`. A self-referencing pivot is another case: `from`/`to` pointing to `Person`. In both, the FK used depends on property declaration order, and nothing warns about it. Swapping two property declarations silently switches the relation to the other FK.
  Fix: when more than one FK matches, throw a `MetadataError`. Also accept an explicit option (for example `throughOwner` / `throughTarget`, or a `[ownerProp, targetProp]` pair) so users can choose.

- **[Warning]** `packages/core/src/platforms/Platform.ts:819`: `initThroughRelation` turns `through` into a formula for every platform. On a non-SQL platform the base method only throws when the formula is evaluated. The MongoDB driver does not build these formulas (`packages/mongodb/src/MongoDriver.ts:790` only looks at `p.formula` to choose a projection), so a `through` relation there loads as `undefined` and no error is raised.
  Fix: check `platform` support in `initThroughRelation` (for example a `supportsThroughRelations()` flag or `usesPivotTable`-style check) and throw a `MetadataError` at discovery.

- **[Nit]** `packages/sql/src/AbstractSqlPlatform.ts:95`: when `orderBy` is omitted (for example the `account` relation in the test fixture), `limit 1` without an `order by` returns an arbitrary matching row. The result can change between runs and between databases. The docs say "the first matching row is used", but without an ordering there is no "first".
  Fix: when no `orderBy` is given, fall back to ordering by the through entity's primary key, or say in the docs that the pick is arbitrary.

- **[Nit]** `packages/core/src/metadata/types.ts:548`: `where` and `orderBy` are now part of `ManyToOneOptions` for every M:1. On an M:1 without `through` they type-check and are silently ignored.
  Fix: state in the JSDoc that both options only apply together with `through`, or validate this in `initThroughRelation`/discovery.

VERDICT: REQUEST CHANGES

---

## PR 5, run 1

[Pull request #5](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/5): Support overloading embedded properties in STI and polymorphic embeddables. Model: claude-opus-5-5.

## Summary

The PR lets STI subclasses and polymorphic embeddables declare the same property name with different types:
- `MetadataDiscovery.initPolyEmbeddables` joins conflicting types into a union on the virtual polymorphic embeddable.
- `initSingleTableInheritance` adds each conflicting child property to the root under a `name_N` key and sets `hydrate: false` on it.
- `ObjectHydrator` now hydrates a polymorphic embeddable's child properties inside each discriminator branch, using that variant's own property metadata.
- Default-value inference is turned off for all embeddables.
- `EntitySchema` now accepts an array of targets for embedded properties.

The new test (`GH2987`) only covers polymorphic embeddables. The STI path has no test. I could not run tests because the worktree has no `node_modules`, so every finding below comes from reading the code.

Blast radius: not required. The PR changes no money numbers and no access rules.

## Findings

- **[Blocker]** `packages/core/src/metadata/MetadataDiscovery.ts:1098-1108`: [general/data-loss] In the conflict branch, the child's own property object is changed in place (no `Utils.copy`). The code sets `prop.hydrate = false` on the same object that `meta.properties[name]` points to. `EntityMetadata.sync()` drops any property with `hydrate === false` from `hydrateProps` (`packages/core/src/typings.ts:582`), and `Hydrator.getProperties` hydrates only `hydrateProps`. Example: root `R` has child `A { value: string }` and child `B { value: number }`. Loading a `B` row never sets `B.value`, so the stored value is silently lost on read. Making the property required does not help either, because `EntityValidator` (`EntityValidator.ts:142`) skips `hydrate === false` props. The STI half of this feature has no test.
  Fix: copy the property before adding it to the root (`const rootProp = Utils.copy(prop, false)`). Set `name`, `nullable` and `hydrate: false` only on that copy, and leave the child's own property untouched. Add an STI test that writes and reads back each variant.

- **[Blocker]** `packages/core/src/metadata/MetadataDiscovery.ts:1097,1100-1101`: [general/wrong-result] The PR says each conflicting variant gets its own column, but the code does not do that, for two reasons:
  1. `initFieldName(prop, prop.object)` runs while `prop.name` is still the original name. The variant therefore gets the same `fieldNames` (e.g. `value`) as the first variant, and both types map to one column. `MetadataValidator.ts:218` skips the inherited first variant, so nothing catches the duplicate.
  2. `let i = 1` restarts for every child entity. A third sibling `C { value: Date }` also gets the key `value_1`, and `addProperty` replaces `B`'s entry on the root. `B`'s variant then disappears from the root's metadata and schema.
  Fix: make the suffix counter per root and per property name (or derive the key from the class name). Generate a distinct field name for each conflicting variant, and add a test with three or more siblings.

- **[Blocker]** `packages/core/src/metadata/MetadataDiscovery.ts:1110-1113`: [general/wrong-result] The old code left a property un-inherited when the root already had it (`if (!exists) prop.inherited = true`). The new code marks every same-type property `inherited = true`, including the root's own ones. Example: root `Person { @Property() name: string }` and child `Employee extends Person { @Property() name: string }` (redeclared, e.g. to change options). `Person.properties.name` is replaced by a copy marked inherited. That copy is left out of `Person.hydrateProps` (`typings.ts:582`), the duplicate-column check (`MetadataValidator.ts:218`) and the property definitions in `EntityHelper.ts:117`. Loading a plain `Person` then leaves `name` unset.
  Fix: put the old check back. Set `prop.inherited = true` only when `!meta.root.properties[prop.name]`.

- **[Warning]** `packages/core/src/metadata/MetadataDiscovery.ts:903-907` and `924-931`: `properties[prop.name].type = ...` changes the real `EntityProperty` of the first polymorph, because `properties[name]` holds that property by reference and not a copy. In the test, `Cat.food.type` would become `'CatFood | DogFood'`. `Cat`'s own metadata is then wrong wherever `Cat` is used directly, and later `initPolyEmbeddables` / `initEmbeddables` lookups by `type` can resolve the wrong target. Separately, `processExtensions` calls `inlineProperties(parent)` and then runs the same loop again inline. Each conflict from a parent is therefore added twice, giving `A | B | B`.
  Fix: in `inlineProperties`, copy the property before merging types (`properties[name] = { ...properties[name], type: ... }`), and delete the duplicated loop in `processExtensions`.

- **[Warning]** `packages/core/src/metadata/MetadataDiscovery.ts:1221`: The PR now skips `inferDefaultValues` for every embeddable, not just polymorphic ones. Any existing embeddable property with an initializer (e.g. `@Property() mice = 2`) loses its column default. On upgrade, schema diff / `migration:create` would generate `drop default` statements for those columns, and raw or partial inserts that relied on the database default will behave differently. The sqlite test was changed (`{ default: null }` removed) to hide exactly this. The PR description does not mention it.
  Fix: skip inference only where it causes the conflict (e.g. properties of polymorphic variants that are inlined into a shared root). Otherwise, document this as a breaking change.

- **[Nit]** `tests/features/embeddables/polymorphic-embedded-entities.sqlite.test.ts:326`: The test adds `// TODO the diffing here seems wrong` but still asserts the current output, so a known-wrong update statement is now locked into the test.
  Fix: fix the diffing, or open an issue for it and link it from the comment.

VERDICT: REQUEST CHANGES

---

## PR 5, run 2

[Pull request #5](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/5): Support overloading embedded properties in STI and polymorphic embeddables. Model: claude-opus-5-5.

## Summary

The PR lets polymorphic embeddables, and STI subclasses in general, declare the same property name with different types:
- **`MetadataDiscovery.initPolyEmbeddables`**: merges conflicting property types into a union string.
- **`initSingleTableInheritance`**: adds the conflicting child property to the root under a renamed key (`name_N`) and marks it `hydrate: false`.
- **`ObjectHydrator`**: for polymorphic embeddables, now hydrates the child properties inside each discriminator branch, using that variant's property metadata.
- **Default-value inference**: turned off for every embeddable.
- **`EntitySchema` typings**: now accept an array target for embedded properties.

No blast-radius list is needed: the PR does not move a money number or change access.

I could not run the tests (no `node_modules` in the worktree). Every finding below comes from reading the code.

## Findings

- **[Blocker]** `packages/core/src/metadata/MetadataDiscovery.ts:1112`: `[general/wrong-result]` `prop.inherited = true` now runs unconditionally. Before, it was set only when the root did not already have the property (`!exists`).
  - Example: an STI child redeclares a root property with the same type, such as `@Property({ length: 100 }) name: string`. The child's copy, flagged `inherited`, replaces the root's own property in `root.properties`.
  - `typings.ts:582` drops inherited props from `hydrateProps`, so loaded root entities no longer get `name`.
  - `MetadataDiscovery.ts:851` (`defineBaseEntityProperties`) also skips inherited props, so other subclasses no longer inherit the property.
  - `EntityHelper.ts:117` and `EntityValidator.ts:15` also treat the property as inherited from then on.

  Fix: keep the old `if (!exists) prop.inherited = true;` guard.

- **[Blocker]** `packages/core/src/metadata/MetadataDiscovery.ts:1097-1102`: `[general/data-loss]` The suffix counter `let i = 1` restarts for every child meta.
  - Example: the root declares `x`, and two sibling subclasses each redeclare `x` with a different type, such as a third variant of `PolyEmailDataWrapper` in the new test. Both siblings are registered as `x_1`.
  - The second `addProperty` overwrites the first in `root.properties`, so the first variant's column disappears from the root: no schema column, no persistence.

  Fix: derive the suffix from what the root already holds, for example loop until `root.properties[name + '_' + n]` is free, or use the child's class name or discriminator value in the key.

- **[Blocker]** `packages/core/src/metadata/MetadataDiscovery.ts:1099-1106`: `[general/wrong-result]` For STI entities with a conflicting scalar or relation, the conflict branch does not do what the description promises.
  - **Column name:** `initFieldName` runs while `prop.name` still holds the original name, so `fieldNames` stays `['x']`. The variant shares the root's column instead of getting a separate one, so the schema has the same column twice with different types.
  - **Unhydrated child property:** the child's own property object is added to the root without a copy, then changed to `hydrate = false`. Since `hydrateProps` filters on `hydrate !== false` (`typings.ts:582`), the child entity stops hydrating its own overloaded property. `ObjectHydrator` compensates only for polymorphic embeddables, not for STI entities.
  - **Key/name mismatch:** `root.properties['x_1'].name === 'x'`. `sync()` sorts props by name through `propertyOrder`, and code that keys by `prop.name` will resolve to the wrong property.

  Fix: work on `Utils.copy(prop)`. Rename the copy and compute `fieldNames` after the rename, and leave the child's own property hydratable. Alternatively, limit the branch to embeddables and reject scalar or relation overloads in STI entities with a clear error.

- **[Blocker]** `packages/core/src/metadata/MetadataDiscovery.ts:903-912`: `[general/wrong-result]` `inlineProperties` changes `.type` in place on the stored property object, which belongs to the first polymorph's own metadata.
  - In the new test, `DueDateEmailDataWrapper.properties.sentEmails.type` becomes `'DueDateEmailData | EmailData'`, so the concrete embeddable's metadata is corrupted for every later use.
  - The new test bakes in a visible symptom. `tests/features/embeddables/GH2987.test.ts:177` expects the JSON key `"dueDate"` while every sibling key is snake_case (`sent_date`, `sender_email`). The naming strategy was not applied to that variant.
  - So stored JSON keys don't match the column names the naming strategy produces. Queries such as `{ email1: { sentEmails: { dueDate } } }` will likely build a path `due_date` that never matches.

  Fix: build the merged entry from a copy, `properties[name] = { ...properties[name], type: ... }`, and never write to the polymorph's property object. Then fix the test expectation to `due_date`.

- **[Warning]** `packages/core/src/metadata/MetadataDiscovery.ts:924-932`: `processExtensions` calls `inlineProperties(parent)` and then repeats the same loop inline.
  - On a conflict the second pass appends the type again, giving `A | B | B`. It also repeats the in-place change from the finding above.
  - Fix: delete the duplicated `forEach` block.

- **[Warning]** `packages/core/src/metadata/MetadataDiscovery.ts:1221`: `!meta.embeddable` turns off `inferDefaultValues` for every embeddable, not only polymorphic ones.
  - Existing embeddables with property initializers, such as `active = true`, lose their inferred column default.
  - The next `schema:update` or migration will drop those defaults for existing users.
  - The sqlite test had to remove `{ default: null }` to fit, a sign the behaviour change reaches beyond this feature.
  - Fix: skip inference only for the conflicting or overloaded properties, or for polymorphic variants, and add a test that a plain embeddable still gets its inferred default.

- **[Warning]** `tests/features/embeddables/polymorphic-embedded-entities.sqlite.test.ts:109`: The test now sets `metadataCache: { enabled: false }`.
  - That suggests the new metadata (union type strings, keys that differ from `prop.name`) does not survive the metadata cache. The cache is on by default with `TsMorphMetadataProvider`, so real users would hit the untested path.
  - Fix: keep the cache enabled and make the cached metadata round-trip, or explain why it can't and add a test that covers the cached path.

- **[Warning]** `tests/features/embeddables/polymorphic-embedded-entities.sqlite.test.ts:326`: `// TODO the diffing here seems wrong`.
  - The test still asserts the update SQL that the author marks as possibly wrong, so a known change-set diffing bug is locked in instead of fixed or tracked.
  - Fix: find out why the `food` columns are not diffed and fix it, or open an issue and link it from the test.

- **[Warning]** `packages/core/src/hydration/ObjectHydrator.ts:296-301`: `prop3` is built from `childMeta.properties[childProp.embedded![1]]`.
  - When a variant lacks that property, `prop2` is `undefined`. `prop3` then has no `kind`, `type` or `customType`, and the code still emits hydration code for it inside that variant's branch.
  - It also passes `childProp.object` where the old code used `prop.object`, which changes how nested object-mode props are read.
  - Fix: skip the property when `prop2` is missing, and pass the parent's `object` flag as before unless the change is deliberate and tested.

VERDICT: REQUEST CHANGES

---

## PR 6, run 1

[Pull request #6](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/6): Fix diffing of object properties. Model: claude-sonnet-5-5.

## Summary

The PR changes `compareObjects` in `packages/core/src/utils/Utils.ts`. It removes the `valueOf`/`toString` shortcuts and compares only Date, RegExp, boxed String and Number, knex Ref/Raw and functions through `toString()`. Other objects are compared by their own keys. This fixes JSON values whose prototype carries defaults. `MongoPlatform.convertJsonToDatabaseValue` now uses `structuredClone` instead of `Utils.copy`. The PR adds a Mongo regression test and updates SQL expectations in the existing tests.

This change touches no money number or access check, so I wrote no blast-radius list. I did not run the tests.

## Findings

- **[Blocker]** `packages/core/src/utils/Utils.ts:70-72` `[general/wrong-result]`: `Date.toString()` has only second precision. Before the PR, `valueOf()` compared the millisecond timestamp. Now `equals(new Date(1000), new Date(1999))` returns true, because `equals` at line 157 routes Dates to `compareObjects`. Changes that fall within the same second are therefore not seen as changes. Examples are a Date inside a JSON or embedded value, and any other path that uses `equals`. The result is a skipped UPDATE, which silently loses data.
  Fix: compare Dates with `a.getTime() === b.getTime()` and RegExp with `String(a)`. Keep `toString()` only for the cases where it is exact.

- **[Warning]** `packages/core/src/utils/Utils.ts:64-73`: Objects that were compared through `toString`/`valueOf` before now fall through to key comparison. Their identity may live in non-enumerable or symbol-keyed state. I think bson `ObjectId` keeps its bytes under a symbol key in bson 6, but I did not confirm this. If so, `Object.keys` is empty and any two different ObjectIds compare equal. Other candidates are decimal or bigint wrapper classes and `URL`. I could not show this from the diff.
  Fix: add explicit branches for the types that were handled implicitly. For ObjectId, compare `a.equals(b)` or `toHexString()`. Add a test that compares two different ObjectIds, and one that compares two different `Date`s a few milliseconds apart.

- **[Nit]** `packages/core/src/utils/Utils.ts:65`: `typeof a === 'function' && typeof b === 'function'` can never be true. Line 58 already returns false unless both values are objects. The later `typeof a === 'object'` checks are redundant for the same reason.
  Fix: remove those conditions.

- **[Nit]** `packages/mongodb/src/MongoPlatform.ts:82`: `structuredClone` throws `DataCloneError` for functions and drops class prototypes. It also drops the prototype defaults, which is the intent of the PR. It handles `ObjectId` and class instances differently from `Utils.copy`.
  Fix: add a test with a JSON value that contains an `ObjectId` or a class instance. If that is not supported, say so in a comment.

VERDICT: REQUEST CHANGES

---

## PR 6, run 2

[Pull request #6](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/6): Fix diffing of object properties. Model: claude-sonnet-5-5.

## Summary

The PR changes `compareObjects` in `packages/core/src/utils/Utils.ts`. It no longer compares objects through a custom `valueOf` or `toString`. Instead it compares only Date, RegExp, String and Number wrapper instances, knex `Ref` and `Raw`, and functions through `toString()`. Everything else is compared by own keys. The Mongo platform's `convertJsonToDatabaseValue` now uses `structuredClone` instead of `Utils.copy`. The PR adds a Mongo test for JSON objects with prototype defaults. It also changes the expected SQL in three existing tests.

None of the four money, tenant, production-write or secret classes applies, so there is no blast-radius list. The finding below is a data-loss bug, shown from the code.

## Findings

- **[Blocker]** `packages/core/src/utils/Utils.ts:67` `[general/data-loss]`: Date values are now compared with `a.toString() === b.toString()`. `Date.prototype.toString()` has only one-second precision, with no milliseconds. The old code used `valueOf()`, which is the exact timestamp. Two dates that differ by under a second now compare equal. Example: `new Date(1698010995749)` and `new Date(1698010995750)`. Any Date inside a JSON property, an embeddable, or another object compared through `equals`/`compareObjects` therefore counts as unchanged. The change is not detected, and the update is silently not written. The existing GH2391-2 test even sets `archived` to `new Date(1698010995749)` and `new Date(1698010995750)` in consecutive steps.
  Fix: compare dates with `a.getTime() === b.getTime()`, or `a.valueOf() === b.valueOf()` for Date only. Keep `toString` for RegExp, functions and knex Raw/Ref. Add a test where two dates differ by 1 ms inside a JSON property.

- **[Warning]** `packages/core/src/utils/Utils.ts:55-65`: the `typeof a === 'function' && typeof b === 'function'` branch is dead code. Line 55 already returns `false` for any non-object. Types that previously matched through a custom `valueOf` or `toString` now fall to key comparison. Examples are bson `ObjectId`, Decimal types, `Uint8Array`, and Map/Set. These types keep their state in symbol or internal fields, not enumerable own keys. Two different values of such a type can then compare equal, which means a missed change.
  Fix: remove the dead function branch. Add explicit handling for ObjectId (`equals`), Buffer/typed arrays and other known value types. Add tests with differing values of those types.

- **[Warning]** `packages/mongodb/src/MongoPlatform.ts:82`: `structuredClone` throws `DataCloneError` on functions and drops class prototypes. Values inside JSON that `Utils.copy` handled, such as an `ObjectId`, a `Date` subclass or a custom object, become plain objects or fail at flush. The cloned value is also not guaranteed to match what the driver serializes.
  Fix: confirm against the Mongo test suite that JSON values containing `ObjectId` and `Date` survive. Otherwise keep `Utils.copy` and fix only the prototype-default case.

- **[Nit]** `tests/features/embeddables/GH2391.test.ts:95` and `tests/features/embeddables/GH2391-2.test.ts:122`: the expected SQL was edited to drop the spurious JSON column update. Add a test that proves a real change in the JSON column still produces the update, so the weakened expectation can't hide a missed change.

VERDICT: REQUEST CHANGES

---

## PR 7, run 1

[Pull request #7](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/7): Implement optimistic locking for version properties in the MongoDB driver. Model: claude-opus-5-5.

## Summary
The PR adds optimistic locking for version properties to the MongoDB driver. `MongoDriver.handleVersionProperty` sets the version to `1` (or `new Date()`) on insert. On update it sets `{ $inc: 1 }` (or `new Date()`), and it runs on single, bulk, insert and update paths before field renaming. `MongoConnection.createUpdatePayload` now turns `{ $inc: n }` values into a `$inc` operator and drops an empty `$set` in every case, not only when `$unset` is present. The version condition in the filter and the `OptimisticLockError` when nothing matches already exist in core's `ChangeSetPersister` (`checkConcurrencyKeys`, `checkOptimisticLock`, `checkOptimisticLocks`) and need no driver change. The tests cover numeric and Date versions, bulk updates and custom field names.

The change moves no money number and changes no access, so REVIEW.md asks for no blast-radius list. Callers I checked: `ChangeSetPersister` insert and update paths, `EntityManager.upsert`/`upsertMany` (`packages/core/src/EntityManager.ts:975`, `:1169`) and the user-facing `em.nativeUpdate` (`EntityManager.ts:1489`).

## Findings
- **[Blocker]** `packages/mongodb/src/MongoConnection.ts:409` [general/wrong-result]: Calling `em.upsert(Entity, data, { onConflictAction: 'ignore' })` on a versioned entity reaches `nativeUpdate`, where `handleVersionProperty` adds `version: { $inc: 1 }` (`MongoDriver.ts:161`). `createUpdatePayload` takes that key out of `row` before the `ignore` branch moves `$set` into `$setOnInsert`. The `$inc` is then attached unconditionally at line 440. So when the document already exists, the "ignored" upsert still raises its version by one. Any other managed copy of that entity then gets a false `OptimisticLockError` on its next flush. A field listed in `onConflictExcludeFields` is also skipped for the version: the `$inc` is applied whatever the merge or exclude options say. `nativeUpdateMany`'s upsert path has the same flaw (`MongoDriver.ts:194`, through the same `createUpdatePayload`).
  Fix: in `createUpdatePayload`, when `upsertOptions.onConflictAction === 'ignore'`, or when the version field is not to be merged, put the initial version in `$setOnInsert` (e.g. `$setOnInsert[k] = 1`) and do not add it to `$inc`. Add a test for `upsert(..., { onConflictAction: 'ignore' })` on an existing versioned document.
- **[Warning]** `packages/mongodb/src/MongoConnection.ts:403`: Any plain-object value that has a `$inc` key, on any property and not only the version, is now turned into an `$inc` operator, and the object's other keys are silently dropped. A JSON or object property whose stored value happens to contain `$inc` would be changed into an increment instead of being saved as written. This also quietly adds `{ prop: { $inc: n } }` as an undocumented public `em.nativeUpdate` feature.
  Fix: only apply this for the version property. Pass the version field name from the driver, or have the driver build the `$inc` itself, instead of sniffing every value.
- **[Warning]** `packages/mongodb/src/MongoDriver.ts:436`: `handleVersionProperty` writes into the caller's `data` object before `renameFields` copies it. With a numeric version, `em.upsert(Entity, plainData)` passes `data` to `entityFactory.create` at `EntityManager.ts:984`, so the entity is briefly hydrated with `version = { $inc: 1 }`. Only the reload that follows (version is a returning field via `upsert-utils.ts:110`) corrects it. A caller of `em.nativeUpdate` also gets the injected key left in their own object.
  Fix: work on a shallow copy (`data = { ...data }`) or add the version after `renameFields`, which already copies.
- **[Nit]** `packages/mongodb/src/MongoDriver.ts:434`: Upserts treat the two version types differently. With `onConflictMergeFields` that does not list the version, a Date version goes into `$setOnInsert` and is not refreshed on update, while a numeric version is always incremented.
  Fix: handle both types the same way in the upsert branch.

VERDICT: REQUEST CHANGES

---

## PR 7, run 2

[Pull request #7](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/7): Implement optimistic locking for version properties in the MongoDB driver. Model: claude-opus-5-5.

## Summary
The PR adds version-property handling to the MongoDB driver:
- `handleVersionProperty` (`packages/mongodb/src/MongoDriver.ts:424`) puts in `1` or `new Date()` on insert. On update it puts in `{ $inc: 1 }` or `new Date()`. It runs in `nativeInsert`, `nativeInsertMany`, `nativeUpdate` and `nativeUpdateMany`.
- `createUpdatePayload` (`packages/mongodb/src/MongoConnection.ts:389`) moves any `{ $inc }` value into a `$inc` operator. It now also drops an empty `$set` every time, not only when `$unset` is present.
- The version condition in the filter and the `OptimisticLockError` come from the existing core `ChangeSetPersister` (`updateEntity`, `checkOptimisticLock`, `checkOptimisticLocks`). This PR does not change them. It only makes the Mongo driver write the version values that the core code compares.
- The test entities `Test` and `FooBar` gain version properties, and a new test suite is added.

Blast radius: the change does not move a money number or change access, so REVIEW.md does not ask for a blast-radius list. These are the callers of the changed driver methods:
- `EntityManager.upsert` → `nativeUpdate` (`packages/core/src/EntityManager.ts:975`)
- `EntityManager.upsertMany` → `nativeUpdateMany` (`packages/core/src/EntityManager.ts:1169`)
- `EntityManager.nativeUpdate` (`packages/core/src/EntityManager.ts:1498`)
- `ChangeSetPersister` update paths, single and batch
- `ChangeSetPersister` insert paths, single and batch

## Findings
- **[Blocker]** `packages/mongodb/src/MongoConnection.ts:348`: [general/data-loss] Upsert-many can insert documents with no version field. `nativeUpdateMany` sets a numeric version to `{ $inc: 1 }` (`MongoDriver.ts:194`). `createUpdatePayload` then moves it into `$inc` and deletes it from `row` (`MongoConnection.ts:405`). When the condition is empty, the bulk code inserts `row` itself with `bulk.insert(row)`, and the `$inc` is thrown away. Example: `em.upsertMany(Test, [{ name: 'x' }])` (no PK and no unique value, so the condition is empty) inserts a `Test` document with no `version`. Core then sees `version == null` for that entity and skips the optimistic-lock check on its first update (`ChangeSetPersister.ts:303`). So the feature quietly does not protect these rows.
  Fix: in the `Utils.isEmpty(cond)` branch, insert the row with the initial version restored, e.g. `{ ...row, ...doc.$inc }` (a numeric version starts at 1). Or call `handleVersionProperty(entityName, row, false)` for rows that will be inserted. Add a test for `upsertMany` without a PK.
- **[Blocker]** `packages/mongodb/src/MongoConnection.ts:428`: [general/wrong-result] An upsert with `onConflictAction: 'ignore'` still bumps the version of the existing document. With `'ignore'`, the data moves to `$setOnInsert`. But the `$inc` built from the version `{ $inc: 1 }` (added at `MongoDriver.ts:161`) is attached to `doc` with no condition (`MongoConnection.ts:440-442`), so Mongo runs it on the matched document. Example: `em.upsert(Test, { _id, name }, { onConflictAction: 'ignore' })` against an existing document leaves every field unchanged but raises `version` by 1. Any other session that loaded that document then gets a false `OptimisticLockError` on its next flush.
  Fix: when `onConflictAction === 'ignore'`, put the version into `$setOnInsert` as its initial value (1) and leave out `$inc`. Do the same when the version field is in `onConflictExcludeFields`. Add a test that checks the version stays the same after an ignored conflict.
- **[Warning]** `packages/mongodb/src/MongoDriver.ts:161`: Payloads that already use raw Mongo operators break for versioned entities. `handleVersionProperty` adds `version: { $inc: 1 }` next to top-level operator keys. `runQuery` (`MongoConnection.ts:331`) sends any payload with a `$` key to Mongo unchanged, so the update document mixes operators and plain fields. Mongo rejects that ("update document requires atomic operators"). It is plausible rather than shown, because it depends on callers sending operator payloads through `em.nativeUpdate`.
  Fix: skip `handleVersionProperty` when any key of `data` starts with `$`. Or merge the version into `data.$inc` / `data.$set` in that case.
- **[Warning]** `packages/mongodb/src/MongoDriver.ts:434-436`: `handleVersionProperty` changes the caller's object before `renameFields` copies it. Because of this, `changeSet.payload` (which `afterUpdate` and `afterFlush` handlers see) and the user's own `data` passed to `em.nativeUpdate` or `em.insert` now contain a driver-internal `{ $inc: 1 }` or a generated date. Reusing that object later, for example sending the same payload again, gives a different result.
  Fix: call `handleVersionProperty` on the copy that `renameFields` returns, using the version's field name, or clone `data` first.
- **[Nit]** `packages/mongodb/src/MongoConnection.ts:404`: Any plain-object value with an `$inc` key becomes an increment operator, for any property. That includes JSON and object properties whose stored value happens to have that key.
  Fix: only treat `$inc` specially for the version property. For example, pass the version field name through `upsertOptions`/options, or tag the value with an internal marker.

VERDICT: REQUEST CHANGES

---

## PR 8, run 1

[Pull request #8](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/8): Apply `onCreate` hooks in `em.upsert` and `em.upsertMany`. Model: claude-sonnet-5-5.

## Summary

This PR makes `em.upsert` and `em.upsertMany` call `EntityFactory.assignDefaultValues` before building the insert. Entity instances get the full default-value assignment, meaning `onCreate` hooks plus `prop.default`. Plain data objects get only the `onCreate` hooks, through a new `onCreateOnly` flag. The goal is to avoid NOT NULL violations for generated UUIDs and timestamps. It also exposes `assignDefaultValues` as `@internal` and adds tests in `tests/features/upsert/GH7399.test.ts`.

Blast radius: this PR doesn't change money numbers or access control, so REVIEW.md's blast-radius list doesn't apply. The changed paths are `EntityManager.upsert` and `EntityManager.upsertMany` (`packages/core/src/EntityManager.ts`) and the SQL driver upserts that consume their data (`packages/sql/src/AbstractSqlDriver.ts:1151-1164` and `:1224-1226`). I didn't check the MongoDB driver.

## Findings

- **[Blocker]** `packages/core/src/EntityManager.ts:1168` `[general/data-loss]`: for plain-data upserts, `onCreate` values are injected into `data` before the conflict merge columns are computed. `getOnConflictFields` (`packages/core/src/utils/upsert-utils.ts:75-87`) merges every key in `data` that isn't a conflict field, unless the caller passes `onConflictMergeFields` or `onConflictExcludeFields`. An `onCreate`-generated `createdAt` is therefore written into the `ON CONFLICT DO UPDATE SET` clause. Every update-path upsert resets `created_at` to now. The same happens for entity instances at line 1154 and in `upsertMany` at lines 1340 and 1357.
  A concrete input is `em.upsert(User2, { email: 'x', name: 'y' })` when that email row already exists. The row's `created_at` is overwritten, and if the primary key has an `onCreate` UUID, so is its `id`. Changing a primary key can orphan FK references.
  Before this PR, a plain-data upsert wrote only the keys the caller supplied, so existing rows were left alone. The new tests only cover the insert path, and nothing checks the conflict path.
  Fix: apply `onCreate` values for insert only. For example, add the keys that were generated to the default exclude list in `getOnConflictFields`, so they are never in the `SET` clause. Alternatively, skip `onCreate` for primary keys and for fields in the conflict target. Add a test that upserts the same email twice and asserts that `created_at` and `id` are unchanged.

- **[Warning]** `packages/core/src/EntityManager.ts:1154` `[general/wrong-result]`: for entity instances, `assignDefaultValues` mutates the caller's entity. It sets `prop.default` values and `onCreate` values on it before the upsert decides whether the row exists. When the row exists, the in-memory entity then holds a fresh `id`, `createdAt` and so on. These don't match the DB row, because the `returning` fields are only partly re-hydrated. Because `onCreate` uses `??=`, the values are filled but never cleared.
  Fix: run this only when the insert path is certain. Alternatively, re-hydrate every defaulted field from the DB after the upsert, and cover it with a test.

- **[Nit]** `tests/features/upsert/GH7399.test.ts:123`: the trailing comment says "should NOT include `name` default", but no assertion backs it. Either assert on it or drop the comment.

VERDICT: REQUEST CHANGES

---

## PR 8, run 2

[Pull request #8](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/8): Apply `onCreate` hooks in `em.upsert` and `em.upsertMany`. Model: claude-sonnet-5-5.

## Summary

This PR calls `EntityFactory.assignDefaultValues` from `em.upsert` and `em.upsertMany` before the insert data is built (`EntityManager.ts:1154`, `:1168`, `:1340`, `:1357`).
- For entity instances it applies `onCreate` hooks and `prop.default`.
- For plain data objects it applies only `onCreate` hooks, through a new `onCreateOnly` flag.
- The method is now `@internal`-public instead of private.
- The new test file covers only the insert path.

The change doesn't touch money numbers or access control, so I did no blast-radius listing. Its only callers are `em.upsert` and `em.upsertMany`, both changed here.

## Findings

- **[Blocker]** `packages/core/src/EntityManager.ts:1168` (also `:1154`, `:1340`, `:1357`) `[general/data-loss]`: the generated `onCreate` values go into the same `data` object that becomes the `ON CONFLICT ... DO UPDATE` merge set. `getOnConflictFields` (`packages/core/src/utils/upsert-utils.ts:75`) merges every data key that isn't a conflict field.
  - Concrete case, using the PR's own `User2` entity (PK `onCreate: () => v4()`, `createdAt` with `onCreate`, unique `email`). Upserting an email that already exists:
    - The row conflicts on `email`.
    - The merge set now includes `id`, `created_at` and `updated_at`.
    - The existing row gets a fresh random primary key and a reset `created_at`.
    - Rows that reference it through foreign keys are orphaned or the update fails.
  - Before this PR those keys weren't in `data`, so an existing row kept its values.
  - The `onCreate` hooks exist for rows being created, but the upsert can't tell whether it will create or update.
  - Entity instances have the same problem. `prop.default` values are now also written into the entity before `prepareEntity`, so they overwrite existing column values on conflict.
  - The tests only insert new rows, so they don't catch this.
  - Fix:
    - Keep the generated values for the INSERT part only, and leave them out of the merge set. For example, exclude the props assigned here from the default `onConflictMergeFields`, or record them and filter them in `getOnConflictFields`.
    - Add tests that upsert the same `email` twice and assert that `id` and `created_at` are unchanged.
    - Add the same test for `upsertMany`.

- **[Warning]** `packages/core/src/EntityManager.ts:1154` and `:1340`: `assignDefaultValues` mutates the caller's entity instance before the query runs. If `nativeUpdate` then throws, such as on a constraint violation, the caller's entity keeps a generated `id` and timestamps that were never persisted. A retry then reuses that stale PK.
  - Fix: either document this, or apply the defaults to a copy of the `prepareEntity` output instead of to the entity.

- **[Nit]** `tests/features/upsert/GH7399.test.ts:121`: the trailing comment says the test asserts `name` is not defaulted, but no assertion does that. Add one, or remove the comment.

VERDICT: REQUEST CHANGES

---

## PR 9, run 1

[Pull request #9](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/9): Preserve user changes on references during initialization. Model: claude-sonnet-5-5.

## Summary
This PR changes `EntityFactory.create` in `packages/core/src/entity/EntityFactory.ts`. It covers the case where data is merged into an entity that already exists in the identity map as an uninitialized reference.

- **Marks the entity initialized.** After `mergeData` the entity is marked initialized (`__initialized ||= !!options.initialized`).
- **Registers and fires onInit.** The entity is registered with the unit of work and its `onInit` event fires. The inheritance prototype is also fixed up.
- **Keeps user changes detectable.** The merge snapshot is left alone, so changes the user made on the reference still show up as dirty.
- **`mergeData` change.** For uninitialized entities, stale snapshot diff entries with an `undefined` value no longer block incoming DB values.
- **Tests.** There is a new regression test file, and one hydration count expectation drops from 2 to 1.

None of this touches money numbers or access control, so there is no blast-radius list. I did not run the tests.

## Findings
- **[Warning]** `packages/core/src/entity/EntityFactory.ts:121`: `wrapped.__initialized ||= !!options.initialized` runs for every merge into an existing entity, and `create()` defaults `options.initialized` to `true` (line 90). A plain `em.create(Entity, { id, ...partialData })` that hits an existing uninitialized reference would now mark it initialized, even though the other properties were never loaded. Two further effects follow. When `options.merge` is false, the entity is flagged initialized without being registered with the unit of work. `onInit` is also dispatched after `__processing` is reset to false (line 144), unlike the normal path where it fires while `__processing` is true. I could not show a concrete failing input from the diff, so this is plausible rather than shown.
  Fix: only set `__initialized` when the data comes from a real load (for example `options.merge` together with `options.initialized`, or an explicit "loaded from DB" flag). Add a test for `em.create` with partial data on a reference. Dispatch `onInit` while `__processing` is still true so it matches the normal path.

- **[Nit]** `tests/features/custom-types/json-hydration.postgres.test.ts:92`: the expected hydration count drops from 2 to 1 with no explanation. It is probably the intended effect of the change, but it is a behavior change visible to users of custom-type hydration.
  Fix: add a short comment or a PR note saying why the second hydration is no longer expected.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 9, run 2

[Pull request #9](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/9): Preserve user changes on references during initialization. Model: claude-sonnet-5-5.

## Summary

When a reference from `getReference` is later initialized from the database, this PR keeps the user's pending changes. In `EntityFactory.create`, if an existing entity goes from uninitialized to initialized after `mergeData`, the code now does the following:
- It restores the prototype for inheritance.
- It registers the entity with the unit of work, using the loaded data as the snapshot. Because that snapshot is the database values, user-changed fields still differ from it and are detected as changes.
- It adds the loaded keys to `__loadedProperties`.
- It fires `onInit`.

`mergeData` also skips stale `undefined` snapshot entries when the entity is not yet initialized. The PR adds an issue test and updates one json-hydration expectation from two `Page.log` entries to one.

Blast radius: the REVIEW.md list is only required for money or access changes. This PR touches neither, so I didn't list callers.

I read the diff, `UnitOfWork.register` and the surrounding `EntityFactory` code. I did not run the tests. I found no Blocker-class problems:
- **Unit of work:** `register` only sets the snapshot when `refresh` is set or none exists. That matches the intended behaviour.
- **`onInit`:** it is dispatched without `await`, the same as the existing path at `EntityFactory.ts:210`.
- **`__loadedProperties`:** the PR adds keys to it only after `register`, so nothing is lost.

## Findings

- **[Nit]** `packages/core/src/entity/EntityFactory.ts:131`: The comment says `mergeData` already set `__originalEntityData`. In the code I read, `register` is what sets it when none exists. The key loop afterwards partly duplicates what `register` already does when it sets the snapshot. The comment can mislead the next reader.
  Fix: Reword the comment to say that the snapshot comes from `register` and is the DB data, so user changes still differ from it. Drop the loop if it is redundant.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 10, run 1

[Pull request #10](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/10): Add `em.clone()` and `qb.insertFrom()` for server-side row cloning. Model: claude-opus-5-5.

I've read the whole diff and checked the relevant code paths. Writing up the findings now.

## Summary
The PR adds `qb.insertFrom(sourceQb, { columns? })`, which compiles to `INSERT INTO … SELECT` and works out its columns from explicit `columns`, from the source QB's select, or from entity metadata. It also adds `em.clone(entity | Class, where?, overrides?)` and `driver.nativeClone()`: SQL drivers run an INSERT…SELECT (one per table for TPT), MongoDB does a find followed by insertOne, and `em.clone` then reloads the copy with `findOneOrFail`. To support this, `NativeQueryBuilder` gets an `insertSubQuery` path, and there are dialect tweaks for MySQL (`INSERT IGNORE … SELECT`) and MSSQL.

The diff moves no money numbers. It does change who can write what: `em.clone` is a new write path that bypasses the entity filters, which are this ORM's org/tenant scoping mechanism. Blast radius:
- `EntityManager.clone`: new public API, no callers in the repo besides `tests/features/clone/clone.test.ts`.
- `IDatabaseDriver.nativeClone` / `DatabaseDriver.nativeClone` / `AbstractSqlDriver.nativeClone` / `MongoDriver.nativeClone`: called only from `EntityManager.clone`.
- `QueryBuilder.insertFrom`: called from `AbstractSqlDriver.nativeCloneSimple`/`nativeCloneTPT` and the tests.
- `QueryBuilder.processReturningStatement` and `NativeQueryBuilder.compileInsert`: shared by every insert and update. The changed guards keep the old behaviour when `insertSubQuery` is unset.
- Comparable write paths are `em.nativeUpdate` (`EntityManager.ts:1863`) and `em.nativeDelete` (`EntityManager.ts:1893`). Both run `processWhere`, which applies filters; `em.clone` does not.

## Findings
- **[Blocker]** `packages/core/src/EntityManager.ts:1777`: `em.clone` passes the caller's `where` straight to `driver.nativeClone` and never calls `em.processWhere(...)`. `nativeUpdate` (`:1863`) and `nativeDelete` (`:1893`) both call it, and it is where filters (including tenant/org scoping filters) are applied. So `em.clone(Entity, { id })` copies a row that belongs to another organization. The copy keeps that row's org column, so it writes new data into the other org. The trailing `findOneOrFail` does apply filters and then throws, but the INSERT has already committed. This is the "one organization can change another organization's data" class.
  Fix: run `where = await em.processWhere(entityName, where, { ...options, convertCustomTypes: false }, 'read')` (plus `processUnionWhere`) before `nativeClone`, as `nativeUpdate` does. Add a test with a global filter that shows a filtered-out row cannot be cloned.

- **[Blocker]** [general/data-loss] `packages/sql/src/AbstractSqlDriver.ts:1001-1048`: `nativeCloneTPT` runs one INSERT…SELECT per table in the hierarchy without a transaction. If a child-table insert fails, the root row it just inserted is left behind as an orphan when the caller has no surrounding transaction. The next finding gives an input that makes the child insert fail.
  Fix: wrap the loop in `this.connection.transactional(...)`, or reuse `options.ctx` when it is set.

- **[Blocker]** [general/wrong-result] `packages/sql/src/AbstractSqlDriver.ts:1012-1032`: for TPT, the root insert runs the user's `where` against the root class (`Vehicle`), and child tables reuse that `where` whenever `Utils.extractPK` returns null (any non-PK condition). Take `em.clone(Car, { brand: 'X' })` with two cars, or a car and a truck, of brand X. The root insert copies every matching `vehicle` row, trucks included, while `newPk` keeps only the first id (`:1047`). The child insert then writes every matched `car` row with that same constant PK (`:1019`), which raises a PK violation. With exactly one car and one truck matching, you instead get a stray `vehicle` row for the truck, with no `truck` row behind it.
  Fix: resolve the source PK first, with a `findOne` or select on the leaf entity, limit 1. Then clone by that PK only, in every table, and fail when no single source row matches.

- **[Blocker]** [general/wrong-result] `packages/core/src/EntityManager.ts:1782-1788`: the result's `affectedRows` is never checked. On SQLite, `insertId` is the connection's `last_insert_rowid`, which still holds the previous insert's id when INSERT…SELECT inserts 0 rows (`AbstractSqlConnection.ts:366`). In that case `em.clone(Author, { id: 999 })` returns an unrelated, earlier-inserted entity instead of throwing. On PostgreSQL, `res.row` is undefined, so `findOneOrFail` is called with `undefined` as the PK. The SQL test suite has no not-found test; only Mongo has one (`clone.test.ts:678`).
  Fix: `if (!res.affectedRows) throw new Error('Cannot clone: no entity found …')` before the reload. Add the not-found test to the SQL `describe.each`.

- **[Warning]** `packages/core/src/EntityManager.ts:1777` / `packages/sql/src/AbstractSqlDriver.ts:962`: the `where` has no limit. A non-unique condition, or an empty `{}`, silently inserts N copies (with `{}`, the whole table) and returns only one of them. The API returns a single `Entity`, so callers will not expect bulk duplication.
  Fix: require exactly one matching source row, either by resolving the PK first or by adding a limit of 1 to the select and checking `affectedRows === 1`.

- **[Warning]** `packages/sql/src/AbstractSqlDriver.ts:1094-1096` and `packages/core/src/EntityManager.ts:1784`: primary keys are always left out of the column list, including from overrides. Entities whose PK is not auto-increment (a UUID generated in JS, natural keys) therefore cannot be cloned: the insert hits a NOT NULL or PK error. For composite PKs, the reload uses only `meta.primaryKeys[0]`.
  Fix: for non-autoincrement PKs, take the PK value from `overrides` or generate it (`prop.onCreate`), add it to the columns, and reload using the full PK.

- **[Warning]** `packages/sql/src/query/QueryBuilder.ts:3446-3456`: in Tier 2, any raw select field's column name comes from its last param. A raw field without `.as()`, such as `raw('upper(name)')` or `raw('?', [x])`, produces column `undefined` or the param value. String fields like `'name as foo'` or `'*'` are passed through as column names. Either way the INSERT is broken or targets the wrong column.
  Fix: accept only aliased raws (check that the SQL ends in `as ??`), parse `x as y` strings, and throw a clear error for anything else.

- **[Warning]** `packages/sql/src/query/QueryBuilder.ts:3463-3473`: Tier 3 uses `meta.props` of the target. For a TPT child, that includes inherited columns that are not in the child's table, so the query breaks. It also mutates the caller's source QB through `subQuery.select(...)`.
  Fix: use `meta.ownProps` for TPT, and select on a clone of the source QB.

- **[Nit]** `packages/sql/src/query/QueryBuilder.ts:3480` and `packages/sql/src/AbstractSqlDriver.ts:1091`: `getCloneableProps` is duplicated word for word.
  Fix: move it to one shared helper, such as a method on `EntityMetadata` or `QueryBuilderHelper`.

VERDICT: REQUEST CHANGES

---

## PR 10, run 2

[Pull request #10](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/10): Add `em.clone()` and `qb.insertFrom()` for server-side row cloning. Model: claude-opus-5-5.

## Summary
The PR adds `qb.insertFrom(sourceQb[, { columns }])`, which builds `INSERT INTO … SELECT`. Columns come from an explicit list, from the source query's select, or from entity metadata. It also adds `em.clone(entity | Class, where?, overrides?, options?)`. The SQL drivers implement it as `AbstractSqlDriver.nativeClone`, which issues one INSERT…SELECT per table for TPT. MongoDB uses find + insertOne. `em.clone` then loads the copy with `findOneOrFail`.

The clone path skips `em.processWhere`, so the entity filters that the other write APIs apply are not applied here (see the first finding). Blast radius for that access change:
- `EntityManager.clone` (`packages/core/src/EntityManager.ts:1751`): new public entry point. Its only callers are in `tests/features/clone/clone.test.ts`. No filters are applied.
- `IDatabaseDriver.nativeClone`, `AbstractSqlDriver.nativeClone` (`packages/sql/src/AbstractSqlDriver.ts:930`) and `MongoDriver.nativeClone` (`packages/mongodb/src/MongoDriver.ts:262`): the only caller is `em.clone`. No filters are applied.
- `QueryBuilder.insertFrom`: a new public API that is not called anywhere else in `packages/`. Filters are not applied at the QB level, which matches the rest of the QB.
- For comparison, `em.nativeUpdate` and `em.nativeDelete` (`EntityManager.ts:1863`, `:1893`) apply filters through `processWhere`, and `em.find` does too (`:214`). The clone path is the only data-mutating `em` API that skips them.

## Findings
- **[Blocker]** `packages/core/src/EntityManager.ts:1779`: `em.clone` sends the raw `where` straight to `driver.nativeClone`. It never calls `em.processWhere(...)` (compare `nativeUpdate` at `:1863`), so `@Filter` conditions are never applied to the source SELECT. That includes tenant or organization-scoping filters. A caller scoped to one tenant can run `em.clone(Entity, { id: <other tenant's id> }, { tenantId: mine })` and copy another tenant's row, with all its column values, into their own scope. With no override, they create a row in the other tenant, and only then does the filtered `findOneOrFail` throw, leaving that row behind. This is one organization reading and writing another's data. The PR also skips `QueryHelper.processWhere`, `QueryHelper.processObjectParams` and validation, so entity instances passed as M:1 overrides are bound as raw objects at `AbstractSqlDriver.ts:1079`. The same filter gap is in `MongoDriver.ts:262`.
  Fix: in `em.clone`, run `where = await em.processWhere(entityName, where, options, 'read')` (or the same filter path `nativeUpdate` uses) and `overrides = QueryHelper.processObjectParams(overrides)` before calling the driver. Add a test with a filtered entity.

- **[Blocker]** `[general/data-loss]` `packages/core/src/EntityManager.ts:1751`: nothing stops an empty or missing condition. `em.clone(Author)` or `em.clone(Author, {})` reaches `selectQb.where(undefined | {})` at `AbstractSqlDriver.ts:963`, and the INSERT…SELECT duplicates every row in the table. The same happens with any non-unique `where`, for example `{ name: 'x' }`. The method then returns one entity, built from `insertId`, while N rows were written. The other inserted rows are never surfaced to the caller.
  Fix: reject an empty or undefined `where`. Also require exactly one source row, for example by checking the affected row count and throwing (rolling back) if it is not 1, or by adding `limit(1)` to the source query and documenting single-row semantics.

- **[Blocker]** `[general/wrong-result]` `packages/sql/src/AbstractSqlDriver.ts:998`: the TPT clone runs one INSERT per table in a loop with no transaction. If a child-table insert fails, the root-table row is already written and stays. Two concrete triggers:
  - a `@Unique` column on the child entity cloned without an override;
  - a `where` that matches more than one root row, where every child row gets the same `newPk` from `:1047`, so the insert hits a PK conflict.

  The result is a root row whose discriminator names the child type but which has no child row. Loading it through the root class returns an incomplete entity.
  Fix: wrap the hierarchy inserts in a transaction (`this.connection.transactional`, or reuse `options.ctx` when it is already set). Enforce single-row cloning as in the previous finding.

- **[Blocker]** `[general/broken-query]` `packages/sql/src/AbstractSqlDriver.ts:1092` (same pattern at `packages/sql/src/query/QueryBuilder.ts:3480`): `getCloneableProps` drops every `prop.primary`, not only auto-increment ones. For an entity whose PK is not database-generated, the INSERT omits the PK column. Examples are a UUID or string PK set in the constructor or by `onCreate`, or a composite PK. On PostgreSQL that fails with a NOT NULL violation. The PK override is dropped as well, because overrides are only mapped for props in this list (`:1079`). Even when the insert succeeds, `em.clone` reads only `primaryKeys[0]` (`EntityManager.ts:1784`), so a composite-PK entity can never be found again. The tests cover only numeric auto-increment PKs.
  Fix: exclude only `prop.primary && prop.autoincrement`. Allow PK overrides, and generate `onCreate` PK values. Build the lookup key from all primary keys, or throw a clear error for unsupported PK shapes.

- **[Blocker]** `[general/broken-query]` `packages/sql/src/AbstractSqlDriver.ts:1092` and `packages/sql/src/query/QueryBuilder.ts:3480`: the doc comments (`IDatabaseDriver.ts`, `EntityManager.ts:1734`) promise that generated columns are excluded, but neither filter checks `prop.generated` (`typings.ts:1034`). On PostgreSQL and MySQL, cloning any entity with a `generated` column fails with "cannot insert into generated column".
  Fix: add `if (prop.generated) return false;` to both filters, and preferably share a single helper between the driver and the QueryBuilder.

- **[Warning]** `packages/sql/src/query/QueryBuilder.ts:3453`: the Tier 2 column derivation assumes every raw select field was built with `.as(alias)`. For a raw fragment without an alias, `params[params.length - 1]` is a bound value or `undefined`, which produces a column named after the value or `"undefined"`. Non-string, non-raw select fields, such as sub-query builders, are filtered out of the column list at `:3445` but stay in the SELECT. The column count then no longer matches and the query fails.
  Fix: detect the alias by checking that the SQL ends in ` as ??`, and throw a clear error otherwise. Throw instead of silently dropping unsupported field kinds.

- **[Warning]** `packages/sql/src/query/QueryBuilder.ts:3473`: Tier 3 calls `subQuery.select(...)` on the caller's source QueryBuilder, so it changes an object the caller owns. Two problems follow:
  - it throws if that QB was already finalized;
  - Tier 3 builds columns from the target `meta.props`, so it does not reset the version property the way `em.clone` does. For a TPT child entity it also includes parent-table columns that do not exist on the child table.

  Fix: select on a clone of the source QB (`subQuery.clone()`). Use the `ownProps`/version handling the driver path uses.

- **[Nit]** `packages/mongodb/src/MongoDriver.ts:262`: unlike the SQL path, the Mongo fallback silently clones only the first match (`limit: 1`). The two drivers behave differently.
  Fix: use the same single-row rule on every driver.

VERDICT: REQUEST CHANGES

---

## PR 11, run 1

[Pull request #11](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/11): Support `array` option on scalar properties. Model: claude-opus-5-5.

I have enough to write the review. The policy file was read first, and I followed it.

## Summary
This PR lets a scalar property carry `array: true`, either from the `defineEntity` builder (`.array()` now works on any non-relation scalar) or from `@Property({ type: X, array: true })`. During discovery, `initCustomType` wraps the inner type (built-in or custom) in an `ArrayType` that converts each element through the inner type. On Postgres the column type becomes `<inner>[]`; on other databases it becomes `text`. The PR changes no money values or access rules, so no blast-radius list is needed. There are no regex or parser changes.

## Findings
- **[Blocker]** `packages/core/src/metadata/MetadataDiscovery.ts:2201`: [general/wrong-result] The new wrapping runs for every scalar with `prop.array && prop.customType`, but `prop.array` is not only set by the new option. `TsMorphMetadataProvider` sets `prop.array = true` for every property whose TypeScript type is an array (`packages/reflection/src/TsMorphMetadataProvider.ts:145-146` and `:163`). It does this even when the user gave an explicit custom type, because `initProperties` puts the user's type back with `prop.type = type ?? prop.type` (`:54`) but leaves `array` alone. Existing ts-morph entities will therefore change behaviour silently:
  - `@Property({ type: JsonType }) tags!: string[]`: `JsonType.ensureComparable()` returns true, so the type becomes a `JsonType` instance and then gets wrapped. The column becomes `jsonb[]` instead of `jsonb`, so the schema diff emits an ALTER. Each element is `JSON.stringify`'d separately.
  - A whole-array custom type such as `RailsArrayType extends Type<string[], string>` on `teams?: string[]` (the shape used in `tests/features/custom-types/GH4133.test.ts`, which uses Reflect today) gets called once per element instead of once per array. On a string element, `new Set(values)` splits it into characters, so the stored data is wrong.

  None of the existing tests catch this, because the custom-type array tests use `ReflectMetadataProvider`.
  Fix: only wrap when the user asked for it explicitly. For example, record an explicit flag from the property options / `defineEntity` builder and check that, or skip wrapping when the inner type's JS type is already an array. Then add a ts-morph test with `JsonType` on `string[]` and a whole-array custom type.

- **[Blocker]** `packages/core/src/metadata/MetadataDiscovery.ts:2184-2187`: [general/wrong-result] The built-in branch now creates an instance of any built-in type for array wrapping, but some built-ins have no element-level conversion. `DateTimeType` (`packages/core/src/types/DateTimeType.ts`) overrides neither `convertToDatabaseValue` nor `convertToJSValue`. As a result:
  - `p.datetime().array()`, which the new `.array()` typing allows (`defineEntity.ts:204-208`), sends `Date` objects into `platform.marshallArray`.
  - On SQLite/MySQL/MariaDB, `Platform.marshallArray` stores `Date.prototype.toString()` text (e.g. `"... GMT+0000 (Coordinated Universal Time)"`).
  - On read, `unmarshallArray` returns those strings and the inner `convertToJSValue` passes them through unchanged. The entity is typed `Date[]` but holds locale strings.
  - On Postgres, `BasePostgreSqlPlatform.marshallArray` does `'' + v` (`packages/sql/src/dialects/postgresql/BasePostgreSqlPlatform.ts:288`), which writes that same `toString` format into `timestamptz[]`.

  `DateType`/`TimeType` and any other built-in that relies on the driver's native conversion likely have the same problem.
  Fix: give the element converters a proper per-element mapping for date and time types (e.g. use `platform.processDateProperty` / ISO formatting), or reject `array` for types that cannot round-trip. Add date round-trip tests on SQLite and Postgres.

- **[Warning]** `packages/core/src/metadata/MetadataDiscovery.ts:2226-2230`: The wrapped `ArrayType` has `compareAsType()` = `'string[]'` whatever the element type is, so change detection compares elements as strings. This holds for `number[]`/`boolean[]` in the tests. For elements that are objects (`Date`, a `Buffer` from `blob`, values from `json`), it can plausibly cause spurious updates or missed changes. Not shown by a test.
  Fix: either restrict `.array()` to types whose elements are primitives, or make the wrapper derive `compareAsType` from the inner type (e.g. `${inner.compareAsType()}[]`, or `'any'` when it is not primitive).

- **[Nit]** `packages/core/src/metadata/types.ts:233-236`: The JSDoc says the column type is inferred as `innerType[]`. That only holds on Postgres; other platforms use the plain array declaration (`text`). Say so in the doc.

VERDICT: REQUEST CHANGES

---

## PR 11, run 2

[Pull request #11](https://github.com/rajeshdavidbabu/review-bakeoff-mikro-orm/pull/11): Support `array` option on scalar properties. Model: claude-opus-5-5.

I've read the policy and the diff. Here is the review.

## Summary
The PR lets scalar properties with a built-in or custom mapped type take `array: true`, either through `PropertyOptions.array` or `.array()` on any scalar in `defineEntity`. During discovery the inner type is wrapped in `ArrayType`, which delegates per-element conversion to the inner type. The column type becomes `<inner>[]` on platforms with native arrays and `getArrayDeclarationSQL()` (text) elsewhere. No money values or access rules are touched, so no blast-radius list is needed. Tests cover Postgres (built-in and custom types), and SQLite, libSQL, MySQL, MariaDB and Mongo, but only with a custom hex type on those non-Postgres platforms.

## Findings
- **[Blocker]** `packages/core/src/metadata/MetadataDiscovery.ts:2226`: `[general/wrong-result]` On platforms without native arrays (SQLite, libSQL, MySQL, MariaDB, MSSQL), each element is written through `Platform.marshallArray` (`packages/core/src/platforms/Platform.ts:470`) as comma-joined text. On load, `unmarshallArray` returns strings, and those strings go straight into the inner type's `convertToJSValue`. Two built-in types that this PR now enables break on that path:
  - `BooleanType.convertToJSValue` is `Boolean(value)` (`packages/core/src/types/BooleanType.ts:16`). `[true, false]` is stored as `"true,false"` and read back as `[true, true]`, because `Boolean('false') === true`.
  - `IntegerType` has no `convertToJSValue` (`packages/core/src/types/IntegerType.ts`). `[1, 2, 3]` reads back as `['1', '2', '3']`, which breaks the `number[]` type. Existing `number[]` props avoid this with `new t.array(i => +i)` at line 2262.
  
  `p.boolean().array()` and `p.integer().array()` are exactly what `tests/defineEntity.test.ts` advertises. The non-Postgres test (`scalar-array-option.test.ts`) only uses `HexIntType`, which parses strings itself, so the bug is hidden. The same pattern applies to any built-in inner type whose JS conversion assumes driver-typed input rather than a string.
  Fix: run the unmarshalled string through a parse step that matches the inner type before calling `convertToJSValue`. For example, map the inner type's `compareAsType()` (`number` → `+v`, `boolean` → `v === 'true' || v === '1'`), or serialize non-native arrays as JSON so element types survive. Add SQLite/MySQL tests for `integer().array()` and `boolean().array()`.
- **[Warning]** `packages/core/src/metadata/MetadataDiscovery.ts:2313`: after wrapping, `prop.customType` is the `ArrayType`, so this block never fires for an array property. It is the block that sets the inner `BigIntType.mode` from `prop.runtimeType`. In the same way, `DecimalType` without an explicit mode decides number vs string from `this.prop?.runtimeType` (`DecimalType.ts:15`), and `prop.runtimeType` now comes from the `ArrayType` instead of the element type. So `@Property({ type: BigIntType, array: true }) ids!: string[]` or `{ type: DecimalType, array: true }` with a `number[]` declaration can hydrate elements in the wrong JS type. This is plausible but not shown: the tests always pass an explicit mode.
  Fix: before wrapping, resolve the element runtime type onto the inner type (set `innerType.mode` for bigint/decimal from the declared element type). Add a test without an explicit mode.
- **[Warning]** `packages/core/src/metadata/MetadataDiscovery.ts:2226`: elements are passed to `marshallArray`, which stringifies them with `'' + v` on Postgres (`BasePostgreSqlPlatform.ts:288`). Inner types whose `convertToDatabaseValue` returns a non-string object, such as date/time types that return `Date`, would be written as `Date.prototype.toString()` output, e.g. `Sat Dec 26 2026 … GMT+0100 (…)`, inside a `timestamptz[]` literal. That is likely to fail or lose precision. Plausible, not tested.
  Fix: normalize each element with `platform.processDateProperty`, or ISO-serialize it in the `toDbValue` callback, and add a date-array test, or reject unsupported inner types at discovery time.
- **[Nit]** `packages/core/src/metadata/types.ts:233`: the doc comment promises `innerType[]` column inference without saying that non-Postgres platforms fall back to a text column with comma-separated serialization. Document that fallback.

VERDICT: REQUEST CHANGES
