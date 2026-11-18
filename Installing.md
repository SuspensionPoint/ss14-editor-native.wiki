# Installing

Download the zip for your computer from the [Releases](https://github.com/SuspensionPoint/ss14-editor-native/releases) page.

| Platform | Package |
|---|---|
| Windows | `ss14-editor-windows-x64-<version>.zip` |
| macOS, Apple silicon (M1 and later) | `ss14-editor-macos-arm64-<version>.zip` |
| macOS, Intel | `ss14-editor-macos-x64-<version>.zip` |
| Linux (experimental) | `ss14-editor-linux-x64-<version>.zip` |

## What else you need

- The [.NET 10 SDK](https://dotnet.microsoft.com/download). The editor runs on the .NET 10 runtime, which comes with the SDK. The SDK builds an engine side for your fork's code, and nearly every fork needs one the first time you open it.
- [git](https://git-scm.com). The editor uses it to download forks and to build engine sides.

Keep the unzipped folder whole. The `src` and `patches` folders next to the program are what it builds engine sides from.

## Windows

Unzip the folder and run `ss14-editor.exe` or `start.cmd`.

The build isn't signed, so SmartScreen may say "Windows protected your PC". Click **More info**, then **Run anyway**.

## macOS

Unzip the folder. The build isn't signed, so macOS blocks it until you clear its quarantine flag. Open Terminal, type `cd `, drag the unzipped folder onto the Terminal window, press Return, then run:

```
xattr -dr com.apple.quarantine .
./start.sh
```

The `xattr` line is needed once. After that, `./start.sh` is enough.

## Linux

Unzip the folder and run `./start.sh`. The Linux build is new and few people have tried it yet, so please [report](https://github.com/SuspensionPoint/ss14-editor-native/issues) anything that breaks.

## Updating

Unzip the new release into a new folder and use that one. The new version finds your forks, settings, favourites, prefabs and cache, because they live in the editor's data folder. See [where files are kept](First-run-and-forks#where-files-are-kept).
