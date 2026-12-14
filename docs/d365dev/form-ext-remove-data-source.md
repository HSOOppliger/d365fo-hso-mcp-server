# feat(form-extension): remove-data-source takes an added data source back out

*ON HOLD (2026-12-14): remove-data-source is to be built for all object types holding data sources at once (form, query, view, data entity and their extensions); this form-extension-only version stays as a local branch, not pushed.*

*Upstream pull request (not filed yet) for dynamics365ninja/d365fo-mcp-server, from branch `feat/form-ext-remove-data-source` = `fix/form-ext-datasource-query` (`51f67eae`, its own PR, see form-ext-datasource-query.md) + one commit, `028f61ea`, on upstream `main` `fbd32003`. Review the last commit only until the first PR is merged. The text below is the PR description to file; its test counts are for the PR branch.*

Builds on #1448 — please review only the last commit, `feat(form-extension): remove-data-source …`.

## The gap

`add-data-source` on a form extension has no undo. A wrong table, name or join source, and in
particular a data source written on an extension of a query-backed form (which #1448 now refuses,
but which earlier versions wrote and reported as success), could only be removed in Visual Studio.

## What the files look like

The 226 Microsoft form extensions in the 10.0.2645 packages that add data sources add 405 of them, each an
`<AxFormDataSource xmlns="">` in the root `<DataSources>` (an extension without one writes
`<DataSources />`). Elements elsewhere in the same file whose text is the name of an added data source:

| Parent / element | Count | |
|---|---|---|
| `AxFormControl` / `DataSource`, `FormControl` / `DataSource` | 2,717 / 236 | reference |
| `AxFormDataSource` / `JoinSource` | 54 | reference |
| `AxFormControlExtensionProperty` / `Value` | 11 | reference |
| `AxFormReferencedDataSource` / `JoinSource` | 2 | reference |
| `AxFormControl` / `DataRelationPath` | 1 | reference |
| `AxFormControl` / `Name`, `MenuItemName`, `DataGroup`, `DataField`; `FormControl` / `Name`, `MenuItemName`, `ReferenceField`; `AxFormDataSourceField` / `DataField` | 23 | a control or field that shares the name |

`AxFormExtensionDataSourceReference` / `Parent` names the data source a referenced one hangs off (none
names an added one in the packages; it counts as a reference too).

## Change

`d365fo_file(action="modify", objectType="form-extension", operation="remove-data-source", dataSourceName)`:

| Case | Behaviour |
|---|---|
| a data source the extension added, nothing else names it | removed by splicing the file (its lines only, every other byte stays); the last one leaves `<DataSources />`. The reply says X++ that uses it (`formDataSourceStr`, `<name>_ds`, an extension class) is not checked: build |
| still named by a control's `DataSource`, a `JoinSource`, a reference's `Parent`, a control extension property's `Value` or a `DataRelationPath` | refused, nothing written; the refusal lists each one with its control or data source |
| a data source of the base form | refused: an extension cannot remove it (base form from `baseFormName` or the extension name, read as the add-data-source check of #1448 reads it) |
| a name the extension does not add | refused, listing what it does add |
| another objectType | refused |

The name matches case-insensitively, like add-data-source's "already exists" check.

A direct-XML operation in the registry: `write/ops/formDataSource/` (`remove.ts`, `specs.ts`, `index.ts`)
and the transform in `tools/xml/formExtensionDataSourceXml.ts`, reusing the depth-matched span helpers of
`menuExtensionXml.ts`. Registered in `BRIDGE_MODIFY_OPS` (form-extension is already a bridge type), the
two operation enums, `D365FO_FILE_OP_SPECS` (after `add-data-source`) and `docs/MCP_TOOLS.md` (52
operations). The add-data-source refusal of #1448 now points to it. `modifyD365File.ts` gains only
the enum entry, on an existing line.

#1427 (form control operations into the registry) adds `ops/form/`; this uses a separate folder, so a
rebase after it touches only the two lines of `ops/registry.ts`.

No bridge change.

## Tests

- `tests/tools/formExtensionDataSourceXml.test.ts` (12): only / first / last data source removed
  byte-for-byte; case-insensitive match; refused for a control's `DataSource`, a `JoinSource`, a
  data source reference (`Parent` and the referenced data source's `JoinSource`) and a control extension
  property, each with its owner; a control or field that only shares the name does not count; not-found
  lists the added ones; an AxForm is declined; `formDataSourceNames`.
- `tests/tools/removeDataSource.test.ts` (5), through `d365foFileTool` with the real modify path:
  removed and written; refused while bound (nothing written); base form data source; unknown name;
  other object type.
- `tests/tools/modifyOperationRegistry.test.ts` (registry list, snapshot: operation order and index),
  `tests/tools/d365foFileOpSpecs.test.ts` (52 operations).

`npm run build`, `typecheck`, `lint` (no new findings) and `test:run` pass (678 files, 9,225 tests),
except `tests/packaging/publishedFiles.test.ts`, which fails the same way on `main` on this machine.

- [ ] Tested on a dev VM: add-data-source and a bound control on a form extension; remove-data-source
  refused while bound; remove-control, then remove-data-source; build.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
