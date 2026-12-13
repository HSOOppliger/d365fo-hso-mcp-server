# feat(query): create and fill query extensions (joined data source, field, range)

*Upstream pull request for dynamics365ninja/d365fo-mcp-server, not filed yet. Branch `feature/query-extensions` = one commit, `e9f2faea` on upstream `main` `fbd32003`. On `d365dev` as `bd04ccb9`. The pick is dropped when `d365dev` is rebased onto the upstream release that contains the merged PR. VM test: runs 1 and 2 each found one bug (fixups `ae49e999` and `49772e38`, picked as `d448a94f` and `6cf8e0ed`; squashed into the feature commit before filing), run 3 pending.*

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
| all three | the base query is read (`findBaseObjectXml`) and every data source name checked against it and the extension; fields checked against the index (`indexedTableHasField`). An unreadable base query: names are not checked and the reply says so; a default `joinSource` is then refused. `DerivedTable` is not written. The file is spliced, every other byte stays |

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

- [ ] Tested on a dev VM: create a query extension of a standard query, add a joined data source, a field and a
  range, build. First run (empty index): create, the join, both fields, both ranges (one without a value) and
  the idempotent repeat were written as Visual Studio writes them. But the base query was not found, so an
  unknown data source name was written with only a warning. Fixed: the base query is read from any package
  folder, and the operations refuse when it is found nowhere. Second run: `NoSuchDs` and the cross join were
  refused, but an unknown field was written, because the index listed no columns of the table. Fixed: such a
  field is checked against the table's XML and its extensions (`indexedTableFieldStatus` tells "not listed"
  from "cannot judge"; `indexedTableHasField` answers as before). Third run pending.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
