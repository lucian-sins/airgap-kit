# airgap-kit

One folder with the portable binaries, offline installers and setup scripts I reach for when a machine makes installing things painful: no internet, a locked-down network, no admin rights, or a completely fresh box.

The folder is the archive. Git tracks only the index (`manifest.json`, `MANIFEST.md`, `checksums.txt`), never the binaries themselves.

## Layout

| Folder         | Holds                                                               |
| -------------- | ------------------------------------------------------------------- |
| `bin/`         | Portable single-file executables. No install, just run.             |
| `installers/`  | Full offline installers (exe, msi, msix, deb, rpm, pkg, dmg).       |
| `scripts/`     | Bootstrap and setup scripts (offline winget, dev toolchains, PATH). |
| `docs/`        | Notes, licenses, config templates that travel with the tools.       |

Generated files: `MANIFEST.md` (human-readable table) and `checksums.txt` (SHA-256 per file). Both come from `manifest.json` — edit entries through the tool, not by hand.

## Using it

On this machine Windows blocks `.ps1` scripts, so use `kit.cmd` (a one-line wrapper that runs `kit.ps1` with `-ExecutionPolicy Bypass`). Where scripts are allowed, `.\kit.ps1` works the same way.

```powershell
.\kit.cmd add <path-to-file> [-Category portable|installer|script|doc] [-Name <tool>] [-Version <v>]
                             [-Platform windows-x64] [-Source <url>] [-License <spdx>] [-Notes '...'] [-Force]
.\kit.cmd list                    # show the index
.\kit.cmd verify                  # re-hash every file, report OK / MISSING / MISMATCH
.\kit.cmd remove <name-or-file>   # forget an entry and delete its file from the kit
.\kit.cmd export <folder>         # copy the whole kit (no .git) to a USB drive or share, then verify it
.\kit.cmd path -Status            # is bin\ on my user PATH?
.\kit.cmd path -Install           # add bin\ to my user PATH (no admin needed)
.\kit.cmd path -Remove            # take it off again
```

- Category is guessed from the extension if you leave it out (`.msi/.msix/.exe/.deb/...` → `installer`, anything else → `portable`).
- `add` copies the file into the kit, so the original stays where it was.
- Same filename twice: `add` refuses unless you pass `-Force`, which replaces the file and its entry.

## In a closed environment

1. Copy the whole `airgap-kit` folder to a USB stick beforehand, or run `.\kit.cmd export E:\` from this machine.
2. On the locked-down machine: `.\kit.cmd verify` — proves the trip didn't corrupt anything.
3. Portable tools: `.\kit.cmd path -Install` puts `bin\` on the user PATH without admin; open a new terminal and they work.
4. Installers: run them from `installers\` like any downloaded setup.
5. If even `.cmd` is blocked: `powershell -ExecutionPolicy Bypass -File .\kit.ps1 verify`.

## Candidates (not in the kit yet)

- Search and text: ripgrep, fd, fzf, jq, yq, bat, sd, busybox
- Files and network: 7-Zip, Sysinternals Suite, curl, wget, rclone, Rufus
- Runtimes and toolchains: Node LTS zip, Python embeddable, Git for Windows portable, Zig, Go, Rust (offline components)
- Offline installers: VC++ redistributables, .NET Desktop Runtime, DirectX, drivers, browser offline installers (not the small web installers)
- Bootstrap scripts: offline winget/Chocolatey package bundles, WSL distro import, PATH setup

## What does not belong here

Secrets, license keys, personal files, and things that only work online anyway (web installers, tiny downloaders).
