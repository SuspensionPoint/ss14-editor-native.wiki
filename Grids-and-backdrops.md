# Grids and backdrops

## Grids

The Grids tab lists the map's grids by name and uid, with their tile counts.

![The Grids tab with a station and a new grid](images/grids.png)

- Click a grid to centre the view on it. The tile tools then paint on that grid.
- **Add grid** adds an empty grid in the middle of the view. Type its name in **New grid name** first.
- **Rename** changes a grid's name.
- **Remove** deletes a grid with its tiles, decals and every entity on it, after asking. Undo brings it all back.

A grid file holds exactly one grid, so you can't add or remove grids in one. On a planet map, the grid that is the map's own ground can't be removed.

A new grid gets an atmosphere once it is big enough, as in the game. See [atmosphere on new grids](Air-and-atmos#atmosphere-on-new-grids).

## Backdrops

Map > Backdrop... shows every backdrop the fork has, starting with the game's default. Hover one to preview it behind the map, and click it to use it. The choice is one undo step.

![The backdrop gallery, previewing CoreStation](images/backdrop-gallery.png)

Backdrop... is greyed out for a grid file, which takes the backdrop of whatever map it's loaded onto, and for a planet map, which draws its biome instead.

View > Space backdrop hides or shows the backdrop in the editor only. The View menu names the map's current backdrop at its bottom.
