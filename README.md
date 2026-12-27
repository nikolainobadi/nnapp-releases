# nnapp

Organize Swift projects into category folders and open them in Xcode or VS Code.

nnapp is a macOS command-line tool for keeping your apps and Swift packages organized and launching them from the terminal. Register projects once, then select them by name, shortcut, or an interactive picker.

This repository contains release builds and release notes only. Source code is not hosted here.

## Install

Requires macOS 15 or later and Homebrew. Install Xcode or VS Code to use the corresponding editor commands.

```sh
brew install nikolainobadi/nn/nnapp
```

### Update

In interactive terminal sessions, Homebrew installations of nnapp check for newer minor and major releases in the background. After a successful command, nnapp may offer an update and runs Homebrew only after you confirm. In assume-yes mode, nnapp prints the upgrade command for you to run.

To update manually or retry a failed upgrade, run:

```sh
brew update && brew upgrade nikolainobadi/nn/nnapp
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

### Clone a project from GitHub

To register a project from GitHub, install the GitHub CLI with `brew install gh` and sign in with `gh auth login`.

After registering a clone, nnapp automatically installs npm packages in each folder with a `package.json` and no `node_modules` directory. It runs `npm ci` in folders with a `package-lock.json` and `npm install` in folders without one. It checks the repository root and up to three levels of subfolders, skipping hidden folders and `node_modules`. The `--no-plugins` flag does not skip npm installs.

`nnapp open` runs the same installs only when it clones a missing project. If an install fails, nnapp continues with the remaining folders and shows a retry command for each failure. `nnapp open` still opens the project. If `npm ci` fails because `package-lock.json` is out of date, run `npm install` in the affected folder and commit the updated lockfile.

**After registration, nnapp automatically adds required marketplaces and installs missing Claude Code plugins enabled in the repository's `.claude/settings.json`.** Pass `--no-plugins` to skip both steps.

Run `nnapp clone owner/name` with the repository's owner and name, or run `nnapp clone` to choose from your repositories. The picker shows repositories pushed to in the past year. Use `nnapp clone --all` to include older ones. The picker skips repository names ending in `releases` or `marketplace` regardless of capitalization, even with `--all`. Pass the repository as `owner/name` to clone it directly.

Choose a category, then confirm registration. If you decline, nnapp moves the cloned folder to the Trash.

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
| `nnapp shortcut set` / `nnapp shortcut remove` | Set, replace, or clear a project's shortcut. |
| `nnapp link set` / `nnapp link remove` | Add a named link, update its URL, or remove it. |
| `nnapp tag add` / `nnapp tag remove` | Add or remove one or more tags on a registered project. |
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