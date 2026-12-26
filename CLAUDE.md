# MecDrive

The project instructions are in [AGENTS.md](AGENTS.md) and apply to Claude in full.

@AGENTS.md

## Claude Code only

- The `mecdrive` skill (in `.claude/skills/mecdrive/`) teaches how to download from Google Drive with `mecdrive-cli`. Use it when the person asks to download, list or check a Drive folder.
- Large downloads take longer than 2 minutes: run `mecdrive-cli download` in the background and follow it through the `progress` lines.
- Before editing `ui/app.js` or the `.rs` files, close any `MecDrive.exe` running from this folder, otherwise copying the new exe fails.
