# Contracts kept by EDITORS.GroupBuddy

Line numbers are from the tree at the time of writing.

## The CAD block bridge: `cad.like.audio/host@1`

The schema is in EDITORS.CAD.Like.audio `contract/host@1/`. The client is the vendored `vendor/apk-softapp/apk-softapp.js`. It posts to `location.origin` only, and takes messages from `window.parent` only.

| Item | Value | Kept at |
|---|---|---|
| Block type | `group_containment` | `js/groupHost.js:9` |
| Host link | `connectHost` | `js/groupHost.js:17` |
| Block fields | block type `group_containment`: `id`, `name`, `nextId`, `groups[{id,name,type,parentId,color,style,padding}]` | `js/groupModel.js` |
| Editor sends | `editorReady`, `blockChanged`, `blockSave`, `editorClose` | `vendor/apk-softapp/apk-softapp.js:277` |
| Editor receives | `load`, `request` | `vendor/apk-softapp/apk-softapp.js:257` |

## App declaration (`describe`)

Declared with `APKSoftapp.describe()` at `js/groupApp.js:48`. The `?` button (F1) shows these lists in the page.

### Inputs

| Name | From | Line |
|---|---|---|
| Containment block | the CAD block this editor was opened on (host@1 load) | 52 |
| Block file | Open Block: the .json or its .ifc twin (IFC4X3_ADD2) | 53 |

### Outputs

| Name | To | Line |
|---|---|---|
| Containment block | the CAD drawing on Save & Return; standalone, Save Model: group_<name>.json and its .ifc twin | 56 |
| Live edits | the CAD after every change (blockChanged) | 57 |

### Controls

| Name | How | Line |
|---|---|---|
| + Add Spatial Boundary | adds a NEW-ZONE zone at the root | 60 |
| Table cells | edit name, classification, parent enclosure, tint, line style, padding; the row × deletes it | 61 |
| Containment Name | the block name and the download file name | 62 |
| Save & Return / ✕ | save into the CAD (standalone: the .json and its .ifc) / close the editor | 63 |

Problem codes from `contracts/problems/problems.json`: `bad_json`, `bad_input`, `file_unreadable`, `not_in_cad`, `save_failed`.

## Files

- `group_<name>.json`: the containment block.
- `group_<name>.ifc`: sites, buildings, storeys, spaces, assemblies and groups, with `APK_Group`.

The IFC code is `js/groupIfc.js`. It follows ISO 16739-1:2024 (IFC4X3_ADD2) as ISO 10303-21 text.

## Bus

None. This editor reads nothing from the bus.

## Shared web files (vendored)

| File | What it gives |
|---|---|
| `vendor/apk-contracts/` | `window.APKContracts`: topic builders, presence rule, problem catalogue, design tokens |
| `vendor/apk-softapp/apk-softapp.js` | `window.APKSoftapp`: host bridge, `describe`, problem cards, `saveModel`, `openModel`, `discovered` |
| `vendor/apk-table/` | `window.APKTable`: every table on the page |
| `/FrontEnd/shared/apk-bus.js` | `window.APKBus`, from the portal, not vendored |

The copies are generated. Do not edit them here. The source is `shared/` in the APK.audio monorepo.

## Exported functions and classes

| Name | Kind | Kept at | What the source says |
|---|---|---|---|
| `GroupApp` | class | `js/groupApp.js:13` |  |
| `EDITOR` | const | `js/groupHost.js:8` |  |
| `BLOCK_TYPE` | const | `js/groupHost.js:9` |  |
| `saveMeta(model)` | function | `js/groupHost.js:11` |  |
| `connectGroupHost(S, model, { onLoaded, notice } = {})` | function | `js/groupHost.js:16` | One host@1 link for one GroupHierarchyModel. |
| `saveGroupModel(S, host, model, { onRetry } = {})` | function | `js/groupHost.js:35` | Save: inside the CAD, the block back to the drawing (host.save); |
| `parentChoices(model, id)` | function | `js/groupHost.js:45` | The parent choices for one group: none (root) or any group that is not it and not inside it. |
| `GROUP_IFC_SCHEMA` | const | `js/groupIfc.js:31` |  |
| `kindOf(type)` | function | `js/groupIfc.js:41` | The IFC word a classification is when IFC's spatial order allows it: site / building / space / rack / group. |
| `resolveGroups(groups)` | function | `js/groupIfc.js:58` | Each group's IFC role: {g, kind, parent, spatialParent, productParent}. |
| `groupsToIfc(block, { name } = {})` | function | `js/groupIfc.js:104` | The containment block (toBlock) as IFC4X3_ADD2 STEP text. |
| `schemaOf(text)` | function | `js/groupIfc.js:225` | The schema an .ifc text declares (FILE_SCHEMA), '' when none. |
| `groupsFromIfc(text)` | function | `js/groupIfc.js:236` | An IFC model → the containment block. |
| `GroupHierarchyModel` | class | `js/groupModel.js:4` |  |

## Launcher entry and tests

`display.json` names the launcher entry. `npm test` runs `node --test` (`package.json`).

## Audit additions

| Item | Content | Kept at |
|---|---|---|
| Block | `{type: 'group_containment', id: group_<name in lower case>, name, nextId, groups[]}` | `js/groupModel.js:46` |
| Classifications, line styles | `Campus, Building, Room, Zone, Rack, Bay, Sub-System, Boundary`; `solid, dashed, dotted` | `js/groupApp.js:10` |
| Save meta | `{blockName, filename: group_<name>}` | `js/groupHost.js:11` |
| Open rule | a `.json` without a `groups` list is refused (`bad_input`) | `js/groupApp.js:88` |
| Table id, global | `groupbuddy-groups`; `window.groupApp` | `js/groupApp.js:21`, `js/groupApp.js:238` |
| IFC class by word | Campus or Site: `IfcSite`; Building: `IfcBuilding` + storey; Room or Space: `IfcSpace`; Rack or Bay: `IfcElementAssembly`; other, or a place IFC does not allow: `IfcGroup` | `js/groupIfc.js:41` |
| IFC sets | `APK_GroupContainment {BlockId, NextId}`; `APK_Group {GroupId, ParentId, Classification, Colour, LineStyle, Padding}` | `js/groupIfc.js:133`, `js/groupIfc.js:165` |
| Foreign IFC | without `APK_Group`, every site, building, space, assembly and group is read; the parent comes from the relationships | `js/groupIfc.js:236` |

## Audit coverage

Read in full: `js/groupApp.js`, `js/groupHost.js`, `js/groupModel.js`, `js/groupIfc.js` (long lines cut), `display.json`.
Read in part: `index.html` (ids and script tags).
Not read: `css/theme.css`, `package.json`, `README.md`, `scripts/vendor-ifc.mjs` (same bytes, read in EDITORS.AdapterBuddy), `tests/`, `vendor/`.
