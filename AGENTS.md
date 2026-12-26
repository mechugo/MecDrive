# MecDrive: guide for agents

MecDrive is a Windows app (Tauri v2 + Rust) that downloads Google Drive folders and files exactly as they are, using rclone as the engine. There is also a command line, `mecdrive-cli.exe`, with the same rules.

The GitHub repository is [mechugo/MecDrive](https://github.com/mechugo/MecDrive).

## Rules that must never be broken

- Never overwrite or delete anything in the destination. Only `rclone copyto` / `operations/copyfile` with `--ignore-existing`; never `sync` or `move`. The only removal allowed is rclone's own temporary files `<file>.<8 characters>.partial` (`clean_partials` in `main.rs`).
- A file that already exists with the same size is skipped. With a different size it is a conflict: report it and leave it alone.
- No personal data or secrets in the repository. `data/` (Google token in `rclone.conf`, history, settings) and `bin/` stay out of git. Never log or print the token.
- Drive access is read-only (`scope=drive.readonly`). Do not ask for a broader scope.
- Name cleanup for Windows exists in two places and must stay identical: `cleanSeg` in `ui/app.js` and `clean_segment` in `src-tauri/src/shared.rs`.

## Where things are

| Path | What it is |
| --- | --- |
| `src-tauri/src/main.rs` | Tauri commands: starts `rclone rcd` on 127.0.0.1 with a random password, forwards rc calls, disk, login, update, language (`set_lang`) |
| `src-tauri/src/bin/mecdrive-cli.rs` | Command line (one `rclone copyto` per file) |
| `src-tauri/src/shared.rs` | Shared by both: data folder, Drive API queries, name cleanup, Job Object, message language (`tr`, `set_portuguese`) |
| `ui/index.html`, `ui/app.js` | Interface and download queue. The app's download logic lives in `app.js` |
| `ui/i18n.js` | Interface text: `window.MD_I18N.en` (primary) and `.pt` |
| `ui/i18n-<code>.js` | The other languages: `es`, `fr`, `de`, `it`, `ja`, `ko`, `ru`, `zh` |
| `tools/` | `get-rclone.ps1`, `make-portable.ps1` and the test scripts `cdp.js` / `rc.js` |
| `docs/` | Logo, the README hero image and its source (`hero.html`) |
| `README.md`, `README.pt-BR.md` | README in English and in Portuguese; keep both in step |

Data folder: `data\` next to the exe if it exists (portable and development), otherwise `%APPDATA%\MecDrive` (installed).

## Build

```
powershell -ExecutionPolicy Bypass -File tools\get-rclone.ps1   # once: downloads bin\rclone.exe and checks its SHA256
cd src-tauri
cargo build --release                                           # MecDrive.exe and mecdrive-cli.exe
npx @tauri-apps/cli@2 build                                     # NSIS installer
cd ..
powershell -ExecutionPolicy Bypass -File tools\make-portable.ps1
```

`tauri.conf.json` lists `bin/rclone.exe` and `target/release/mecdrive-cli.exe` as resources, so both must exist before `cargo build` (in a fresh clone, run `cargo build --release --bin mecdrive-cli` first). To test from the project root, copy `target\release\MecDrive.exe` and `mecdrive-cli.exe` to the root; close the app first, the exe is locked while it runs.

There are no automated tests. Check `node --check ui/app.js` and a clean build with no warnings.

## Testing the app without touching the desktop

Open the app with the WebView2 debugging port and drive the window by script:

```
$env:WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS='--remote-debugging-port=9333'; Start-Process .\MecDrive.exe
node tools/cdp.js 9333 eval "DD.S.phase"
node tools/cdp.js 9333 evalfile path\script.js
node tools/cdp.js 9333 shot print.png
node tools/cdp.js 9333 drag 530,560 530,230      # real mouse: press, drag and release
node tools/cdp.js 9333 key z ctrl
```

`window.DD` exposes the state (`DD.S`) and the main functions (`addLinks`, `startDownload`, `togglePause`, `cancelDownload`, `setView`, `setZoom`). Always download to a temporary folder, never to someone's real working folder.

## Using MecDrive to download something

Prefer the command line with `--json`:

```
mecdrive-cli status --json
mecdrive-cli list "<link>" --json
mecdrive-cli download "<link>" --dest "<full path>" --dry-run --json
mecdrive-cli download "<link>" --dest "<full path>" --json
```

- Run `--dry-run` first and show the plan to the person when the download is large or the destination already has files.
- Exit codes: `0` all good, `2` some error or size conflict, `1` wrong usage or not signed in.
- If not signed in, ask the person to run `mecdrive-cli login` (it opens their browser). Never sign in for them.
- `--only <text>` filters by part of the path and can be repeated. `--keep-root`, `--subfolder`, `--prefix`, `--suffix` and `--transfers` work as in the app.

## Conventions

- The interface is multilingual. All user-visible text goes through `ui/i18n.js` (`en` is primary, `pt` second) and `ui/i18n-<code>.js` for `es`, `fr`, `de`, `it`, `ja`, `ko`, `ru`, `zh`. A new key must be added to all 10 tables. `app.js` reads text as `L.key` or `L.key(args)`, where `L` is English plus the chosen language; the language is `S.cfg.lang` (default: the system language, English if unsupported), and changing it reloads the window.
- `index.html` gets its text from `data-i18n`, `data-i18n-html`, `data-i18n-title`, `data-i18n-ph` and `data-i18n-aria` attributes, filled by `applyLang()` in `app.js`. Keep the English text in the HTML as the fallback.
- Rust messages use `shared::tr(pt, en)`. The app sets the language through `set_lang`; the CLI uses Portuguese when the Windows UI language is Portuguese, English otherwise.
- Code comments stay in Brazilian Portuguese.
- Interface: neutral graphite, a single accent color, spacing on a 4 px grid, no glows or gradients. Window buttons follow the Windows standard. The app's actions live in the menu that opens when you click the name.
- Version in `src-tauri/Cargo.toml` and `src-tauri/tauri.conf.json`. A GitHub release on `mechugo/MecDrive` with the tag `vX.Y.Z` is what the in-app update notice reads.
