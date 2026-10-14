# apple2-native: Apple II disks to native Mac apps

This repository turns Apple II disk images into Mac apps. It has two parts:

| Part | What it is | Needs |
|---|---|---|
| **[Native conversion toolkit](Native-Conversion-Toolkit)** | Scripts in `tools/` that analyze a 140K disk image you own and wrap it into a Mac app. In a **T1** app, the original program runs in a built-in emulator. For MECC's *Number Munchers* v1.3, they also recompile the game's 6502 code to native code for Apple silicon and Intel (**T2-hybrid**) | A source checkout, the Xcode Command Line Tools, `cmake`, `python3`, and your own Apple II+ ROM |
| **[Apple2Forge](Apple2Forge-App)** (bundled app) | A Mac app with two tabs. **Library** downloads and plays about 1,200 Apple II educational titles. **Build** runs the toolkit on disk images you drag in | Library: the [release download](https://github.com/roto31/Apple2Forge/releases) and your ROMs. Build: a source checkout as well |

> **No Apple system ROMs or games are included.** Disk images are downloaded only when you ask, and you install the Apple II ROMs yourself. The bundled emulator does contain two small pieces of Apple-derived firmware data from upstream apple2tc: the Disk II boot PROM and the Apple ][ text font. See [third-party notices](Third-Party-Notices#apple-firmware). Use only software and ROMs you are entitled to use; apps built from your disks are for personal use. See [Legal and ROMs](Legal-and-ROMs).

## Native conversion toolkit

| Tier | What runs | Works for |
|---|---|---|
| **T1** | The original program, unchanged, in the patched `a2emu` emulator (Apple ][+, 64K) inside the app. The app loads your Apple II+ ROM at launch | Any 140K `.dsk`, `.do` or `.po` the analyzer supports. Tested end to end with Number Munchers; [boot-checked on 11 disks](Make-a-Mac-App-from-Your-Disk#results-so-far), 9 of which start |
| **T2-hybrid** | The game's 6502 code translated to C by [apple2tc](https://github.com/tmikov/apple2tc) and compiled natively, with a 6502 interpreter for anything not translated. No ROM needed | Number Munchers v1.3 (4am crack) only |

For Number Munchers, the T2-hybrid build matched the emulator frame for frame on 17 of 17 recorded play sessions (153,202 frames) and on 16 of 16 random-key sessions (472,305 frames). In those sessions, 99% or more of the instructions ran as native code. Stages, results and limits: [Native conversion toolkit](Native-Conversion-Toolkit). Step by step for your own disk: [Make a Mac app from your disk](Make-a-Mac-App-from-Your-Disk).

## Apple2Forge

Apple2Forge is a separate, self-contained app bundled with the project:

- **Library tab:** about 1,200 educational titles from the [Asimov Apple II archive](Credits#educational-software), downloaded from its [educational folder](https://mirrors.apple2.org.za/ftp.apple.asimov.net/images/educational/) on the APPLE2.ORG.ZA mirror. They're sorted into Math, History, Social Studies, Science, Geography, Health, Arts, Writing, Literature and Reading.
  - Each title is test-booted after download, so it starts on the machine it needs: an Apple ][+, or an enhanced Apple //e for 128K titles.
  - Multi-disk titles start with side A in drive 1 and side B in drive 2, and the **Disk** menu swaps sides while the game runs.
- **Build tab:** drop `.dsk`, `.do`, `.po` or `.nib` images to analyze them and build T1 apps. **Try T2** is offered for profiled disks, and **Record Coverage** saves your own play sessions.
  - Each disk gets a compatibility report that says which tier it reached and why not higher.
  - The tab runs the toolkit's scripts in a source checkout of this repository, which you choose in **Settings**. The download alone doesn't include them.

See [Apple2Forge](Apple2Forge-App).

| Library | Build |
|---|---|
| ![The Library menu with the Math submenu open](https://github.com/roto31/Apple2Forge/raw/main/docs/images/library-menu.png) | ![Build tab cards with compatibility reports](https://github.com/roto31/Apple2Forge/raw/main/docs/images/build-tab-reports.png) |

## Quick start

### Play the educational library

1. Download `Apple2Forge-<version>-macOS.zip` from [Releases](https://github.com/roto31/Apple2Forge/releases), unzip it and move `Apple2Forge.app` to Applications. From 0.4.0 the app is universal (Apple silicon and Intel), Developer ID signed and notarized, so it opens normally; older releases need one extra step: see [Getting started](Getting-Started#first-launch).
2. Install the Apple II ROMs: see [Installing ROMs](Installing-ROMs).
3. Choose **Library ▸ Download Educational Library…**, then **Use Default Location** or **Choose Location…**.
4. Choose a title from the **Library** menu.

### Turn your own disk into a Mac app

```bash
git clone https://github.com/roto31/Apple2Forge.git && cd Apple2Forge
tools/00_setup.sh && tools/05_fetch_rom.sh --install && tools/15_build_a2emu_norom.sh
tools/20_wrap_t1.sh "My Disk.dsk" --name "My Game"     # → work/my-disk/t1/My Game.app
tools/25_check_t1.sh "work/my-disk/t1/My Game.app"     # does the disk boot?
```

Or build the app with `tools/60_build_app.sh` and drop the disk on its **Build** tab. Details: [Make a Mac app from your disk](Make-a-Mac-App-from-Your-Disk).

## Documentation

| Guide | What it covers |
|---|---|
| [Native conversion toolkit](Native-Conversion-Toolkit) | Tiers, stages, the Number Munchers case study and its measured results, limits |
| [Apple2Forge](Apple2Forge-App) | The bundled app: Library and Build tabs, Settings, what needs a source checkout |
| [Getting started](Getting-Started) | Requirements, installing the app, first launch |
| [Installing ROMs](Installing-ROMs) | Which ROM files are needed and where they go |
| [Educational library](Educational-Library) | Downloading, choosing a location, subjects, the catalog |
| [Playing games](Playing-Games) | Keyboard map, joystick mode, display keys, menus during play |
| [Disk swapping](Disk-Swapping) | Multi-disk titles and the Disk menu |
| [Make a Mac app from your disk](Make-a-Mac-App-from-Your-Disk) | Wrapping an Apple ][+ disk you own into a Mac app: steps, boot check, limits, results |
| [Building from source](Building-from-Source) | Toolchain, emulator build, app build |
| [Command-line tools](Command-Line-Tools) | Every script, and the app's command-line modes |
| [Architecture](Architecture) | Components, processes, files and folders |
| [Signal flow](Signal-Flow) | Diagrams of launch, keyboard, disk swap, focus, the Build tab and the pipelines |
| [Technical references](Technical-References) | The Apple manuals and ROMs the emulator was checked against, with page numbers |
| [Troubleshooting](Troubleshooting) | Error messages and what to do |
| [FAQ](FAQ) | Common questions |
| [Credits](Credits) | The Asimov archive and mirror the games come from, their publishers, and the software this project builds on |

The same guides are in the [wiki](https://github.com/roto31/Apple2Forge/wiki). Changes are listed in the [changelog](Changelog).

## Licence

This project is MIT-licensed: see [LICENSE](https://github.com/roto31/Apple2Forge/blob/main/LICENSE). It builds on [apple2tc](https://github.com/tmikov/apple2tc) (MIT) and sokol (zlib); see [third-party notices](Third-Party-Notices). Apple, Apple II and Apple //e are trademarks of Apple Inc. This project is not affiliated with Apple.
