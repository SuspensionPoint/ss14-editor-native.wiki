# Tools and controls

Help > Controls, or the `?` key, lists every key in the editor. This page groups them.

Letter keys go by their place on the keyboard, as on a US layout. On macOS, Ctrl means the Control key, not Command.

## The toolbar

Since 0.4.0 the tools work the way they do in an art program. Pick a tool from the icon toolbar on the left, then set what it works on and its shape in the options bar across the top of the map. Hover a button to see its name and key.

| Key | Tool | What it does |
|---|---|---|
| V | Select | Selects entities and decals, or with Tiles on a region of cells. Drag what's selected to move it. |
| H | Pan | Drags the map. |
| I | Pick | Takes what's under the cursor into the palette: the top entity, else a decal with its settings, else the tile. Then it switches to Paint. |
| B | Paint | Puts the chosen tile, entity or decal down in the options bar's shape. |
| E | Erase | Removes tiles, entities or decals in the options bar's shape. |
| G | Fill | Fills the area of the same tile under the cursor with a tile, or puts an entity or decal on each of its cells. |
| O | Room | Draws a room: floor inside, edge tile and walls round the edge. See [rooms](#rooms). |
| D | Link | Links devices and fills device lists. See [device links](Entities-and-components#device-links). |
| K | Cables | Drags a path of the chosen cable. |
| J | Pipes | Drags a path of the chosen pipe, each piece fitted to its neighbours. |

The keys from older versions still work:

| Key | Takes |
|---|---|
| S | Select with Tiles on, for a region of cells. |
| P | Paint with Entities at a point, to place entities one at a time. This was E-Place. |
| R | Paint with a Rectangle, unless the tool in hand has something to turn. See [keys](#keys). |
| L | Paint with a Line. |
| C | Paint with a Circle. |

E-Select is now Select with Tiles off. V gives you that.

## The options bar

The options bar shows the options of the tool in hand. Pan, Pick and Link have none, so it shows a line of help for them.

### Target

Paint, Erase and Fill work on **Tiles**, **Entities** or **Decals**.

The target and the palette follow each other. Choose an entity in the Entities tab and the target becomes Entities. Set the target to Decals and the side panel turns to the Decals tab, with the decal you last had in hand.

A choice in the palette keeps the tool in hand when that tool can use it. A tile keeps Paint, Fill and Room. An entity keeps Paint, Erase, Fill and Select. A decal keeps Paint, Erase and Fill. With any other tool, the choice takes Paint.

### Shape

Paint and Erase draw in one of six shapes:

| Shape | How you draw it |
|---|---|
| **Point** | Works on each cell you drag over. |
| **Line** | Drag from one cell to another. |
| **Rectangle** | Drag from corner to corner. |
| **Circle** | Drag from the middle out. The radius is the distance from the cell you press to the cursor's cell. |
| **Lasso** | Drag around the cells and let go to close the loop. |
| **Polygon** | Click each corner. Click the first corner again, double-click or press Enter to finish. Right-click or Escape drops it. |

Rectangle, Circle, Lasso and Polygon are closed shapes. For those, **Fill** covers every cell inside and **Outline** only the edge cells.

A shape of entities or decals stops at 10,000 cells. A lasso or polygon of tiles stops at 50,000. Past that the editor refuses the shape and says why on the status bar.

### Paint

With Tiles, Paint puts the chosen tile on every cell the shape covers.

With Entities or Decals, it puts one in each cell that has a tile, and skips cells that already hold one. A shape is one undo step. Walls, windows, grilles and doors also go on cells with no tile, and get a tile laid first. See [laying a tile under walls](#laying-a-tile-under-walls).

At Point, with Entities or Decals, the bar has **Place**:

- **Snap to cell** puts an entity in the middle of the cell under the cursor, or a decal on the cell's lower left corner. Dragging lays a row, one per cell.
- **Free** puts one exactly where the cursor is, and dragging lays nothing more. An entity that's anchored by default, like a wall, still goes in the middle of its cell.

Shift+click does the other one for a single click.

With Entities, the bar also has **Tile under walls** and its tile. With Decals, it has the [decal settings](#decals).

### Erase

Erase removes everything of its target that the shape covers and leaves the other two kinds alone. Erasing tiles leaves the entities and decals on them.

It only takes what you can see. Anything on a hidden layer stays, so to erase a room's contents but keep its walls, switch off Structures in the [Layers panel](Layers-and-views#layers) first. Decals go only while the Decals layer is on. What an entity holds goes with it, as with Delete.

Tick **Only** to erase just the kind in hand, say one decal or one prototype of entity. The switch names it. Only never reaches onto hidden layers either. With Only on and nothing of the target in hand, a click asks you to choose one.

Each stroke is one undo step.

### Fill

With Tiles, Fill paints the area of the same tile under the cursor, up to 50,000 tiles.

With Entities or Decals, it puts one on each cell of that floor that doesn't have one, up to 10,000 cells. It never fills an area of space.

### Select

Select has three groups of options.

**Select** says what it takes: **Entities**, **Decals** or **Tiles**. Entities and Decals can both be on. With Tiles on, Select works on a region of cells, and the region takes everything on its cells along. Pick Entities or Decals while Tiles is on to go back to selecting only those.

**Shape**:

| Shape | How you use it |
|---|---|
| **Rectangle** | Drag a box. |
| **Ellipse** | Drag a box. The ellipse inside it is selected. |
| **Lasso** | Drag around what you want. Letting go closes the loop. |
| **Polygon** | Click each corner, then click the first corner, double-click or press Enter. |
| **Select same** | Click a tile, entity or decal to select every one like it. With **Contiguous** on, the default, only those touching it count. Off, it takes every one on the grid. |

Each shape works up to 50,000 cells.

**Mode** is **Replace**, **Add** or **Subtract**. Shift adds and Ctrl subtracts for one click, whatever the mode.

A click with Tiles off selects the top entity under the cursor, or the top decal where there's no entity.

### Room

Room has a **Shape** (Rectangle, Ellipse, Lasso or Polygon), the **Floor**, **Edge** and **Wall** it builds with, and **Join overlapping rooms**. See [rooms](#rooms).

### Cables and Pipes

![Starlight's arrivals shuttle with its pipes and wiring showing](images/tools-pipes.png)

With Cables, the options bar picks **HV Cable**, **MV Cable** or **APC Cable**. Drag a path and it lays one per cell, skipping cells that have that cable already. Right-drag removes it.

With Pipes, it picks a **Supply** or **Return** gas pipe, or a **Disposal** pipe. For a gas pipe, untick **Colour** to keep the prototype's own colour, or type another. Each piece fits itself to the cells it joins. Start or end on a pipe to join it. Right-drag removes pipes and refits the ones next to them.

A kind of cable or pipe the fork doesn't have is greyed out.

## Mouse

| Input | What it does |
|---|---|
| Wheel | Zooms. With Select and one entity selected, over a cell where others overlap, it steps through them. With Pick, it steps through what could be picked. |
| Middle drag, Space+drag | Pans with any tool. |
| Right-click | Select: clears the selection. With a region, opens the region's menu on it, or clears the region off it. Paint, Erase, Select and Room: drops a polygon you're drawing. Room: drops the room you're dragging. Pick: closes its list. Cables and Pipes: removes along a drag. Pasting: stops. |
| Shift+click | Paint with Entities or Decals: places where the cursor is, or on the cell when Free is on. Select: adds to the selection, or takes a selected one out. Pasting: stamps with the ghost's first cell centred on the cursor. |
| Shift+drag | Select: moves unanchored things freely, or drags a box that adds to the selection or the region. |
| Ctrl+click, Ctrl+drag | Select: takes an entity, or a box of them, out of the selection, or a box out of the region. |

## Keys

| Key | What it does |
|---|---|
| R | Turns a quarter clockwise when there's something to turn: the selection, the region, the paste ghost, the entity you're about to put down with Paint or Fill in any shape, or a decal's angle. Otherwise it takes Paint with a Rectangle. |
| Shift+R | Turns a quarter the other way. |
| Hold R, wheel | With Select, or Paint or Fill holding an entity, turns 5 degrees per notch. With a decal in hand, turns its angle the same way. |
| Arrow keys | Nudge. See below. |
| Delete, Backspace | Deletes the selection. With a region, deletes the region and everything on it. |
| Enter | Finishes a polygon. |
| Escape | Does the first of these that applies: closes the region's menu, drops a polygon you're drawing, stops linking, stops pasting, clears the selection and the region, closes a dialog. |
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

With Select, the arrow keys move the selected entities and decals one cell along their grid's own axes. Each press is one undo step, and holding a key repeats it. With Shift, they move one pixel (1/32 of a cell) when nothing selected is anchored, and one cell if anything is.

With a region selected, the arrow keys move it one cell with its tiles, decals, air and everything on it.

A press that comes before the last edit is done is dropped, so a held key never runs ahead of the map.

## Rooms

The Room tool (O) builds a whole room in one go. Choose a floor tile in the Tiles tab, take Room, pick a shape in the options bar and draw the room on a grid. When you finish it:

- the cells inside get the tile in hand,
- every edge cell gets the edge tile and a wall,
- doors are left to you.

The walls close the room with no gap at a corner, whatever the shape. A rectangle too thin to have an inside builds a line of wall. Any other shape that thin is refused.

It's one undo step. A room over 10,000 cells isn't built. Right-click or Escape drops the room while you draw it. A ghost shows the floor, the edge and the walls before you finish, with the room's size beside it.

While Room is in hand, the options bar shows:

| Option | What it sets |
|---|---|
| **Shape** | Rectangle and Ellipse drag from corner to corner. Lasso and Polygon are drawn the way Paint's are. |
| **Floor** | The tile in hand, which goes inside. Pick it in the Tiles tab. |
| **Edge** | The tile under the walls. Plating unless you click it and pick another. This is the same tile as in [laying a tile under walls](#laying-a-tile-under-walls), so changing one changes both. |
| **Wall** | The wall it builds with, WallSolid to start. Click it for a list with a search. Solid and reinforced walls come first, then the fork's other station walls, and rocks last. Choosing a wall in the Entities tab also makes it the room's wall, and with Room in hand your floor tile stays in hand. |

The Room tool never stacks walls. An edge cell that already has a wall is skipped, and a wall inside the room stays where it is, on its own tile.

**Join overlapping rooms** joins the new room to the rooms it overlaps. Use it for hallways and extensions. With it on, the old walls that fall inside the new room are removed and floored over, and the ghost marks each of them in red. Edge cells that land on another room's floor stay open. Draw a room fully inside another one and it builds no walls at all, only the floor.

The shape, the edge tile, the wall and Join overlapping rooms are kept per fork.

## Laying a tile under walls

With Paint and the Entities target, the options bar has **Tile under walls**. It's on by default. When you put a wall, window, grille or door on a cell with no tile, the tile goes down first, in the same undo step. This works in every shape of Paint. A cell that already has a tile keeps it.

Before you click, a faint ghost shows the tile, and the status bar says "Lays Plating where there's no tile".

The button next to the switch sets which tile. It's Plating unless you click it and pick another. The switch and the tile are kept per fork.

With the switch off, Paint's shapes skip cells with no tile, as they do for anything else. Paint at a point puts the wall down off the grid, where the game leaves it floating loose.

Walls are told apart by the Wall tag, or by the Wall component that Space Wizards' master uses instead.

## Favourites

![The Favourites tab with three entities, a tile and a decal](images/favourites.png)

Hover a row in the Tiles, Entities or Decals palette and click its star. The star next to what you're holding, on the status bar, does the same. The Favourites tab, the star left of the other tabs, lists them in your order:

- Keys 1 to 9 pick the first nine. The number pad works too.
- The small triangles move a row up or down, and the cross removes it.
- Favourites are kept per fork. One that the fork doesn't have stays in the list, greyed out.

## Copy, cut and paste

- **Ctrl+C** copies the selected entities and whatever they hold. With a region selected, it copies the region with its tiles, decals and everything on it.
- **Ctrl+X** copies and deletes the original in one step.
- **Ctrl+V** shows a ghost of the copy that follows the cursor by whole cells. Each click stamps it as one undo step, and you can keep stamping. R and Shift+R turn it. Right-click or Escape stops.

The clipboard belongs to the editor. It doesn't use the system clipboard, and it stays filled when you open another map in the same window.

## Regions and prefabs

Right-click a region for its menu: **Copy**, **Cut**, **Delete**, **Paste** and **Save as Prefab...**.

A prefab is a region saved as a `.ss14prefab` file in the `prefabs` folder of the [data folder](First-run-and-forks#where-files-are-kept). Use `/` in its name to make subfolders, as in `rooms/kitchen`. All your forks share the folder.

The Prefabs tab lists your prefabs, with a search. Click one to stamp it the way a paste works. **Import...** copies a `.ss14prefab` file into the folder, **Refresh** reads the folder again, and **Delete** removes a prefab's file.

## Decals

With Paint and the Decals target, the options bar sets what the next decal gets: **Colour** (unticked keeps the decal's own), **Angle**, **Z** for its z-index, and **Cleanable**. Type a colour as `#RRGGBBAA`. **Place** decides whether a click puts the decal on the cell's corner or centres it on the cursor, as under [Paint](#paint).

With Select, a click where there's no entity selects a decal. The Selection panel then edits its colour, angle, z-index and cleanable. **Select all of this kind** selects every decal of that prototype on the grid, **Select all (n)** every decal of that colour, and **Recolour all to** changes the colour of all of those at once.

Decals can be edited on every fork, Space Wizards' master and Funky Station included. Those two keep decals on chunk entities. See [supported forks](Supported-forks).
