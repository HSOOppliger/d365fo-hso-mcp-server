# feat(query): create and fill query extensions (joined data source, field, range)

*Upstream pull request dynamics365ninja/d365fo-mcp-server#1447, filed 2026-12-14, **merged 2026-12-15** (`22c993b7`). Branch `feature/query-extensions` = one commit, `e402a405` on upstream `main` `fbd32003` (the first commit `e9f2faea` and its two VM-test fixups, squashed; before the squash: `backup/query-extensions-prefixup`). It was on `d365dev` as `bd04ccb9` + `d448a94f` + `6cf8e0ed`; the picks were dropped on 2026-12-16 when `d365dev` was rebuilt on upstream `main` `b82c1024`, which contains the merge. Released in upstream v1.28.0 (2026-12-17).*

## The gap

`d365fo_file` indexes and reads query extensions (`AxQuerySimpleExtension`), but cannot write one:

- `create` has no `query-extension` object type.
- `add-query-field` takes an `AxQuery` only; its op-spec says *"Query extensions (AxQueryExtension) … are not
  covered by this operation"*.
- `add-data-source` covers forms, form extensions and data entities; `add-query-range` data entities only.
- `modify` does not accept `objectType="query-extension"` at all.

The cross-model guard, on the other hand, sends an agent that wants to change a standard query to a
`query-extension` (`EXTENSION_TYPE_OF.query`), which it then cannot create.

## What the files look like

19 `AxQuerySimpleExtension` files in the 10.0.2645 packages, plus 40 that Visual Studio wrote in a partner model:

| Observation | Count |
|---|---|
| root children `Name DataSources Fields OrderByFields PropertyModifications RangeModifications Ranges Relations RootDataSources` | 13 shipped, 40 VS |
| older layout `Name DataSources Fields Ranges` | 6 shipped |
| `OrderByFields`, `PropertyModifications`, `RangeModifications`, `Relations`, `RootDataSources` with content | 0 |
| joined data source: root `AxQueryExtensionEmbeddedDataSource` (`Parent`, `DataSource`) | 52 |
| field on a base data source: root `AxQueryExtensionQueryDataSourceField` (`Parent`, `QueryDataSourceField`) | 165 |
| range on a base data source: root `AxQueryExtensionQueryDataSourceRange` (`Parent`, `QueryDataSourceRange`) | 5 (4 without `Value`) |
| `Parent` naming a data source of the base query / one the same extension adds | 222 / 0 |
| data source nested in an added one (inside its own `DataSources`) | 7 |
| join of the 52 data sources: `UseRelations=Yes` and no relation / relations (34 `Field`+`JoinDataSource`+`RelatedField`, 2 `JoinDataSource`+`JoinRelationName`) / neither (both `ExistsJoin`) | 27 / 23 / 2 |
| `DerivedTable` on a field or range, equal to the parent data source's table | 59 of 59 |
| relation names `Relation<extension suffix><n>[Copy<n>]` (`RelationPayPredExtension1`) | 38 of 42 |
| BOM / CRLF / final newline | 0 / 59 / 0 |

Shipped shape (`CustOpenInvoicesListPage.PayPredExtension`, PaymentPredictor):

```xml
<AxQuerySimpleExtension xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
	<Name>CustOpenInvoicesListPage.PayPredExtension</Name>
	<DataSources>
		<AxQueryExtensionEmbeddedDataSource>
			<Parent>CustTransOpen</Parent>
			<DataSource>
				<Name>PayPredPredictionResultView</Name>
				<DynamicFields>Yes</DynamicFields>
				<Table>PayPredPredictionResultView</Table>
				<DataSources />
				<DerivedDataSources />
				<Fields />
				<Ranges />
				<JoinMode>OuterJoin</JoinMode>
				<Relations>
					<AxQuerySimpleDataSourceRelation>
						<Name>RelationPayPredExtension1Copy1</Name>
						<Field>RecId</Field>
						<JoinDataSource>CustTransOpen</JoinDataSource>
						<RelatedField>SourceRecId</RelatedField>
					</AxQuerySimpleDataSourceRelation>
					…
```

## Change

| Call | Behaviour |
|---|---|
| `create`, `objectType="query-extension"`, `objectName="<BaseQuery>.<Suffix>"` (or the bare base name, named like the other dot-notation extensions) | the empty extension in the nine-element layout, in `AxQuerySimpleExtension`; project folder "Simple Query Extensions" (the name VS gives it) |
| `add-data-source` | joins `dataSourceName` / `dataSourceTable` to `joinSource`: a data source of the base query (default: its only root; several roots → refused, pass `joinSource`) as a root wrapper, or one the extension adds, nested in its `DataSources`. Join: exactly one of `joinField` + `relatedField`, `relationName` (`JoinRelationName`), new `useRelations=true`; none → refused (cross join; the two `ExistsJoin` data sources above without any join are not reproduced). `linkType` = join mode, InnerJoin left out. `DynamicFields=Yes` unless new `dynamicFields=false`. Relation `Relation<Suffix><n>`, first free n. `insertIfEmpty` / `dataSourceReadOnly` refused |
| `add-query-field` | base data source → root `AxQueryExtensionQueryDataSourceField` with `Parent`; added data source → its own `Fields`. Skipped when the data source has `DynamicFields=Yes` or already selects the field (base or extension); refused when the entry name is taken by another field. `dataSources[]` all-or-nothing as on `AxQuery`; `tags` refused |
| `add-query-range` | base data source → root `AxQueryExtensionQueryDataSourceRange` with `Parent`; added data source → its own `Ranges`. `rangeValue` optional (none = open range, as 4 of the 5 files). Same name on the base data source refused, in the extension skipped |
| all three | the base query is read (`findBaseObjectXml`, else any package folder, as `referenceGroupControl.ts` does for tables) and every data source name checked against it and the extension; a base query found nowhere refuses, since a wrong `Parent` only fails at build. Fields are checked against the index; where it lists no columns of the table (no index, or not built yet), against the table's or view's XML and its extensions (new `ops/query/tableFields.ts`; new `indexedTableFieldStatus` tells "not listed" from "cannot judge", `indexedTableHasField` answers as before). `DerivedTable` is not written. The file is spliced, every other byte stays |

Routing: the switch in `modifyD365File.ts` has arms of these three names for other object types, and
`MODIFY_OPERATIONS` is keyed by name. New in `ops/registry.ts`: `TYPED_MODIFY_OPERATIONS`
(objectType → operation → module) and `typedModifyOperation()`. The dispatcher asks it first (one line;
`modifyD365File.ts` stays at 4,108 lines) and runs the module from the default arm. The operations live in
`ops/query/extension.ts`, the XML in `tools/xml/queryExtensionXml.ts` (reusing the depth-matched span helpers
of `menuExtensionXml.ts`). `XML_ONLY_MODIFY_PAIRS` admits the three pairs.

Also registered: `aotFolders.ts`, `DOT_NOTATION_EXTENSION_TYPES`, the template generator, `generate`'s and
`verify_d365fo_project`'s type lists, the published `objectType` enum (40 types; `docs/MCP_TOOLS.md`),
the op-specs (notes for the three operations, `create` properties for `query-extension`, `useRelations`,
`dynamicFields`) and their zod members.

No bridge change. #1427 (form operations into the registry) also edits `ops/registry.ts`; the additions here
are a separate export, so a rebase after it is mechanical.

## Tests

- `tests/tools/queryExtensionXml.test.ts` (16): template; base-query reader past X++ that looks like markup;
  data source by fields (whole block, rest unchanged), by `UseRelations`, by relation name, relation numbering,
  nested under an added one, idempotent; refusals (no / two / half join, unknown parent with the list, base name
  taken, unknown field, several roots, unreadable base, not an extension); fields and ranges on base and added
  data sources, skips, alias and name clashes, value escaping, the older four-collection layout.
- `tests/tools/file-ops.test.ts` (+7), through the real tools: `create` writes the template into
  `AxQuerySimpleExtension` under the dot-notation name; `add-data-source` (base root found through the index,
  no bridge call), `add-query-field`, `add-query-range`; refusals write nothing; a base query the index does
  not know is read from a package folder and checked against; a base query found nowhere refuses all three;
  with no columns in the index, fields are checked against the table XML and a table extension (system
  fields pass, a field group's entries do not count).
- `tests/bridge/canBridgeModify.test.ts` (+1), `tests/tools/modifyOperationRegistry.test.ts` (+1, snapshot: the
  objectType list).

`npm run build`, `typecheck`, `lint` (no new findings) and `test:run` pass (675 files, 9,213 tests), except
`tests/packaging/publishedFiles.test.ts`, which fails the same way on `main` on this machine.

- [x] Tested on a dev VM with an empty index: `create` of `CustTable.<Suffix>`; `add-data-source` joining
  `CustGroup` to `CustTable` (OuterJoin, field pair, `dynamicFields=false`); two fields on it; a range on
  `CustTable` with a value and one on the new data source without; a repeated field (skipped); refusals for
  an unknown data source, a missing join and an unknown field, each writing nothing; build. The two earlier
  runs found the base query and an unknown field going unchecked without an index; both are fixed above.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
