# fix(form-extension): refuse add-data-source when the base form has a DataSourceQuery

*Upstream pull request #1448 (filed 2026-12-14, **merged 2026-12-15**, `3b6e7efc`) for dynamics365ninja/d365fo-mcp-server, from branch `fix/form-ext-datasource-query` = one commit, `51f67eae` on upstream `main` `fbd32003`. It was on `d365dev` as `72173901` (tag `v1.27.1-d365dev.3`); the pick was dropped on 2026-12-16 when `d365dev` was rebuilt on upstream `main` `b82c1024`, which contains the merge. Released in upstream v1.28.0 (2026-12-17). `feat/form-ext-remove-data-source` (form-ext-remove-data-source.md) builds on it and is on hold: remove-data-source is to be built for all object types at once. The text below is the PR description as filed; its test counts are for the PR branch.*

## The bug

`d365fo_file(action="modify", objectType="form-extension", operation="add-data-source")` writes an
`<AxFormDataSource>` into the extension and reports success, whatever the base form is. On a base form
whose data sources come from an AOT query (`<DataSourceQuery>` in its AxForm XML, as on every list page,
e.g. `EcoResProductListPage`, `EcoResProductPerCompanyListPage`), the build passes and the form fails
when it opens:

> The required QueryBuildDataSource was not found in the associated query of FormDataSource '<name>'.
> The QueryBuildDataSource must have the same name and table id as the FormDataSource.

The data source belongs in a query extension (`AxQuerySimpleExtension` > `DataSources` >
`AxQueryExtensionEmbeddedDataSource` with `Parent` = the query data source to join to). The tool cannot
remove a form data source, so the user had to clean up in Visual Studio.

Repro: modify form-extension `EcoResProductListPage.<Suffix>`, add-data-source
`{dataSourceName:"InventTable", dataSourceTable:"InventTable", joinSource:"EcoResProduct", linkType:"ExistJoin"}`
→ ✅, form broken.

## What Microsoft does

Census of the 10.0.2645 packages:

| Observation | Count |
|---|---|
| forms (`AxForm`) / with a non-empty `<DataSourceQuery>` | 9,458 / 602 |
| form extensions / adding at least one `AxFormDataSource` | 1,093 / 226 |
| form extensions of a query-backed form | 74 |
| … of those with an `AxFormDataSource`, a data source modification or reference | **0** |

The pattern instead (PaymentPredictor, `CustOpenInvoicesListPage`): the query extension
`CustOpenInvoicesListPage.PayPredExtension` adds `PayPredPredictionResultView` under `Parent=CustTransOpen`
(OuterJoin, two relations); the form extension of the same name has an empty `<DataSources />`, and its
controls set `<DataSource>PayPredPredictionResultView</DataSource>`.

## Change

New `write/formDataSourceQueryGate.ts`, called from the `d365fo_file` dispatcher:

| Call | Behaviour |
|---|---|
| modify, `add-data-source` on a `form-extension` whose base form has a `DataSourceQuery` | refused (`isError`): names the query, says the data source belongs in a query extension `<Query>.<Suffix>` (`AxQuerySimpleExtension`) under `Parent` = the matching query data source (`joinSource`, since the form's data sources carry the query's names) with `JoinMode`, relations and `Enabled` set there, that the extension's controls bind to it by name, and that form code can change its links or enable/disable it at runtime. Checked before the missing-extension auto-create, the backup and the `.rnrproj` entry: no file, backup or project change |
| the same in `operations[]` of a `modify` or a `create` | the whole call is refused before anything runs (`operations[i]: …`), so neither the entries ahead of it (a batch stops at a failure, but keeps what ran unless `atomic`) nor a new extension stay behind |
| base form without `DataSourceQuery`, or an empty one | unchanged |
| base form cannot be read | written as before, with a warning that the check did not run |
| `form` (not an extension) | unchanged: a form's own data sources are edited there |

The base form is resolved as `add-control` resolves it: `baseFormName`, else the extension name before
the dot. Its XML is read like other base objects (`findBaseFormXml`: symbol index, configured model,
stored index XML) and, failing that, from any package folder (`findAotFilesInAllPackages`, as the
reference-group and query-extension code does), so a Microsoft list page is found without a symbol index
too. `baseFormName` is now listed as an optional parameter of `add-data-source` (it was reported as
ignored there), and the op-spec note describes the refusal.

The check sits in the dispatcher rather than in `modifyD365File.ts`: that file is at its line cap
(`tests/utils/layering.test.ts`), and the dispatcher is the one place that sees a single modify, an
`operations[]` batch and a create's `operations[]` before any of them writes.

No bridge change.

## Tests

- `tests/tools/addDataSourceQueryBackedForm.test.ts` (10), through `d365foFileTool` with the real modify
  path: refused on `EcoResProductListPage` with no bridge call, no write, no backup copy and the extension
  bytes unchanged; base form from `baseFormName`; base form found in another package folder when the
  index has none; still written on `EcoResProductDetailsExtended` and on
  `EcoResProductVariants` (empty `DataSourceQuery`); written with the warning when the base form is not
  found; a plain `form` is not checked; `formDataSourceQuery` reads the element and ignores X++ in CDATA.
- `tests/tools/addDataSourceQueryBackedFormBatch.test.ts` (8): create with `operations[]` refused before
  the create; modify batch refused before its first entry (`params` wrapper, entry-level `objectName`
  override); single modify refused before the modify (so no auto-create); unreadable base form warns;
  other object types unchecked.

`npm run build`, `typecheck`, `lint` (no new findings) and `test:run` pass (676 files, 9,206 tests),
except `tests/packaging/publishedFiles.test.ts`, which fails the same way on `main` on this machine.

- [x] Tested on a dev VM (bridge, no local symbol index): modify add-data-source on
  `EcoResProductListPage.<Suffix>` refused, with no extension file, backup or `.rnrproj` change; create
  `EcoResProductPerCompanyListPage.<Suffix>` with an add-data-source in `operations[]` refused, nothing
  created; add-data-source on `EcoResProductDetailsExtended.<Suffix>` written through the bridge, build
  with 0 errors / 0 warnings; extension restored byte for byte afterwards. (A first run found the gap
  above: without an index the base form was not found, the data source was written with the warning.)

🤖 Generated with [Claude Code](https://claude.com/claude-code)
