# FAQ

**Does the editor change my fork's checkout?**
No. It only reads it, and works on copies in its cache. Only forks it downloaded itself get an **Update** button.

**Will it work with my fork?**
Any fork built on Space Station 14 should. [Supported forks](Supported-forks) lists the tested ones and their limits.

**Do I need the .NET SDK if I only edit maps?**
Yes, in practice. The editor runs on the .NET 10 runtime, which comes with the SDK, and nearly every fork needs an engine side built with the SDK on its first open.

**Where are my maps saved?**
Where you save them. File > Open map... starts in the fork's `Resources/Maps` folder, or wherever you last opened or saved a map.

**Can I edit a grid file, like a shuttle?**
Yes. A grid file holds one grid, so you can't add or remove grids in it, and it has no backdrop of its own.

**Can I copy between maps?**
Yes. Copy, open the other map, and paste. The clipboard stays filled while the window is open.

**Can I undo Fix grid atmos?**
Yes, in one step.

**Can I change the keys?**
No. The keys are fixed for now. Letter keys go by their place on the keyboard, as on a US layout.

**Why does opening a fork the first time take minutes?**
It packs the prototypes, bakes the textures and often builds an engine side. See [the first open](First-run-and-forks#the-first-open).

**How do I free disk space?**
Delete `cache/` in the [data folder](First-run-and-forks#where-files-are-kept), or remove forks you no longer use from the start screen and let it delete their files.

**Why can't I select or move the grass edges?**
The fringes along grass, sand, snow and asteroid sand belong to the tiles. The game draws them from the tile next door, which spills its edge picture onto neighbours of a lower priority. Nothing on the map holds them, so to move or remove one, change the tiles. Grass tufts like `Grassa1` are real decals, and Select picks them up like any other decal, as long as Decals is on in its options.

**Why do welded doors and light fixtures look wrong?**
The editor shows the map as the game's mapping mode does, before a round starts. Light fixtures have no bulb yet and nothing is powered. A door saved welded looks closed, because the game draws the weld only when someone welds it during a round. See [how entities look](Entities-and-components#how-entities-look).
