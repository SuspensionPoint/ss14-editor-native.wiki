# Supported forks

The start screen offers these forks as one-click downloads. Any other fork built on Space Station 14 should work too. Open it from its folder or paste its git URL.

| Fork | Repository | Status |
|---|---|---|
| Starlight | [ss14Starlight/space-station-14](https://github.com/ss14Starlight/space-station-14) | Works. The editor is developed and tested on it, plumbing included. |
| Space Wizards | [space-wizards/space-station-14](https://github.com/space-wizards/space-station-14) | Works. |
| Delta-V | [DeltaV-Station/Delta-v](https://github.com/DeltaV-Station/Delta-v) | Works. |
| Goob Station | [Goob-Station/Goob-Station](https://github.com/Goob-Station/Goob-Station) | Works. |
| Funky Station | [funky-station/forky-station](https://github.com/funky-station/forky-station) | Works. |
| RMC-14 | [RMC-14/RMC-14](https://github.com/RMC-14/RMC-14) | Works. Its `global.json` asks for the .NET 9 SDK. Without it, the editor builds with .NET 10 instead. |

## Known limits

- **Engine forks.** Some forks run their own fork of the engine. The start screen marks those cards. The editor applies small patches to a fork's engine when it builds an engine side for it. If a patch doesn't fit that engine, the fork won't open until someone adds a version of the patch for it. See [Troubleshooting](Troubleshooting#a-fork-is-refused).
- **SDK versions.** When a fork asks for a .NET SDK you don't have, the editor builds with a newer one you do have and says so.
- **Decals on Space Wizards and Funky.** These forks keep a grid's decals on chunk entities, one for each 16 by 16 tile chunk that has any. Since 0.4.0 you can place, move, turn, recolour, delete, copy and paste them there like anywhere else, and undo works too. The editor follows the game's own rules for which chunk a decal goes in and which id it gets. A decal moved inside its chunk keeps its id, so a nudge changes one line of the saved file. A map that still keeps decals the old way, on the grid itself, has them moved onto chunk entities when it opens, which is what the game does too.
- **Plumbing.** The Plumbing layer only has something to show on forks with plumbing, which today means Starlight.

If your fork misbehaves, [open an issue](https://github.com/SuspensionPoint/ss14-editor-native/issues) and say which fork and commit you used.
