# Principles of EDITORS.GroupBuddy

Each principle points at the code that keeps it.

## Use the IFC word only where IFC allows it

Else the group is an `IfcGroup`.

Kept at `js/groupIfc.js:9`.

## A broken tree becomes roots

A cycle or a missing parent does not stop the writer.

Kept at `js/groupIfc.js:56`.

## Read other tools too

Without `APK_Group` the reader takes the tree from relationships.

Kept at `js/groupIfc.js:27`.

## Same block, same bytes

Every GlobalId is a uuid5 under the block id.

Kept at `js/groupIfc.js:6`.

## Both files or neither

Standalone save writes the pair.

Kept at `js/groupHost.js:32`.
