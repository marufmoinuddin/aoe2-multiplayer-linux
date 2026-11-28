# Age of Empires II × Voobly on Linux

An interactive, single-file installer that sets up the **classic** (original 1999/2000) Age of Empires II and **Voobly** for online multiplayer on Linux — without touching your system Wine, your existing game files, or anything outside your user directory.

It works on both **x86_64** (native) and **ARM64**. Every route uses the same **Wine 10.0 amd64-wow64** runner (32-bit games run through Wine's WoW64 layer; on x86_64 no 32-bit Linux runtime is needed) against **one shared `win64` prefix** under `~/.local/share/aoe2-multiplayer-linux/`. On ARM64 you choose the emulator at startup — **FEX** or **Box64**. That means one game setup, one Voobly install, one DirectPlay install, one state file — and you can switch emulators at any time just by rerunning the installer and picking the other route. Only the wrappers, launchers and the route audit are re-pinned to the selected emulator.

> Use only with game files and installers you trust and are licensed to use. Wine is **not** a security sandbox.

## Quick install

**Linux** (any distro; no clone needed):

```bash
curl -fsSL https://raw.githubusercontent.com/marufmoinuddin/aoe2-multiplayer-linux/main/install_aoe2_voobly.py | python3
```

**Android / Termux** (after installing the [Termux:X11](https://github.com/termux/termux-x11/releases) app):

```bash
pkg update && pkg upgrade -y && pkg install -y curl && curl -fsSL -o install.sh https://raw.githubusercontent.com/marufmoinuddin/aoe2-multiplayer-linux/main/termux/install_aoe2_voobly_termux.sh && bash install.sh
```

Both are interactive and resumable; the Termux installer is saved as `install.sh`
first, and prompts work even though the Linux one arrives via a pipe.
More options (verbose mode, emulator route, GPU mode, DirectDraw renderer) are below.

## What it does

The installer walks you through 8 stages:

1. **Choose installation paths** — your existing AoE II directory, the Voobly setup `.exe`, and a dedicated Wine prefix. It verifies the game contains the original i386 `empires2.exe`/`age2.exe` and `age2_x1.exe` (HD/DE versions are rejected).
2. **Preflight** — detects the CPU architecture, checks for FEX/Box64 on ARM64 (offering to install the emulator package), and offers to install missing helper packages (`cabextract`, `unzip`, `icoutils`, …) via your package manager.
3. **Wine runner** — downloads a pinned **Wine 10.0 amd64-wow64** build (Kron4ek, SHA256-verified) into the shared workspace, then rewrites the two format strings that make `wineserver` keep its socket directory in `/tmp` (unwritable on Android) so it uses `<prefix>/.wine-srv-<uid>/` instead — the same behaviour upstream compiles in for `__ANDROID__`. Previously downloaded archives (including from older layouts) are reused, never re-downloaded. The emulated **x86_64 `libgcc_s.so.1`** that Wine's `ntdll.so` requires (Box64 does not wrap it and Fedora ships no x86_64 libraries) is provisioned from a pinned AlmaLinux 9 `libgcc` RPM, SHA256-verified and extracted user-locally into `x64libs/` — no sudo, no system changes. If compatible libraries are already present (e.g. from `box64-bundle-x86-libs.sh`), nothing is downloaded.
4. **Shared win64 prefix** — creates (or reuses) the `win64` prefix used by both emulators and verifies 32-bit Windows execution works.
5. **Game exposure** — maps your *existing* game directory (not a copy) to the first free Wine drive letter, with an optional full backup before Voobly can patch it.
6. **DirectPlay and Visual C++ runtimes** — installs native DirectPlay DLLs plus `vcrun2010` and `vcrun2022` via a commit-pinned Winetricks. DirectPlay is required for multiplayer; Voobly ships both VC++ redistributables and its bundled copies hang under Wine, so pre-installing them makes those steps skip.
7. **Voobly, game registration + launchers** — runs the Voobly installer (or reuses an existing `voobly.exe`), places the game launcher at `<game>/age2_x1/age2_x1.exe`, copies `language_x1*.dll` to the game root, writes the DirectPlay/Microsoft Games keys, and creates runner-pinned launchers and menu entries. Voobly therefore recognises the game on first launch — no Game Diagnostics run needed.
8. **Final checks** — offers visual smoke tests of AoK, Conquerors, and Voobly, then writes a machine-readable summary.

## Requirements

- Linux with a graphical session (X11 or Wayland/XWayland)
- Python **3.12+**
- Internet access (Wine build, Winetricks, Voobly installer)
- **x86_64** CPU, or **ARM64** with either [FEX-Emu](https://github.com/FEX-Emu/FEX) (`sudo dnf install fex-emu fex-emu-rootfs-fedora` — not the unrelated `fex` package) or [Box64](https://github.com/ptitSeb/box64) (`sudo dnf install box64`) installed
- 64-bit Linux libraries for Wine. No 32-bit runtime is needed on x86_64: the installer uses Wine 10's WoW64 build (a true 32-bit x86 host still needs its distro's 32-bit runtime)
- Helper tools: `cabextract`, `unzip`, `icoutils` (`wrestool`, `icotool`), `curl`, `sha256sum`, `sed`, `timeout` — the installer offers to install the first three for you
- **Your own copies of:**
  - the original Age of Empires II: The Age of Kings + The Conquerors (with data files)
  - the Voobly setup executable (e.g. `~/Downloads/voobly.exe`)

## Usage

Local checkout:

```bash
./install_aoe2_voobly.py            # interactive
./install_aoe2_voobly.py --verbose  # also print every command and its output
```

Direct from GitHub (see **Quick install** above) with options:

```bash
curl -fsSL https://raw.githubusercontent.com/marufmoinuddin/aoe2-multiplayer-linux/main/install_aoe2_voobly.py | python3 - --route box64 --verbose
```

When run this way the installer reopens `/dev/tty` for its prompts, so the interactive questions keep working. The same one-liner works for the uninstaller (`…/uninstall_aoe2_voobly.py | python3`).

Run it as your normal desktop user — **not** with `root` or `sudo`. It is interactive: it prompts for paths and confirmations at each stage, and resumes safely if you rerun it (completed stages are detected and skipped). Add `-v`/`--verbose` to echo each command and its captured output on the console as the stages run (everything is always written to the log file as well).

**Re-running over an existing installation:** nothing that is already present is re-downloaded or recreated — the verified runner, cached archives, DirectPlay setup, and installed Voobly are all reused. If an existing installation is detected (prefix, state, or runner), the installer lists it and asks whether to **replace** it; the default is to keep and reuse it. Replacing stops any running processes for that prefix, removes the prefix and its state (offering to close apps first if any are running), and keeps the verified runner and downloads so only the missing pieces are fetched again.

**Switching between FEX and Box64:** just rerun and pick the other emulator. The prefix, runner, Voobly, DirectPlay and state are shared, so nothing is reinstalled; the installer reports the switch, stops the previous emulator's processes on that prefix, re-pins the wrappers and launchers, and removes stale menu entries. Previous layouts (`aoe2-voobly`, `routes/wow64`) are adopted in place on first run, so the runner and prefix are not re-downloaded or recreated.

**Backups are opt-in:** neither the game directory nor the Wine prefix is copied unless you answer yes to the backup question (default: no).

## What you get

Everything lives directly under `~/.local/share/aoe2-multiplayer-linux/`:

| Item | Location |
|---|---|
| Wine prefix (win64, shared by FEX and Box64) | `~/.local/share/aoe2-multiplayer-linux/prefix/` |
| Wine runner | `~/.local/share/aoe2-multiplayer-linux/runners/wine-10.0-amd64-wow64/` |
| box64 (FEX stays system-provided) | `~/.local/share/aoe2-multiplayer-linux/translator/box64` |
| Box64 x86_64 startup libraries | `~/.local/share/aoe2-multiplayer-linux/translator/x64libs/` |
| Launchers (`play-aok`, `play-aoe2`, `play-voobly`) | `~/.local/share/aoe2-multiplayer-linux/bin/` |
| Desktop menu entries | `~/.local/share/applications/aoe2-voobly-*.desktop` |
| Port-conflict helper | `~/.local/share/aoe2-multiplayer-linux/tools/clear-directplay-conflict.sh` |
| Logs & JSON summary | `~/.local/share/aoe2-multiplayer-linux/logs/` |
| Downloads cache | `~/.cache/aoe2-multiplayer-linux/` |

Your original game directory and system Wine installation are never replaced.

## After installing — Voobly setup

The installer registers the game with DirectPlay and the Microsoft Games key
(`age2_x1\age2_x1.exe`, `language_x1*.dll`, `Path`, `Launcher`, `EXE Path`,
`Version`), so **Voobly finds it on first launch without running Game
Diagnostics**. It places the launcher at `<game>/age2_x1/age2_x1.exe` (Voobly
requires that exact directory) and moves a stray root `age2_x1.exe` aside as a
backup.

1. Launch **Voobly** — the Conquerors game should already be listed.
2. Optional: let Voobly apply its supported patch (v1.5 RC) — don't import guessed CD keys.
3. Room settings: **32-bit color, windowed mode, no virtual desktop**; the Conquerors launcher already passes `-nostartup`.
4. Play a real two-player match, then back up the working prefix and game directory.

If Voobly still reports the game as missing, run Game Diagnostics once; it
should now pass every check and confirm the DirectPlay keys.

## Android (Termux)

An Android port lives in [termux/](termux/) — a Bash installer for Termux +
Termux:X11 that keeps the same layout (Hangover Wine for ARM64 with the FEX
wow64 module, one shared `win64` prefix, Winetricks DirectPlay, Voobly and the
`aoe2-voobly` launcher). Pass options to `install.sh`:

```bash
pkg update && pkg upgrade -y && pkg install -y curl && curl -fsSL -o install.sh https://raw.githubusercontent.com/marufmoinuddin/aoe2-multiplayer-linux/main/termux/install_aoe2_voobly_termux.sh && bash install.sh --directplay
```

Local checkout: `bash termux/install_aoe2_voobly_termux.sh`.

See `bash termux/install_aoe2_voobly_termux.sh --help` for the option list
(game folder, game mode, prefix, resolution, DirectPlay) and the on-device
steps. The installer is resumable: rerunning it skips completed stages. Windows
are freely resizable by default; see **Troubleshooting** for the fixed-size
`--res WxH` option. To remove the installation, see **Uninstalling → Termux**.

## Uninstalling

```bash
./uninstall_aoe2_voobly.py                  # interactive
./uninstall_aoe2_voobly.py --dry-run        # show what would be removed, delete nothing
./uninstall_aoe2_voobly.py --purge-backups  # also remove the game directory backups
./uninstall_aoe2_voobly.py --purge-legacy   # also remove the previous aoe2-voobly data
```

Or straight from GitHub:

```bash
curl -fsSL https://raw.githubusercontent.com/marufmoinuddin/aoe2-multiplayer-linux/main/uninstall_aoe2_voobly.py | python3
```

The uninstaller shows a full inventory (prefix, runner, `translator/box64`, launchers, desktop entries, icons, state, logs, caches, backups) with sizes and asks for confirmation before removing anything. It also offers to stop any running Wine processes belonging to the prefix first — it never kills them silently.

**Removed:** everything the installer created, all of it under `~/.local/share/aoe2-multiplayer-linux/`, `~/.cache/aoe2-multiplayer-linux/`, plus the `aoe2-voobly-*` desktop entries and icons.

**Never removed:**
- your original game directory
- the Voobly setup executable (and any `voobly.exe` outside the prefix)
- system Wine, shared `~/.local/share/applications` and icon directories (only `aoe2-voobly-*` files are deleted)

Game directory backups (`<game dir>.backup-<timestamp>`) and any leftover `~/.local/share/aoe2-voobly` data from the previous layout are **kept by default** — confirm the extra prompts or pass `--purge-backups` / `--purge-legacy` to remove them. Re-running the installer afterwards starts from scratch.

### Termux

```bash
bash termux/uninstall_aoe2_voobly_termux.sh                   # interactive
bash termux/uninstall_aoe2_voobly_termux.sh --dry-run         # show what would be removed
bash termux/uninstall_aoe2_voobly_termux.sh --purge-backups   # also remove game-dir backups
```

It shows an inventory first, stops the prefix's Wine processes and — in
`--game-mode root` — unmounts the bind mount **before** deleting anything, then
removes the Wine prefix, `~/.local/share/aoe2-fex/` and the
`$PREFIX/bin/aoe2-voobly` command.

**Never removed:** your game folder (including the `~/aoe2` copy made by
`--game-mode copy`), the Voobly setup `.exe`, and the Termux packages
(`hangover-wine`, `termux-x11-nightly`, `pulseaudio`, ...).

Game-directory backups are kept unless you pass `--purge-backups`.

## Troubleshooting

**Multiplayer drops back to the connection screen.** A stale DirectPlay helper is likely holding port **47624**. The launchers clear it automatically before starting; to do it manually:

```bash
~/.local/share/aoe2-multiplayer-linux/tools/clear-directplay-conflict.sh
```

Never kill *every* `dplaysvr.exe`, and don't change DirectPlay settings repeatedly — a helper owning port 47624 during a match is normal.

**Where are the logs?** Every run writes a timestamped log plus a `*-summary.json` report to `~/.local/share/aoe2-multiplayer-linux/logs/`. Failed runs print the log path.

**Wayland-only session.** Wine may need a working XWayland, or its Wayland driver configured.

**Termux window size.** By default the game and Voobly open in a **normal,
freely resizable** window (`AOE_RES=none`) — resize it in Termux:X11 to any
size you like. A fixed size is opt-in: `--res WxH` runs them inside a Wine
*virtual desktop* (`/desktop=…,WxH`), which is why that window refuses to
resize.

```bash
bash install.sh --res 1920x1080     # fixed 1920x1080 virtual desktop
bash install.sh --res none          # free, resizable window (default)
```

The saved value is re-read on every launch, so you can switch without rerunning:

```bash
sed -i 's/^AOE_RES=.*/AOE_RES=none/' ~/.local/share/aoe2-fex/state.env
AOE_RES=1920x1080 aoe2-voobly aoe2   # one run only
```

Installs created by an older script always forced a virtual desktop; rerun once
with `--res none` to regenerate the launcher before using `AOE_RES=none`.

**Launcher and port 47624.** Launching always force-frees the port first: the
launcher terminates whatever of yours is holding TCP/UDP 47624 (a leftover
`dplaysvr.exe` and, if the socket survives, this prefix's `wineserver`) and then
starts — no prompts. Inspect only with
`~/.local/share/aoe2-multiplayer-linux/tools/clear-directplay-conflict.sh --check`.

**The game crashes when launched directly.** Voobly copies `anticheat2.dll`, `age.dll` and `vooblynat2.dll` into `age2_x1`; `anticheat2.dll` expects globals that only the Voobly client sets, so it dereferences NULL when loaded standalone. `play-aoe2` (Linux) and `aoe2-voobly aoe2` (Termux) now disable `anticheat2` and `vooblynat2` only. `age.dll` is Voobly's UserPatch loader and stays enabled. `play-voobly` keeps all of them for online play.

**`play-aoe2 -v 1.6` (or `-v 1.5`) still looks like plain Age of Kings / no new civs.** The launcher only wires the data set: it symlinks `Voobly Mods/AOC/Data Mods/vX Game Data` next to the game and rewrites `<path>` in `age2_x1.xml` (game root and `age2_x1/`), so UserPatch loads the right data. The patch itself is not shipped by Voobly: its client injects `userpatch.dll` at runtime, so a game exe that was never patched (`age2_x1.exe` has an empty `.patch` section and does not import `userpatch.dll`) still runs as stock Conquerors 1.0c. Install UserPatch once (`SetupAoC.exe`, 1.5 or 1.6) into the game folder; after that, `age2_x1/save-per-user.txt` exists and `-v 1.5` / `-v 1.6` switch data. Voobly keeps its own injected patch, so online play is unaffected.

**Voobly crashes immediately on entering a lobby.** Voobly's `lobby.dll` runs a VMware anti-VM probe (`in eax,dx` on port `0x5658`). On bare metal that privileged instruction raises `#GP`, which its own SEH handler catches; Wine's new WoW64 does not forward the 32-bit `#GP` to that handler (Wine bug 59834 class), so the process dies with an access violation and then a stack overflow. The installer NOPs that single byte (`ED`→`90`) and keeps a `lobby.dll.bak-<stamp>` backup; rerun the installer after a Voobly update. `--no-voobly-antivm-patch` (Linux) or `--no-antivm-patch` (Termux) skips the patch; restore the `.bak` file to undo it. This only disables the VM check, not Voobly's game anticheat.

**Voobly setup stays on "Installing Visual C++ 2010" (or 2015-2022).** Voobly runs its own bundled redistributables, which hang under Wine. Stage 6 installs `vcrun2010` and `vcrun2022` first (and writes the `…\VisualStudio\10.0\VC\VCRedist\x86\Installed` keys for 2010), after which Voobly's steps are skipped or exit immediately. If you used an older version, rerun the installer; or in the prefix run `winetricks vcrun2010` and `winetricks vcrun2022` before starting the Voobly setup again.

**DirectPlay install fails with an archive.org error.** Winetricks fetches the
Feb 2010 DirectX redist from a single web.archive.org snapshot that often returns
503/404. The installer pre-seeds that file from mirrors (same SHA256 as
winetricks) and retries 3 times. If it still fails, place
`directx_feb2010_redist.exe` (SHA256 `f6d191e8…caaa1e93f`) into
`~/.cache/aoe2-multiplayer-linux/xdg/winetricks/directx9/` and rerun.

## Notes

- The installer uses a lock file, so only one run can proceed at a time.
- The Wine archive and the Box64 route's `libgcc` RPM are SHA256-pinned and verified before use; Winetricks is pinned to a specific commit.
- Downloads and state stay in your user's XDG data/cache directories; nothing is installed system-wide except the optional helper packages you approve.
