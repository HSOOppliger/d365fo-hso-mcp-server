# feat(table): set a table field's GroupPrompt with `fieldGroupPrompt`

*Upstream pull request [#1414](https://github.com/dynamics365ninja/d365fo-mcp-server/pull/1414) for dynamics365ninja/d365fo-mcp-server, filed 2026-12-08 from branch `feature/table-field-groupprompt` = one commit, `7058b605` on upstream `main` `53d16d08`. On `d365dev` since 2026-12-08 as `082b7984`, tag `v1.27.1-d365dev.1`; for this, `d365dev` was rebuilt on unreleased upstream `main` `53d16d08` (exception to the release-tag sync rule), because the change uses the table operation registry (#1401), which v1.27.1 does not have. The pick is dropped when `d365dev` is rebased onto the upstream release that contains the merged PR. The text below is the PR description as filed; its test counts are for the PR branch.*

## The gap

GroupPrompt is the caption a table field shows when it is displayed through a field group;
outside a field group the field's Label is used. `d365fo_file` had no parameter for it:

- `add-field` / `modify-field` op-specs list `fieldLabel` and `fieldHelpText`, nothing for GroupPrompt.
- `fieldGroupPrompt` in a call is answered with
  `⚠️ fieldGroupPrompt: IGNORED (not a recognised d365fo_file parameter)` and nothing is written.
- The C# bridge's `AddField` takes no GroupPrompt and `ModifyField`'s `SetTableFieldProperty`
  knows label/helpText/mandatory/allowEdit/edt/stringSize/enumType only.

So the element had to be added to the XML by hand.

## Change

New optional parameter `fieldGroupPrompt` (label id `@File:Id`, or raw text that becomes a
label exactly like `fieldLabel`):

| Operation | Object types | Behaviour |
|---|---|---|
| `add-field` | table, table-extension (fields it adds) | written after the bridge added the field; not on a skip (field already exists → note pointing at modify-field) |
| `modify-field` | table, table-extension (own fields) | XML-only property like AllowEdit / IgnoreEDTRelation: works with and without the bridge; replaces an existing value in place; `""` removes the element |
| `create` | table (`fields[].groupPrompt`), table-extension (`fields[].groupPrompt`) | template writer emits it in place; on the bridge path it is patched in afterwards (table: the existing reconcile; table-extension: new post-patch) |
| `add-field-modification`, `modify-field` on a base-table field of an extension | — | refused, nothing written (see below) |
| any other object type (view, data entity, …) | — | refused, nothing written |

`<GroupPrompt>` goes in the canonical element order (`FIELD_ELEMENT_ORDER`, already listed
there): after ExtendedDataType / GeneralDataProtectionRegulation / FeatureClass, before
HelpText, IgnoreEDTRelation and Label. Checked against Microsoft's shipped metadata: 185 AxTable
files across all packages, 8,621 fields, 335 with a GroupPrompt — no field deviates from that order.

No bridge change: the property is written to the XML by the server, the same way AllowEdit and
IgnoreEDTRelation already are, so the bridge path and the no-bridge path produce the same XML
(the create test builds both and compares them byte for byte).

### Base-table fields from a table extension

Not supported, and refused with a message. Microsoft's docs ("Modify existing fields in a table
through extension") list Label, HelpText, CountryRegionCodes and ExtendedDataType as the field
properties an extension can change. Of 1,004 shipped table extensions, 3 carry
`<FieldModifications>` (Label, CountryRegionCodes, and one empty entry); none overrides GroupPrompt.
Visual Studio agrees: on a base-table field inside a table extension, GroupPrompt is not editable
in the property sheet.

## Tests

`tests/tools/tableFieldGroupPrompt.test.ts` (27): insert / replace / remove / remove-absent /
self-closing / escaping; order on an enum field with AllowEdit, HelpText, IgnoreEDTRelation, Label
and EnumType; two-space indent; create template vs bridge+patch equality; table-extension
template; create→modify translation; add-field on table and table-extension (bridge mocked to
write the field), enum path, skip, view refusal; modify-field add/replace/remove without bridge,
with fieldLabel (bridge gets the label only), base-field refusal, data-entity refusal;
add-field-modification refusal; op-spec contract. Op-spec snapshot updated.

- [x] Tested on a dev VM, through the write-only companion: add-field on a table extension with a
  label id and with raw text, modify-field set / replace / remove (`""`), then a build with no
  errors. In Visual Studio's property sheet GroupPrompt is not editable on a base-table field
  inside a table extension, which confirms the refusal.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
