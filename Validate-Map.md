# Validate Map

Map > Validate map... checks the open map for common mistakes and lists what it finds, grouped by rule. Click a group to open it. Click a finding to jump to it. The list stays up to date while it is open, so you can fix things and watch them go.

![Validate Map listing a few faults on Reach](images/validate-map.png)

A red dot marks an error, an orange triangle a warning and a hollow blue dot a notice.

Some findings have a button of their own. Where a group has more than one finding with **Remove extras** or **Lay plating**, the group's heading gets a button that fixes them all: **Remove all extras** or **Lay plating under all**. Either way it's one undo step.

To see the wall checks on the map while you work, tick **Problems** in the Layers panel. See [the Problems overlay](Layers-and-views#problems-overlay).

## The rules

### Floor tiles under walls

A wall stands on a tile that isn't plating, lattice or space. The game's own map tests reject this. Asteroid rock and a few other walls are allowed anywhere.

Fix: paint plating under the wall.

### Doors without floor tiles

An airlock or firelock stands on space or lattice.

Fix: put a floor tile or plating under it.

### Walls with no floor

A wall, window or door stands on a cell with no tile, or off every grid. In the game it comes loose, can drift, and doesn't seal the room.

Fix: click **Lay plating**. It puts plating under the wall and anchors it, and one undo takes both away. For something off every grid there's no tile to lay, so the button reads **Select** and selects it instead.

### Stacked walls

Two or more walls, windows or doors are anchored on one cell: a wall on a wall, a window in a wall, a door in a window. One cell holds one of these. Firelocks, shutters, blast doors, windoors, directional windows and diagonal walls aren't counted. The first three go over a door or window on purpose, and the rest fill only part of a cell. A window on a grille is fine too.

Fix: click **Remove extras**. It keeps the first one and deletes the rest.

### Duplicates

The same thing is anchored twice or more on one cell, turned the same way: two cables, two pipes, two lights on one wall. Markers and spawners are left out, since the game stacks them on purpose. So is the same thing turned another way, such as a light on each wall of a corner, or two pipes that cross.

Fix: click **Remove extras**. It keeps one and deletes the copies.

### Dangling device references (error)

A device link or device list entry points at an entity uid the map doesn't have, usually one that was deleted.

Fix: click the finding to select the entity, then remove the stale entry from its links.

### Unlinked air alarms, Unlinked fire alarms

An alarm with a device list has nothing on it, so in the game it watches and controls nothing.

Fix: select the alarm and click **Auto-link room**, or link devices by hand with the Link tool. See [device links](Entities-and-components#device-links).

### Decals with unknown prototypes

A decal names a prototype the fork doesn't have, or none at all.

Fix: delete it, or place the decal the fork has instead.

### Rooms open to space

A room of four or more tiles is joined to space, or to the map's atmosphere where that is air. Its air leaks out in the game. The outside itself isn't listed.

Fix: go to the first leak and close the gap. The Breathable and Rooms views draw arrows through every gap. See [leak check](Air-and-atmos#leak-check).

### Grids with no atmosphere

A grid with floors has no atmosphere, so its floors keep no air in the game. A planet's own ground isn't listed, since its air is the map's.

Fix: click **Fix**. It adds an atmosphere, as the game's `atmos:add` does, and fills the floors with station air.

### Floors with no air

Floors in a sealed room store no air. When the round starts the game makes them vacuum, and the room's air spreads thin into them. This usually means floor laid after the air was last fixed.

Fix: click **Fix**, which runs Fix grid atmos on that grid.

### Uneven air in rooms

Some tiles of a sealed room store air unlike the room's most common air. The editor counts a tile once its pressure is off by over a tenth of an atmosphere, a gas's share by over 0.4%, or its temperature by over 4 degrees, since the game acts on gaps that size.

Fix: if the room is meant to be uneven, leave it. Otherwise run Map > Fix grid atmos....

### Air in walls (notice)

Tiles fully blocked by walls still store air. The game clears it when the round starts, so it does no harm.

Fix: none needed. Fix grid atmos clears it.

### Open disposal ends

A disposal pipe lets trash out where nothing catches it. The game throws the trash into space, or dumps it on the floor and pries up the tile if a crowbar could. Two cases are found: a side that joins no other pipe, and a trunk with no disposal unit on it. A trunk on a conveyor is fine, since that is how stations feed the recycler. The unused side of a plain junction is fine too.

Fix: join the open end to the next pipe, or put a disposal unit on the trunk.

## What Fix grid atmos mends

| Rule | Mended by |
|---|---|
| Grids with no atmosphere | The **Fix** button, or Fix grid atmos with **Add an atmosphere first** ticked |
| Floors with no air | The **Fix** button, or Fix grid atmos |
| Uneven air in rooms | Fix grid atmos, unless markers ask for their own mix |
| Air in walls | Fix grid atmos |

Walls with no floor, Stacked walls and Duplicates have their own buttons, described above. The rest need an edit by hand. [Air and atmos](Air-and-atmos#fix-grid-atmos) covers Fix grid atmos itself.
