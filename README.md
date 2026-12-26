<p align="center">
  <img src="docs/hero.png" alt="MecDrive: Google Drive folders, exactly as they are" width="100%">
</p>

# MecDrive

**English** · [Português](README.pt-BR.md)

A Windows app that downloads Google Drive folders and files **exactly as they are**: same names, same subfolders, no zip files and none of the split parts Google Drive creates for large downloads. Transfers are done by [rclone](https://rclone.org).

**[Download the latest version](https://github.com/mechugo/MecDrive/releases/latest)** · Windows 10/11, 64-bit

[Install](#install) · [Features](#features) · [Command line](#command-line) · [Build from source](#build-from-source) · [Privacy](#privacy)

## Install

| File | What it is |
| --- | --- |
| `MecDrive_x.y.z_x64-setup.exe` | Installer. Installs just for your user, no administrator needed. Data goes to `%APPDATA%\MecDrive`. |
| `MecDrive_x.y.z_portable.zip` | Portable. Unzip anywhere and open `MecDrive.exe`. Data stays in the `data` folder next to it. |

- The app is not code-signed yet, so Windows may show "Windows protected your PC" the first time. Click **More info › Run anyway**.
- It needs the WebView2 runtime, which Windows 10 and 11 already have.
- The first time, MecDrive asks you to sign in to Google in your browser. Access is **read-only**, and it is needed even for public folders.
- When a new version is out, an **Update** button appears at the top of the app: one click downloads it, a second one restarts already updated.

## Features

**Download without surprises**
- Paste one or several links (folders or single files). You see the whole tree with sizes and tick only what you want.
- **Never overwrites or deletes anything** in the destination. A file that already exists with the same size is skipped; one with a different size is reported and left alone.
- Picks up where it stopped if the app closes or the connection drops, and reopens with the same list, ticks, names and options.
- Restart a single video from scratch with one click. A file that stalls for 3 minutes is retried by itself.
- Shows the free space on the destination drive before you start, plus progress per file and overall, pause, cancel and history.

**Organize before downloading**
- Four ways to view: tree, list, grid, or browsing folder by folder like in Google Drive.
- Several links at once, each one with its own color and number so you always know where a file comes from.
- Rename folders and files right in the list (only the name on disk changes, never the Drive).
- Create folders and drag videos and folders (Drive ones too) wherever you want, like in Windows Explorer. Right-click menu, and <kbd>Ctrl</kbd>+<kbd>Z</kbd> / <kbd>Ctrl</kbd>+<kbd>Y</kbd> to undo and redo.
- Saved destinations with a name, plus recent ones, to switch where files go with one click.
- Subfolder, prefix and suffix for names, keep each link in its own folder (on by default), simultaneous downloads.
- Characters Windows does not accept are replaced (a folder named `11/22/26` becomes `11-22-26`).
- Open any folder or video in Google Drive, or copy its link, from the list.

**Works with [Mec Encoder](https://github.com/mechugo/Mec-Encoder)** (optional): each video can go to Mec Encoder as soon as it finishes downloading, just queued or converted right away, with its own preset.

The interface comes in 10 languages: English, Portuguese, Spanish, French, German, Italian, Japanese, Korean, Russian and Chinese. It starts in the language of your system, or in English if yours is not on the list, and you can change it in **Settings**.

## Command line

`mecdrive-cli.exe` comes with the app (next to `MecDrive.exe`) and uses the same sign-in and the same rules.

```
mecdrive-cli status
mecdrive-cli list "https://drive.google.com/drive/folders/ID"
mecdrive-cli download "https://drive.google.com/drive/folders/ID" --dest "D:\Videos\RAW"
mecdrive-cli download "LINK" --dest "D:\Videos\RAW" --only Camera --dry-run
mecdrive-cli help
```

Options: `--subfolder`, `--prefix`, `--suffix`, `--keep-root`, `--only` (repeatable), `--transfers`, `--dry-run`.
With `--json`, every event is one JSON line (`plan`, `progress`, `file`, `done`), which makes it easy to use from scripts and from agents such as Claude Code. Exit codes: `0` all good, `2` some error or size conflict, `1` wrong usage or not signed in.

The repository includes a [CLAUDE.md](CLAUDE.md), an [AGENTS.md](AGENTS.md) and a Claude Code skill in [.claude/skills/mecdrive](.claude/skills/mecdrive/SKILL.md).

## Build from source

You need Rust (MSVC toolchain) and Node.js.

```
powershell -ExecutionPolicy Bypass -File tools\get-rclone.ps1
cd src-tauri
cargo build --release
npx @tauri-apps/cli@2 build
cd ..
powershell -ExecutionPolicy Bypass -File tools\make-portable.ps1
```

The first command downloads the official `rclone.exe` into `bin\` and checks its SHA256. `cargo build` creates `MecDrive.exe` and `mecdrive-cli.exe` in `src-tauri\target\release`, the Tauri command builds the installer in `src-tauri\target\release\bundle\nsis`, and the last one makes the portable zip in `dist\`.

| Path | What it is |
| --- | --- |
| `src-tauri/src/main.rs` | Starts `rclone rcd` on 127.0.0.1 with a random password, relays rc calls, disk operations, sign-in, updates |
| `src-tauri/src/bin/mecdrive-cli.rs` | Command line |
| `src-tauri/src/shared.rs` | Shared by both: data folder, Drive API, name cleanup |
| `ui/` | Interface and download queue (`app.js`), texts in `i18n*.js` |
| `tools/` | Build and test scripts |

## Privacy

- Google access is read-only (`drive.readonly`). The sign-in token stays on your PC, in `rclone.conf` inside the data folder, and is never sent anywhere else.
- MecDrive only talks to Google (to list and download) and to GitHub (to check for updates). No analytics, no account of ours.
- Updates are downloaded from this repository's releases and checked against the SHA256 that GitHub publishes before installing.

## Credits

Made by [@hugoeditor_](https://www.instagram.com/hugoeditor_). Transfers are done by [rclone](https://github.com/rclone/rclone) (MIT license), shipped unmodified. See [THIRD-PARTY.md](THIRD-PARTY.md).
