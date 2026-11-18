# Air and atmos

The editor reads the air each grid stores in the map file, the same data the game starts a round with. It reads it when a map opens, and again for every grid an edit touches, so the overlay and [Validate Map](Validate-Map) stay current.

[Layers and views](Layers-and-views#air-views) explains the overlay's four views and their colours.

## Leak check

The editor splits each grid into rooms by the game's rule: two neighbouring tiles share air unless something airtight blocks the side between them. A room that touches space, an empty cell, or a map atmosphere that is air is leaking.

In the Breathable and Rooms views, a leaking room gets orange dashed outlines, with arrows pointing out through each gap. Validate Map lists each one under "Rooms open to space", with the first leak's position.

![A room left open after a wall was deleted](images/air-leak.png)

## Fix grid atmos

Map > Fix grid atmos... runs the game's `fixgridatmos` on the map:

- Every floor gets standard station air.
- Walls get none.
- Markers get their own mix.
- Any air you set by hand on floors is replaced.

![The Fix grid atmos dialog](images/fix-grid-atmos.png)

The dialog offers **All grids**, or the grid that was under the mouse when you opened it. It counts the tiles whose air will change before you click **Fix**. The whole fix is one undo step.

The game's `fixgridatmos` refuses a grid with no atmosphere. For those, the dialog lists them under "No atmosphere" and ticks **Add an atmosphere first, like the game's atmos:add**. Untick it to leave them alone.

On a planet map, the ground uses the map's own air and never gets an atmosphere. A map with no grid that has an atmosphere, or can take one, can't be fixed, and the Map menu says why under its items.

Validate Map's **Fix** button runs the same fix on one grid.

## Atmosphere on new grids

The game gives a grid an atmosphere by itself once it weighs as much as seven tiles. The editor does the same: an edit that brings a grid without one up to that size gives it one, in the same undo step.

The new atmosphere stores no air yet, so its floors show caution tape in the Breathable view. Run Fix grid atmos on the grid to fill them.

![A new grid whose floors have no air yet](images/grids.png)
