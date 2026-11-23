# nnapp

Organize Swift projects into category folders and open them in Xcode or VS Code.

nnapp is a macOS command-line tool for keeping your apps and Swift packages organized and launching them from the terminal. Register projects once, then select them by name, shortcut, or an interactive picker.

This repository contains release builds and release notes only. Source code is not hosted here.

## Install

Requires macOS 15 or later and Homebrew. Install Xcode or VS Code to use the corresponding editor commands.

```sh
brew install nikolainobadi/nn/nnapp
```

## Get started

Choose an existing folder to hold your projects:

```sh
nnapp init
```

Follow the folder picker to select your root folder. nnapp creates four category folders inside it: `iOS`, `macOS`, `Multiplatform`, and `SwiftPackages`.

Register an existing Swift project:

```sh
nnapp add /path/to/MyApp
```

Replace `/path/to/MyApp` with your project folder. Choose a category and optionally give the project a shortcut. **Adding a project moves its folder into the selected category**, unless it is already there. Review the confirmation before continuing.

List your registered projects, then choose one to open:

```sh
nnapp list
nnapp open
```

`open` uses Xcode by default and also opens the project folder in the terminal. Xcode project detection prefers a `.xcworkspace`, then a `.xcodeproj`, then `Package.swift`.

## Everyday use

Pass a registered project name or shortcut to open it directly:

```sh
nnapp open MyApp
nnapp open MyApp --vscode
nnapp open MyApp --no-terminal
nnapp open MyApp --terminal
```

You can attach tags when registering a project with `nnapp add --tag work`. Use `nnapp open --tag work` to narrow the project picker, or `nnapp list --group-by tag` to browse by tag.

| Command | Purpose |
| --- | --- |
| `nnapp finder` | Open a registered project's folder in Finder. |
| `nnapp path` | Print and copy a project's folder path. |
| `nnapp remote` | Open a project's Git repository page in the browser. |
| `nnapp launch` | Open the Swift project in the current folder in Xcode, without opening a terminal. |

For available commands and options:

```sh
nnapp --help
nnapp add --help
nnapp open --help
```

## Releases

Builds and release notes for every version are on the [releases page](https://github.com/nikolainobadi/nnapp-releases/releases).
