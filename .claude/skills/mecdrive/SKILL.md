---
name: mecdrive
description: Downloads, lists or checks Google Drive folders and files with mecdrive-cli, keeping names and subfolders and never overwriting anything. Use when the person pastes a Google Drive link and asks to download it, see what is inside, know its size, or check whether everything was already downloaded, in English or Portuguese (e.g. "download", "list", "check", "baixar", "baixa essa pasta", "ver o que tem", "quanto pesa", "conferir se já baixou tudo").
---

# MecDrive from the terminal

`mecdrive-cli.exe` sits at the project root (or in the folder where MecDrive was installed: `%LOCALAPPDATA%\MecDrive`). It uses the same sign-in as the app.

## Steps

1. Check the sign-in: `mecdrive-cli status --json`. If `logged_in` is `false`, ask the person to run `mecdrive-cli login` (it opens their browser). Do not try to sign in yourself.
2. See what the link contains: `mecdrive-cli list "<link>" --json`. It returns `name`, `kind`, `total_bytes` and `files` with `path` and `size`.
3. Agree on the destination with the person if they did not give one. It must be a full path.
4. Simulate: `mecdrive-cli download "<link>" --dest "<folder>" --dry-run --json`. The `plan` event shows what will be downloaded, what already exists and the size conflicts. If there are conflicts, say so before going on: those files will not be touched.
5. Download: the same command without `--dry-run`. If it is large, run it in the background and read the `progress` lines (`bytes`, `total_bytes`, `speed`, `eta_seconds`).
6. At the end, read the `done` event and tell the person: how many were downloaded, how many already existed, conflicts and errors, and the destination folder.

## Options

| Option | Effect |
| --- | --- |
| `--only <text>` | only files whose path contains the text; can be repeated |
| `--keep-root` | creates the link's root folder inside the destination |
| `--subfolder <name>` | creates this subfolder inside the destination |
| `--prefix`, `--suffix` | change file names; the suffix goes before the extension |
| `--transfers <n>` | simultaneous downloads, from 1 to 8 (default 4) |

Several links can go in the same command.

## Rules

- Never delete or replace files in the destination to "fix" a conflict. The person decides.
- Exit code `0` is success, `2` is an error or conflict, `1` is wrong usage or not signed in.
- Characters Windows does not accept are replaced in the final name (`11/22/26` becomes `11-22-26`), so the path on disk may differ from the name in Drive. Use the `dst` of the events, not the `src`.
- If Google answers that the download quota was exceeded, there is nothing to do but wait; say so instead of retrying in a loop.
- Reply to the person in the language they wrote in.
