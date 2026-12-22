# feat(table): included columns on indexes, changed in place by `add-index`

*Upstream pull request [#1419](https://github.com/dynamics365ninja/d365fo-mcp-server/pull/1419) for dynamics365ninja/d365fo-mcp-server, filed 2026-12-11 from branch `feature/index-included-columns` = one commit, `9327fae8` on upstream `main` `fbd32003`; **merged 2026-12-15** (`3e51903e`). On `d365dev` since 2026-12-11 as `f96941b3`; for this, `d365dev` was rebuilt on unreleased upstream `main` `fbd32003` (exception to the release-tag sync rule, as for #1414). The pick was dropped on 2026-12-16 when `d365dev` was rebuilt on upstream `main` `b82c1024`, which contains the merge. Released in upstream v1.28.0 (2026-12-17). The text below is the PR description as filed; its test counts are for the PR branch.*

## The gap

An index field can be an included (covering) column: `<IncludedColumn>Yes</IncludedColumn>` on the
`<AxTableIndexField>`, which SQL Server stores in the index leaf (`INCLUDE (...)`) without keying
on it. `d365fo_file` could not write it:

- `add-index`'s `indexFields` took `{fieldName, direction?}` only; the handler reduced them to names.
- The C# bridge's `AddIndex(tableName, indexName, fields: List<string>, allowDuplicates, alternateKey)`
  has no flag, and the direct-XML fallback wrote `<DataField>` only.
- An existing index could only be changed by `remove-index` + `add-index`. `remove-index` clears the
  table's `PrimaryIndex` / `ClusteredIndex` / `ReplacementKey` when they name the index, and the
  re-added index lands at the end of `<Indexes>`. Covering columns are usually added to exactly
  those hot indexes, so that route breaks references and makes a noisy diff.

The knowledge base also told agents not to: the `bp-rules` topic said *"IncludedColumns on an
index has ZERO occurrences in the 18,377 shipped tables"*. That census looked for an element that
does not exist. In the 10.0.2645 packages, `IncludedColumn=Yes` is set on **1,912 fields in 971
indexes of 643 tables** (of 18,414 AxTable files).

Shipped shape (ApplicationSuite, `AccountingSourceExplorerSubledgerIDTmp`, index `SubledgerJournalEntry`):

```xml
<AxTableIndexField>
    <DataField>SubledgerJournalAccountEntryRecId</DataField>
    <IncludedColumn>Yes</IncludedColumn>
</AxTableIndexField>
```

What the 971 shipped indexes show, and what the change follows:

| Observation | Count | Used for |
|---|---|---|
| index with only included columns | 0 | refused |
| index that is the table's `ClusteredIndex` | 0 | refused (SQL Server rejects INCLUDE on a clustered index) |
| index that is the table's `PrimaryIndex` | 0 | allowed (nothing forbids it on a non-clustered PK) |
| `ReplacementKey` / `AlternateKey` / unique | 66 / 137 / 253 | allowed |
| a key field after an included one | 16 | allowed to read; the writer puts key fields first |
| per-field elements | `DataField`, `IncludedColumn`, `Optional` (9) | an existing field keeps its element, only the flag changes |

## Change

`indexFields[].includedColumn` (`true` / `false`, or `"Yes"` / `"No"`):

| Case | Behaviour |
|---|---|
| `add-index`, new index | added as before (bridge, or XML fallback for a same-session table), then the flags are stamped into the XML; key fields first, then included columns |
| `add-index`, existing index, same key fields in the same order, other included set | **rewritten in place**: only its `<Fields>` change (included columns added / removed). Other index properties (`ConfigurationKey`, `AllowPageLocks`, …), per-field elements, its position and the table's references stay. Tags given in the same call are applied as usual |
| `add-index`, existing index, other key fields | skipped by name, as before |
| `add-index` without any `includedColumn` | unchanged: compares and writes the field list as before, existing included columns untouched (so tag-only retag keeps working) |
| only included columns; a field listed twice; included columns on the `ClusteredIndex` (table or extension property modification) | refused, nothing written |
| `create` table, `properties.indexes[].fields[]` as `{fieldName, includedColumn}` | template writer emits it; on the bridge path it is stamped afterwards (next to the existing valid-time-state stamp) |

Readers: `get_object_info` on a table (bridge) now lists included columns apart from the key fields:
`- **CustIdx**: [CustAccount] included: [Amount]`. Before, they looked like key fields.

Op-specs: `indexFields` type and description, the `add-index` note (in-place rule) and the
`create` table spec mention the flag. The `add-index` Zod item schema moved to
`ops/table/indexes.ts` to stay under the `modifyD365File.ts` line cap.

Knowledge: the `bp-rules` line now gives the census and how to write it.

### Fixed on the way: `generate_object(mode="find-methods")` through the bridge

The bridge serialises index fields as `IndexFieldModel` (`{dataField, includedColumn}`), while
`BridgeIndexInfo.fields` was typed `string[]`. `generateFindMethods` passed the objects to
`resolveKeyFields`, which threw `fieldName.toLowerCase is not a function` whenever `keyFields` was
not given. The type now says what the bridge sends; find-methods keys on the key fields and leaves
included columns out of `find()` / `exists()`.

No bridge change: the flag is written to the XML by the server, like ValidTimeStateKey.

## Tests

- `tests/utils/tableIndexFieldsXml.test.ts` (14): read / find / clustered detection (table and
  extension property modification); in-place add byte-for-byte; removal keeping `<Optional>` and
  other index properties; key-first ordering; no-op detection; refusals; `existingIndexMatch`
  same / included-differs / different / no-flags legacy; `indexFieldSpecs`; create template.
- `tests/tools/addIndexIncludedColumns.test.ts` (7), through `modifyD365FileTool`: in-place add
  keeps `ReplacementKey` and index order; in-place removal keeps `ConfigurationKey`; new index via
  the XML fallback with key-first order; clustered and included-only refusals write nothing;
  other key fields still skipped; no-flag retag unchanged.
- `tests/tools/generateFindMethods.test.ts` (+1): bridge-shaped index fields; fails without the fix
  with the TypeError above.
- `tests/tools/tableInfoCompact.test.ts` (+1): reader output.
- Op-spec expectation and snapshot updated.

`npm run build`, `typecheck`, `lint` (no new findings) and `test:run` pass, except
`tests/packaging/publishedFiles.test.ts`, which fails the same way on `main` on this machine
(`npm pack --json` output not parseable).

- [x] Tested on a dev VM: add-index with included columns on a new index and in place on an
  existing one, build, DB sync.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
