# Tools and controls

Help > Controls, or the `?` key, lists every key in the editor. This page groups them.

Letter keys go by their place on the keyboard, as on a US layout. On macOS, Ctrl means the Control key, not Command.

![The toolbar with Pipes in hand and the Infrastructure panel open](images/tools-pipes.png)

## Tools

The toolbar on the left has three groups: Tiles, Entities and Infra. Hover a button to see what it does.

| Key | Tool | What it does |
|---|---|---|
| H | Pan | Drags the map. |
| B | Paint | Paints the chosen tile in every cell you drag over. With an entity or decal chosen, it puts one in each cell that has a tile. Walls, windows, grilles and doors also go on cells with no tile, and get a tile laid first. See [laying a tile under walls](#laying-a-tile-under-walls). |
| E | Erase | Removes the tiles you drag over. With an entity or decal chosen, it deletes only those and leaves the tiles. |
| I | Pick | Takes the top entity under the cursor and switches to E-Place. With no entity there, it takes the decal with its settings, or else the tile, and switches to Paint. |
| G | Fill | Fills the area of the same tile under the cursor, up to 50,000 tiles. Tiles only. |
| R | Rect | Drags out a rectangle of the chosen tile, or of the chosen entity or decal one per cell, up to 10,000 cells. |
| L | Line | Drags out a line the same way, up to 10,000 cells. |
| C | Circle | Drags out a filled circle from the cell you press to the cursor's cell, up to 10,000 cells. |
| O | Room | Drags out a room: the chosen tile inside, a tile and a wall on every edge cell, up to 10,000 cells. See [rooms](#rooms). |
| S | Select | Drags out a region of tiles. Drag the region to move it with everything on it. |
| V | E-Select | Selects, moves, turns and deletes entities, and decals where there's no entity. |
| P | E-Place | Places the chosen entity, one per cell as you drag. A wall, window, grille or door on a cell with no tile gets a tile laid under it. |
| D | Link | Links devices and fills device lists. See [device links](Entities-and-components#device-links). |
| K | Cables | Drags a path of the chosen cable, skipping cells that have it already. Right-drag removes that cable. |
| J | Pipes | Drags a path of the chosen pipe, each piece fitted to the cells it joins. Start or end on a pipe to join it. Right-drag removes pipes and refits the ones next to them. |

Select (S) works on regions of cells, and E-Select (V) on entities.

Choosing an entity in the palette takes E-Place in hand, unless you hold Paint, Erase, Rect, Line, Circle or E-Select.

## Mouse

| Input | What it does |
|---|---|
| Wheel | Zooms. With E-Select and one entity selected, over a cell where others overlap, it steps through them. With Pick, it steps through what could be picked. |
| Middle drag, Space+drag | Pans with any tool. |
| Right-click | E-Select: clears the selection. Select: opens the region's menu on the region, or clears the region off it. Room: drops the room you're dragging. Pasting: stops. |
| Shift+click | E-Place: places exactly at the cursor. E-Select: adds an entity to the selection, or takes a selected one out. Pasting: stamps with the ghost's first cell centred on the cursor. |
| Shift+drag | E-Select: moves unanchored things freely, or drags a box that adds to the selection. Select: adds a box to the region. |
| Ctrl+click, Ctrl+drag | E-Select: takes an entity, or a box of them, out of the selection. Select: takes a box out of the region. |

## Keys

| Key | What it does |
|---|---|
| R | With E-Select or E-Place, turns a quarter clockwise. With Select, turns the region. With a decal chosen and Paint, Rect, Line or Circle in hand, turns the decal's angle. While pasting, turns the ghost. Otherwise it takes Rect. |
| Shift+R | Turns a quarter the other way. |
| Hold R, wheel | With E-Select or E-Place, turns 5 degrees per notch. |
| Arrow keys | Nudge. See below. |
| Delete, Backspace | Deletes the selection. With Select and a region, deletes the region and everything on it. |
| Escape | Does the first of these that applies: closes the region's menu, stops linking, stops pasting, clears the selection and the region, closes a dialog. |
| 1 to 9 | Chooses one of the first nine favourites. |
| F | Fits the map to the window. |
| Ctrl+Z | Undo. |
| Ctrl+Y, Ctrl+Shift+Z | Redo. |
| Ctrl+C, Ctrl+X, Ctrl+V | Copy, cut and paste. See below. |
| Ctrl+S | Save. |
| Ctrl+Shift+S | Save as. |
| Ctrl+O | Open a map. |
| Ctrl+N | New map. |
| Ctrl+F | Finds an entity by its id, name or uid. Enter or a click selects it and zooms to it. |
| ? | The list of controls. |

## Nudging

With E-Select, the arrow keys move the selected entities and decals one cell along their grid's own axes. Each press is one undo step, and holding a key repeats it. With Shift, they move one pixel (1/32 of a cell) when nothing selected is anchored, and one cell if anything is.

With Select, the arrow keys move the region one cell with its tiles, decals, air and everything on it.

A press that comes before the last edit is done is dropped, so a held key never runs ahead of the map.

## Rooms

The Room tool (O) builds a whole room in one drag. Choose a floor tile in the Tiles tab, take Room, and drag a rectangle on a grid. When you let go:

- the cells inside get the tile in hand,
- every edge cell gets the edge tile and a wall,
- doors are left to you.

It's one undo step. A room over 10,000 cells isn't built. Right-click or Escape drops the room while you drag. A ghost shows the floor, the edge and the walls before you let go, with the room's size beside it.

While Room is in hand, the **Room** panel sits at the top of the side panel.

| Row | What it sets |
|---|---|
| **Floor** | The tile in hand, which goes inside. Pick it in the Tiles tab. |
| **Edge** | The tile under the walls. Plating unless you pick another with **Change**. This is the same tile as in [laying a tile under walls](#laying-a-tile-under-walls), so changing one changes both. |
| **Wall** | The wall it builds with, WallSolid to start. **Change** opens a list with a search. Solid and reinforced walls come first, then the fork's other station walls, and rocks last. |

The Room tool never stacks walls. An edge cell that already has a wall is skipped, and a wall inside the room stays where it is, on its own tile.

**Intersection** joins the new room to the rooms it overlaps. Use it for hallways and extensions. With it on, the old walls that fall inside the new room are removed and floored over, and the ghost marks each of them in red. Edge cells that land on another room's floor stay open. Draw a room fully inside another one and it builds no walls at all, only the floor.

The edge tile, the wall and Intersection are kept per fork.

## Laying a tile under walls

Below the Entities palette, the **Placement** block has **Lay a tile under walls**. It's on by default. When you put a wall, window, grille or door on a cell with no tile, the tile goes down first, in the same undo step. This works with E-Place, Paint, Rect, Line and Circle. A cell that already has a tile keeps it.

Before you click, a faint ghost shows the tile, and the status bar says "Lays Plating where there's no tile".

The **Tile** row sets which tile. It's Plating unless you click **Change** and pick another. The switch and the tile are kept per fork.

With the switch off, Paint, Rect, Line and Circle skip cells with no tile, as they do for anything else. E-Place puts the wall down off the grid, where the game leaves it floating loose.

Walls are told apart by the Wall tag, or by the Wall component that Space Wizards' master uses instead.

## Favourites

![The Favourites tab with three entities, a tile and a decal](images/favourites.png)

Hover a row in the Tiles, Entities or Decals palette and click its star. The star next to what you're holding, on the status bar, does the same. The Favourites tab, the star left of the other tabs, lists them in your order:

- Keys 1 to 9 pick the first nine. The number pad works too.
- The small triangles move a row up or down, and the cross removes it.
- Favourites are kept per fork. One that the fork doesn't have stays in the list, greyed out.

## Copy, cut and paste

- **Ctrl+C** copies the selected entities and whatever they hold. With Select in hand and a region, it copies the region with its tiles, decals and everything on it.
- **Ctrl+X** copies and deletes the original in one step.
- **Ctrl+V** shows a ghost of the copy that follows the cursor by whole cells. Each click stamps it as one undo step, and you can keep stamping. R and Shift+R turn it. Right-click or Escape stops.

The clipboard belongs to the editor. It doesn't use the system clipboard, and it stays filled when you open another map in the same window.

## Regions and prefabs

Right-click a region for its menu: **Copy**, **Cut**, **Delete**, **Paste** and **Save as Prefab...**.

A prefab is a region saved as a `.ss14prefab` file in the `prefabs` folder of the [data folder](First-run-and-forks#where-files-are-kept). Use `/` in its name to make subfolders, as in `rooms/kitchen`. All your forks share the folder.

The Prefabs tab lists your prefabs, with a search. Click one to stamp it the way a paste works. **Import...** copies a `.ss14prefab` file into the folder, **Refresh** reads the folder again, and **Delete** removes a prefab's file.

## Decals

Below the Decals palette, **Placement** sets what the next decal gets: **Colour** (unticked keeps the decal's own), **Angle**, **Z-index**, **Snap** and **Cleanable**. With Snap off, or with Shift held, a Paint click puts one decal centred on the cursor.

With E-Select, a click where there's no entity selects a decal. The Selection panel then edits its colour, angle, z-index and cleanable. **Select all of this kind** selects every decal of that prototype on the grid, **Select all (n)** every decal of that colour, and **Recolour all to** changes the colour of all of those at once.
