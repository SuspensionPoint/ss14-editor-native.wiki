# Entities and components

## Selecting

Take Select (V) and click an entity. V turns Tiles off in the options bar, so a click takes an entity and not a region of cells. Shift+click adds to the selection, and a drag draws a box. The options bar also has an ellipse, a lasso, a polygon and Select same. That one takes every shown entity of the clicked one's prototype, or with Contiguous on only those touching it. Where entities overlap, the wheel steps through the ones on that cell. Ctrl+F finds an entity by its id, name or uid.

To put entities down, choose one in the Entities tab. Unless you hold Erase, Fill or Select, that takes Paint with the Entities target. P does the same and sets the shape to Point. See [Paint](Tools-and-controls#paint).

## The selection panel

With one entity selected, the Selection panel at the top of the side panel shows **Entity info**: its name, prototype, uid, position, rotation, palette category, whether it is anchored, and what it stands on. The uid reads "(in file: n)" for an entity loaded from the file and "(new)" for one you placed. **Turn left**, **Turn right**, **Delete** and **Deselect** do what R, Shift+R, Delete and Escape do. With several selected, the panel sums them up and the buttons work on all of them.

**Name** sets the entity's own name. Leave it empty to use the prototype's.

![A pipe's components, with its colour and pipe layer open](images/entity-components.png)

## Components

Under the name, the panel lists every component, with a count of those that have data of their own. A dot marks a component with its own data, and "(edited)" or "(new)" marks one with changes not yet applied. Click a component to open it.

Each component opens as a form of its data fields:

| Field | Widget |
|---|---|
| Yes or no | A checkbox |
| A choice of up to four | A row of buttons |
| A longer choice | A button that opens the list |
| Flags | A row of switches |
| A colour | Hex text with a swatch. Pipe colours also get **Supply** and **Return** buttons. |
| Anything else | A text field, or JSON text for complex data |

Type a value and press Enter, or click away, to apply it. A field set by the entity itself shows a blue name and a **Reset** button that hands it back to the prototype. Clearing a text field does the same. Read-only fields are marked "read-only".

**JSON** shows the component's whole text. Edit it, then click **Apply**, or **Revert** to drop your changes. A component that comes from the prototype has **Reset**, one the entity added has **Remove**, and a new unsaved one has **Drop**.

To add a component, type its name in **Add a component...** and click **Add**. The editor suggests names as you type.

Transform and MetaData show as plain text. They change when you move, turn or rename the entity.

## How entities look

Entities look the way the map saved them. A valve saved closed looks closed, and a door saved open is drawn open. Locks, stacks, lockers, gas filters and mixers that are on, and cabinets with something inside all show their saved state too. Change a component's field in the Selection panel and the sprite follows. Undo, redo and paste update it the same way.

The editor shows a map the way the game's mapping mode does, before a round starts. So a few things look different from a running round:

- Nothing is powered. Vents, scrubbers and pumps look off.
- Light fixtures show the tube and its glow. The bulb only goes in when a round starts.
- A door saved welded shows no weld. The game draws the weld only when someone finishes welding it, so in the game it looks like a plain closed door as well.

Animated sprites hold still unless you turn on View > Animate sprites. See [the View menu](Layers-and-views#the-view-menu).

## Containers

An entity that holds things lists its containers, each with how many items it holds. **Add...** opens a search: pick a prototype to put a new one inside. **Remove** deletes an item and everything inside it. A full slot can't take more.

## Device links

![An air alarm selected, with its device list and Connections on](images/device-links.png)

Take the Link tool (D):

1. Click a device that has links or a device list. That is the source.
2. Click another device.
   - If the source keeps a device list, the second device goes on the list at once.
   - If the source has links, the **Link** window opens with the ports of both, the game's defaults first. Choose a **Source port** and a **Sink port** and click **Link**. Links the two already have are listed under **Already linked**, each with **Unlink**.
3. Shift+click uses a device as a link source even when it also has a device list. Right-click a listed device to take it off the list. Escape stops.

A selected device lists its links in the Selection panel, under **Links**. Click a name to go to that entity, and click the cross to remove the link or list entry.

### Auto-link room

A selected air alarm or fire alarm has an **Auto-link room** button. It finds the alarm's room and adds every device in it to the alarm's list:

- An air alarm gets the vents, scrubbers and air sensors in the room.
- A fire alarm gets the firelocks around the room's edge.

The room stops at walls, doors and space, at 8 steps from the alarm, and at 200 tiles. Devices already on the list are skipped.

Tick **Connections** in the Layers panel to see every link on the map as a line.
