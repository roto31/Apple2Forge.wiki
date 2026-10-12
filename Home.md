# Apple2Forge

Apple2Forge is a macOS app that plays Apple II educational software without any emulator setup. Pick a title from the **Library** menu and it starts on the right machine, an Apple ][+ or an enhanced Apple //e, with all of its disks already in the drives.

- About 1,200 educational titles from the [Asimov Apple II archive](Credits#educational-software), downloaded from its [educational folder](https://mirrors.apple2.org.za/ftp.apple.asimov.net/images/educational/) on the APPLE2.ORG.ZA mirror, and sorted into Math, History, Social Studies, Science, Geography, Health, Arts, Writing, Literature and Reading.
- Multi-disk titles start with side A in drive 1 and side B in drive 2. The **Disk** menu swaps sides while the game runs.
- Each title is test-booted after download, so it starts on the machine it needs. Titles that need 128K run on an emulated Apple //e.
- For developers: command-line tools that wrap an Apple ][+ disk image you own (140K `.dsk`, `.do` or `.po`) into a Mac app that runs it in the built-in emulator. The app needs your own Apple II+ ROM installed on the Mac that runs it. Tested end to end with Number Munchers; a recompiled build (T2) exists for Number Munchers only. See [Make a Mac app from your disk](Make-a-Mac-App-from-Your-Disk).

> **No Apple system ROMs or games are included.** Apple2Forge downloads disk images only when you ask it to, and you install the Apple II ROMs yourself. The bundled emulator does contain two small pieces of Apple-derived firmware data from upstream apple2tc: the Disk II boot PROM and the Apple ][ text font. See [third-party notices](Third-Party-Notices#apple-firmware). Use only software and ROMs you are entitled to use. See [Legal and ROMs](Legal-and-ROMs).

## Quick start

1. Download `Apple2Forge-<version>-macOS.zip` from [Releases](https://github.com/roto31/Apple2Forge/releases), unzip it and move `Apple2Forge.app` to Applications. The first launch needs one extra step, because the app is not notarized: see [Getting started](Getting-Started#first-launch).
2. Install the Apple II ROMs: see [Installing ROMs](Installing-ROMs).
3. Choose **Library ▸ Download Educational Library…**, then **Use Default Location** or **Choose Location…**.
4. Choose a title from the **Library** menu.

## Documentation

| Guide | What it covers |
|---|---|
| [Getting started](Getting-Started) | Requirements, installing the app, first launch |
| [Installing ROMs](Installing-ROMs) | Which ROM files are needed and where they go |
| [Educational library](Educational-Library) | Downloading, choosing a location, subjects, the catalog |
| [Playing games](Playing-Games) | Keyboard map, joystick mode, display keys, menus during play |
| [Disk swapping](Disk-Swapping) | Multi-disk titles and the Disk menu |
| [Building from source](Building-from-Source) | Toolchain, emulator build, app build |
| [Command-line tools](Command-Line-Tools) | Every script |
| [Make a Mac app from your disk](Make-a-Mac-App-from-Your-Disk) | Wrapping an Apple ][+ disk you own into a Mac app: steps, boot check, limits, results |
| [Architecture](Architecture) | Components, processes, files and folders |
| [Signal flow](Signal-Flow) | Diagrams of launch, keyboard, disk swap, focus and pipelines |
| [Troubleshooting](Troubleshooting) | Error messages and what to do |
| [FAQ](FAQ) | Common questions |
| [Credits](Credits) | The Asimov archive and mirror the games come from, their publishers, and the software Apple2Forge builds on |

The same guides are in the [wiki](https://github.com/roto31/Apple2Forge/wiki). Changes are listed in the [changelog](Changelog).

## Licence

Apple2Forge is MIT-licensed: see [LICENSE](https://github.com/roto31/Apple2Forge/blob/main/LICENSE). It builds on [apple2tc](https://github.com/tmikov/apple2tc) (MIT) and sokol (zlib); see [third-party notices](Third-Party-Notices). Apple, Apple II and Apple //e are trademarks of Apple Inc. This project is not affiliated with Apple.
