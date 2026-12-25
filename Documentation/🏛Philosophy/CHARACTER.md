# Character of EDITORS.GroupBuddy

The quotes are lines from this repository.

## Voice

### The order of space is strict

> (the nearest spatial ancestor decides; a group in between is looked through; inside a rack, nothing
>
> `js/groupIfc.js:17`

### The errors tell you what to open

> fix: ['Open a Group Buddy containment block (.json, blockType group_containment) or an .ifc with sites, buildings, spaces, assemblies or groups.'],
>
> `js/groupApp.js:83`

### It names what it could not find

> if (!nodes.length) throw new TypeError('no groups in this IFC: it has no IfcSite, IfcBuilding, IfcSpace, IfcElementAssembly or IfcGroup');
>
> `js/groupIfc.js:244`

## Odd choices and why

- A building gets one storey of its own, because IFC wants rooms to be parts of a storey.
- A group can sit between two spatial levels; the writer looks through it.

## Scars shared with the family

- The editor uses the one softapp client. It replaced a private block bridge in each editor (see the header of `vendor/apk-softapp/apk-softapp.js`).
- The client shows a problem as a card with a code, a cause, steps and Retry (`showProblem`).
