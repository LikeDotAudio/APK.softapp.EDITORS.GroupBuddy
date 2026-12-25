# Architecture of EDITORS.GroupBuddy

Plain ES modules and one HTML page. No build step. No server of its own.

## Flow

```text
index.html
  vendor scripts: APKContracts, APKBus (from the portal), APKSoftapp, APKTable
  js/groupApp.js  (the page)
    -> js/groupModel.js  (model)
    -> js/groupHost.js  (CAD link)
    -> js/groupIfc.js  (IFC twin)
  parent window (CAD)  <-- cad.like.audio/host@1: group_containment -->  this page
```

## Modules

| File | Lines | First line of its own description |
|---|---:|---|
| `js/groupApp.js` | 240 | No header comment |
| `js/groupHost.js` | 55 | The containment block in and out of the CAD over cad.like.audio/host@1, |
| `js/groupIfc.js` | 294 | groupIfc.js — THE CONTAINMENT BLOCK'S .IFC TWIN (ROAD-3583). Save Model writes the native block |
| `js/groupModel.js` | 63 | No header comment |

## State and tests

The page holds the model in memory. It writes nothing to `localStorage`. Tests run under Node with `npm test`; they drive the model, the IFC writer and the host link without a browser.
