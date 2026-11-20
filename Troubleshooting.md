# Troubleshooting

## A fork is refused

The editor checks a fork before it opens it, and says why on the fork's card when it won't.

| Message | What to do |
|---|---|
| "... doesn't look like a fork checkout. It's missing ..." | You picked the wrong folder. Choose the one that holds `Resources/Prototypes`, `RobustToolbox` and `Content.Shared`. |
| "... isn't a git checkout ..." | The editor checks a fork's code through git. Without it, it can't tell whether the engine side matches the code, and a map opened with the wrong code could lose components on save. Clone the fork with git, or download it from the start screen. |
| "... code isn't the code the engine side was built from ..." | The editor normally builds a new engine side for the fork by itself. If the message adds that its own sources aren't next to it, unzip a fresh copy of the editor and keep the `src` and `patches` folders beside the program. |
| "The editor's engine patch ... doesn't fit ...'s engine ..." | The fork runs its own engine, and one of the editor's small engine patches doesn't apply to it. Nothing you change locally fixes this. [Open an issue](https://github.com/SuspensionPoint/ss14-editor-native/issues) with the fork and its commit so a version of the patch can be made. |

A card marked **FOLDER MISSING** points at a folder that was moved or deleted. Remove it and add the fork again.

## An engine side fails to build

Building an engine side needs the .NET SDK and git.

- "... needs the .NET SDK ..., but .NET isn't installed or the editor can't find dotnet": install the [.NET 10 SDK](https://dotnet.microsoft.com/download), then open the fork again.
- "... needs the .NET SDK x (its global.json asks for it), and that isn't installed": install the version it names, or a newer one.
- "The engine side couldn't be built for ...'s code": the fork's code uses the engine in a way the editor doesn't know yet. The message shows the first errors and the path of `build.log`. Report it with that log.

A build you cancelled starts again the next time you open the fork.

## macOS won't open the editor

macOS holds back unsigned downloads. It may say the app "cannot be opened" or "is damaged". Clear the quarantine flag once, from inside the unzipped folder:

```
xattr -dr com.apple.quarantine .
```

## The first open is slow

The first open of a fork packs its prototypes (seconds), bakes its textures (about a minute) and, when its code differs from the editor's own engine side, builds an engine side (a few minutes). All of it is cached. Later opens are quick, unless the fork's prototypes, textures or code changed since, or you deleted the cache.

## After updating, every fork is slow to open once

Version 0.2.1 changed how baked textures are stored. The first time you open each fork after updating to 0.2.1 or later, the editor bakes its textures again and rebuilds its engine side. That takes a few minutes, once per fork. Later opens are quick again.

Version 0.4.0 changed the engine side again, for decals on chunk entities and layers by draw depth name. So the first open of each fork after updating to 0.4.0 builds its engine side once more. Textures aren't baked again this time. A fork whose code matches the engine side the editor ships with (Starlight at the editor's pinned commit) skips the build.

## Maps open a little slower since 0.3.0

To draw each entity in its saved state, the editor reads the saved data of every entity as a map opens. On a big station that adds about half a second to a second.

## Something shows an error picture

The game's error picture on an entity usually means its sprite is broken in the fork, with a missing file or state. An unknown tile shows the game's no-tile picture. The editor draws these the way the game would, so fix the sprite or the tile in the fork.

## Logs and caches

The editor has no log file of its own. An engine build writes `build.log` in its folder in the cache.

| Path, inside the [data folder](First-run-and-forks#where-files-are-kept) | Holds |
|---|---|
| `cache/prototypes/` | Packed prototypes, one folder per version of a fork's prototypes |
| `cache/textures/` | Baked textures, the same way |
| `cache/engines/` | Built engine sides, each with its `build.log` |

The editor clears out cache folders no fork uses any more, keeping a couple of spares. You can delete `cache/` by hand at any time. It gets made again on the next open.

To see what the editor prints, start it from a terminal: `start.cmd` on Windows, `./start.sh` on macOS and Linux.

## Reporting a bug

[Open an issue](https://github.com/SuspensionPoint/ss14-editor-native/issues) with:

- your platform and the editor's version
- the fork, and its commit or branch
- what you did, what you expected, and what happened
- the exact message, and `build.log` if an engine build failed
