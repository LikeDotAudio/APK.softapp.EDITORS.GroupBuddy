# Group & Spatial Containment Buddy: user manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

This editor puts spaces inside spaces: campus, building, room, rack and zone. The result is a containment block that draws nested boundaries.

## Before you start

- A web browser.
- The repository served over HTTP. The page uses ES modules, so a `file://` address does not work.

## Start the editor

1. In the APK.audio OS, open **Design → Containment & Architecture → Group & Spatial Containment Buddy**.
2. On the portal, open `http://<host>:8080/Softapps/EDITORS/EDITORS.GroupBuddy/`.
3. Alone, serve this folder over HTTP and open `index.html`.

The portal serves the copy that is in its image. Rebuild `WEB.Frontend-Assets` after you change this repository.

Without the portal, the page has no bus. File functions still work.

## Screen

![Group & Spatial Containment Buddy](../%F0%9F%93%B8Shots/group-buddy.png)

*Standalone page with the built-in sample hierarchy.*

- The upper panel draws the nested boxes.
- The lower table lists each group with its parent.
- A parent list never offers the group itself or its children.
- The **?** button at the bottom left (or F1) lists inputs, outputs and controls.

## Operate

### Add and change groups

1. Press **+ Add Spatial Boundary** to add a zone at the root.
2. Edit the name and the classification in the table.
3. Select the parent enclosure.
4. Select the tint, the line style and the padding.
5. Press the row cross to delete a group.

### Name and save

1. Type the containment name.
2. Press **Save & Return**.
3. Outside the CAD, it writes `group_<name>.json` and its `.ifc` twin.
4. Press **Open Block** to load either file.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| Open says "no groups" | The file holds no groups | Open a group containment block or an `.ifc` with sites or spaces |
| A room is not an IfcSpace in the file | IFC order does not allow it there | Put the room inside a building |
| Children disappeared | A delete removes all children | Move the children first |

## Limits

- CAUTION: Deleting a group also deletes all groups inside it.
- Padding is a diagram value. It is not a length.
- The header of this page has no header style. The buttons use the browser style.
