# Peanuts Native for Linux ARM64 (AppImage)

An unofficial **Linux aarch64 build** of [Peanuts Native](https://github.com/igawa6/peanuts-native), packaged as a single AppImage with a gamepad-friendly launcher. It was made for and tested on the **AYN Odin 3** running a Linux distribution (Armada OS, Steam Game Mode), but it should run on other aarch64 Linux devices with a recent Mesa Vulkan driver.

Peanuts Native is a compatibility layer built on [nxnative](https://github.com/seedds/nxnative): the game's own ARM64 code runs natively on the device's CPU, Horizon's services are supplied by the host, NVN graphics are translated to Vulkan, and shaders are translated ahead of time to SPIR-V. All credit for that work goes to the upstream authors. This repository only shares a Linux build of it.

## What this build adds

- A **Linux arm64 host** (`nxlinux`) for the Android-oriented code base: Vulkan through the system driver (tested with Turnip / Mesa), audio through SDL3 / PulseAudio, H.264 movies through the system's FFmpeg (`libavcodec`).
- A **launcher with an Android-like UI** (Qt Quick), controllable with a gamepad: game list, per-game settings and environment rows, play time, builds.
- **Building games on the device**: the launcher runs the same packer as the Android app (code rewrite + shader library) from a dump folder or a `.nup` package.
- **Steam integration**: "Add to Steam" creates a non-Steam shortcut with artwork that starts the game directly (`--play <title ID>`), so games run from Steam Game Mode.
- Dying Light: Platinum Edition profile fix (`dual_want.tsv`): the atmosphere pass blends with a second color source; without the dual-source shader variants, lit interiors rendered black.

## Requirements

- Linux on **aarch64** (ARM64) with a recent Mesa Vulkan driver. Tested only on the AYN Odin 3 (Snapdragon 8 Elite, Adreno 830, Turnip).
- About 1 GB of free space for the app's working tree, plus space for each game's build.
- **Your own game dumps.** Nothing copyrighted is included: no games, firmware, keys or Nintendo code. Only use games you own and dumped yourself.

## Install and run

1. Download `Peanuts_Native-0.1.10-aarch64.AppImage` from the [Releases](../../releases) page.
2. Make it executable and start it:

   ```bash
   chmod +x Peanuts_Native-0.1.10-aarch64.AppImage
   ./Peanuts_Native-0.1.10-aarch64.AppImage
   ```

3. In the launcher, point it at the folder with your game dumps, build a game, then play it or add it to Steam.

Command-line options:

| Option | What it does |
|---|---|
| `--play <title ID>` | starts that game directly and exits with it (what the Steam shortcuts use) |
| `--build <title ID>` | builds (or updates) that game's pack without opening the UI |

The launcher keeps its data in `~/Applications/PeanutsNative` (settings, saves under `data/<title ID>/save`, logs).

## Known limitations

- Only games with an upstream profile can be built; see the upstream [games list](https://github.com/igawa6/peanuts-native#games).
- No AAC decoder on Linux: some games' movies play without sound.
- Features of the Android app that are not ported: second screen / companion apps, users and Miis, amiibo, mods and cheats, the in-game panel, frame generation UI, app updates.
- Tested on one device. Other GPUs or drivers may need different per-game settings.

## License

MIT, as upstream. See [LICENSE](LICENSE). This is an unofficial build; it is not affiliated with or endorsed by the upstream authors or by Nintendo.
