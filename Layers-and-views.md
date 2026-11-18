# Layers and views

The Layers panel sits at the bottom of the side panel. Click its header to fold it away.

![Floor Obj, Structures, Objects and Doors switched off on a shuttle](images/layers.png)

## Layers

Entities fall into layers by the game's draw depth. Switching a layer off only hides it. It changes nothing in the map.

| Switch | Shows |
|---|---|
| SubFloor | What lies under the floor, such as pipes and cables. |
| Floor Obj, Structures, Objects | The other entities, split by draw depth. |
| Doors | Doors. |
| Markers | Spawn points and other markers. |
| Decals | Decals. |
| Plumbing | Ducts and plumbing machines, on forks that have plumbing (Starlight). |
| Disposals | Disposal pipes. Disposal units stay with the other structures. |
| T-Ray (SubFloor) | On, things under floor tiles show through. Off, the floor hides them as it does in the game. |
| Connections | Every device link, drawn as a line. |
| Air | The air overlay. See below. |

The View menu has three more switches: **Show entities** hides every entity whatever its layer, **Grid lines** and **Space backdrop**. **Fit map to window** (F) and **Actual size** set the zoom.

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
