# Layers and views

The Layers panel sits at the bottom of the side panel. Click its header to fold it away.

![Floor Obj, Structures, Objects and Doors switched off on a shuttle](images/layers.png)

## Layers

Entities fall into layers by the game's draw depth. Forks number their draw depths differently: Starlight draws walls at -2, Space Wizards at -8. So since 0.4.0 the editor goes by the names in the fork's own DrawDepth list, and a wall lands under Structures on any fork.

Switching a layer off only hides it. It changes nothing in the map. Erase leaves alone whatever is on a hidden layer, so hiding one also keeps it safe while you erase around it.

| Switch | Shows |
|---|---|
| SubFloor | What lies under the floor: LowFloors, BelowFloor, every pipe and wire depth, and anything drawn lower. |
| Floor Obj | FloorTiles, FloorObjects, Puddles and HighFloorObjects. |
| Structures | Walls and WallTops, and also DeadMobs and SmallMobs. |
| Objects | Every other draw depth. |
| Doors | Doors, BlastDoors and Overdoors. |
| Markers | Spawn points and other markers. |
| Decals | Decals. |
| Plumbing | Ducts and plumbing machines, on forks that have plumbing (Starlight). |
| Disposals | Disposal pipes. Disposal units stay with the other structures. |
| T-Ray (SubFloor) | On, things under floor tiles show through. Off, the floor hides them as it does in the game. |
| Connections | Every device link, drawn as a line. |
| Air | The air overlay. See below. |
| Problems | A badge on each cell Validate Map's wall checks flag. See [Problems overlay](#problems-overlay). |

## The View menu

The View menu has more switches: **Show entities** hides every entity whatever its layer, **Grid lines**, **Space backdrop** and **Animate sprites**. **Fit map to window** (F) and **Actual size** set the zoom.

**Animate sprites** is off to start with, so every sprite holds one frame. Turn it on and screens, lights and other animated sprites move as they do in the game. The editor only redraws for them while one is in view. The choice is kept for every fork.

## Problems overlay

Tick **Problems** at the bottom of the Layers panel. An orange badge with a "!" marks each cell where Validate Map's quick checks find something:

- Floor tiles under walls
- Doors without floor tiles
- Walls with no floor
- Stacked walls
- Duplicates

The checks run again after every edit, so a badge goes away once you fix what it marks. Hover a badge for a box that says what's wrong on that cell. Close up, a badge sits in the cell's top right corner so you can still see what's under it. Zoomed out, it keeps its size on screen and moves to the middle of the cell, so you can scan a whole station.

The overlay is off by default, and the switch is kept per fork. The fixes are in [Validate Map](Validate-Map).

## Air views

Tick **Air**, or click one of the four views under it. A legend in the corner of the map explains the colours. Hover a tile for a box with its air.

![The Breathable view on Reach, with its legend](images/air-breathable.png)

### Breathable

| Look | Name | Means |
|---|---|---|
| Light blue tint | Normal air | Oxygen and nitrogen, 85 to 385 kPa, 0 to 52 °C. |
| Blue, snowflakes | Cold air | Breathable, but below 0 °C and above -38 °C. |
| Yellow, dots | Too thin | Breathable gases at 20 to 85 kPa. |
| Orange, bars | Too much pressure | 385 kPa or more. |
| Near black, stars | Vacuum | 20 kPa or less. |
| Purple, waves | Other mix | Plasma, nitrogen only, too little oxygen, freezer air, or too hot. |
| Yellow and black stripes | Floor with no air | Stores none, so the game turns it to vacuum. Under an open door it shows the air the game gives it from its neighbours. |
| Orange dashes, arrows | Leaking to space | A room open to space. The arrows point out through each gap. On a map whose atmosphere is air, this reads "Leaking to the map's atmosphere". |

Walls hold no air and stay uncoloured.

### Pressure and Temperature

Both use one scale from dark blue through grey to bright yellow, where brighter means more air or more heat. A box on the legend's scale marks the normal range.

| View | Scale | Normal range |
|---|---|---|
| Pressure | 0, 20, 85, 101, 385, 550+ kPa | 85 to 385 kPa |
| Temperature | -270, -38, 0, 20, 52, 120+ °C | 0 to 52 °C |

### Rooms

![The Rooms view, each sealed room in its own colour](images/air-rooms.png)

| Look | Means |
|---|---|
| A soft colour per room | A sealed room. Its air stays in. |
| Orange dashes, arrows | A room open to space, or to the map's atmosphere. |
| Dark with stars | The outside: open along most of its edge, like a walkway on the hull or the ground outside. |
| Uncoloured | A wall or closed door. It belongs to no room. |

The legend counts the sealed and leaking rooms. Hover a tile to see its room, as in "Room 57, 14 tiles, sealed", and any fault in the room's air.

[Air and atmos](Air-and-atmos) covers leaks and fixing the air.

## How the map is drawn

The editor draws the map the way the game's client does:

- Tile edges, such as the fringes of grass, sand and snow, face the side they belong on.
- Colours are blended the way the game blends them, so glass, coloured decals, shadows and the backdrop match the game.
- Sprites whose facings animate at different speeds, like the arcade screens, show the right picture on every facing.
- The backdrop is crisp at 100% zoom and above, and smoothed only further out.
- A map with no backdrop has black behind it.
- A sprite that's broken shows the game's error picture, and an unknown tile the game's no-tile picture, so you can spot them.

Entities show the state the map saved them in. See [how entities look](Entities-and-components#how-entities-look).
