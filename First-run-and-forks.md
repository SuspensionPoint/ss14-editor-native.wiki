# First run and forks

The editor opens on its start screen. You pick a fork there, then a map.

![The start screen on first run](images/start-first-run.png)

## Adding a fork

- **Popular forks.** Click **Download** on a card. Git fetches the fork's default branch, latest commit only, with its engine. Expect a few minutes and about a gigabyte.
- **Use a checkout I have.** Click **Choose folder...** and pick the fork's folder, the one that holds `Resources`, `RobustToolbox` and `Content.Shared`. The editor only reads it. It never fetches, pulls or changes anything there.
- **Download from a URL.** Paste any fork's git URL under **GIT URL**. Leave **BRANCH** empty for the default branch. Click **Download** or press Enter.

A card shows a download's progress while it runs. **Cancel** stops it and deletes the partial download.

![A download and an engine build in progress](images/start-download.png)

## Your forks

Every fork you add gets a card under **Your forks**, and the maps you open or save show up under **Recent maps**.

![The start screen with a fork added](images/start-your-forks.png)

| Button | What it does |
|---|---|
| **Open last map** | Opens the fork with the map you had open last. |
| **Open** | Opens the fork on an empty map. Use File > Open map... (Ctrl+O) from there. |
| **Update** | Downloaded forks only. Fetches the branch and moves it forward, with its submodules. It changes nothing if the branch has commits of its own or local changes are in the way. |
| **Remove** | Takes the fork off the list. For a downloaded fork it asks whether to delete its files too. |

A card marked **Not a git checkout** or **FOLDER MISSING** can't be opened. See [Troubleshooting](Troubleshooting#a-fork-is-refused).

## The first open

The first time you open a fork, the editor gets it ready:

1. It checks the fork's code, prototypes and textures. This takes a few seconds.
2. It packs the prototypes, in seconds.
3. It bakes the textures into one file, in about a minute.
4. If the fork's code differs from the engine side the editor shipped with, it builds a new engine side with the .NET SDK. This takes a few minutes. The card shows the stage and the time so far.

Everything lands in the cache, keyed by the fork's contents. The next open is quick. When the fork's prototypes, textures or code change, only the part that changed is made again.

## Opening maps

File > Open map... (Ctrl+O) starts in the fork's `Resources/Maps` folder, or in the folder you last opened a map from or saved one to. A downloaded fork's maps are in its folder under `forks/`, for example `forks/Goob-Station-Goob-Station/Resources/Maps/`.

## Switching forks

Map > Switch fork... closes the editor and opens a new one on the start screen. It asks first if the map has unsaved changes.

## Where files are kept

The editor keeps everything it makes in one data folder.

| Platform | Folder |
|---|---|
| Windows | `%LOCALAPPDATA%\ss14-editor` (paste it into Explorer's address bar) |
| macOS | `~/Library/Application Support/ss14-editor` (in Finder, press Cmd+Shift+G and paste it) |
| Linux | `~/.local/share/ss14-editor`, or `$XDG_DATA_HOME/ss14-editor` if you set it |

| Inside it | What it holds |
|---|---|
| `forks/` | Downloaded forks, one folder each. Your own checkouts stay where they are. |
| `cache/` | Each fork's packed prototypes, baked textures and built engine side. You can delete it, but rebuilding an engine side takes a few minutes. |
| `settings.json` | Your forks, recent maps and favourites. |
| `prefabs/` | Your prefabs. |
| `avatars/`, `backdrops/` | Fork pictures for the start screen and painted backdrops. |
