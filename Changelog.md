# Changelog

All notable changes to Apple2Forge are listed here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Documentation

- [Docs index](Documentation-Index)
- [Wiki home](https://github.com/roto31/Apple2Forge/wiki)

## [Unreleased]

### Added
- `tools/25_check_t1.sh APP.app`: boots a T1 app's own emulator and disk without a window on the Apple ][+ and reports whether the disk starts, using the same rules as the library's compatibility check (exit 0 boots, 1 does not, 2 can't check). Measured results for 10 disks are in [Make a Mac app from your disk](Make-a-Mac-App-from-Your-Disk#results-so-far).

### Docs
- New guide: [Make a Mac app from your disk](Make-a-Mac-App-from-Your-Disk). It covers requirements, step-by-step commands, what each gate checks, the boot check, limits (Apple ][+ only, one disk, read-only, ROM needed on every Mac), troubleshooting, and the Number Munchers-only T2 path.
- New page: [Credits](Credits). It credits the Asimov Apple II archive, the folder the library downloads from (<https://mirrors.apple2.org.za/ftp.apple.asimov.net/images/educational/>) on the APPLE2.ORG.ZA mirror, the original publishers (MECC, Scholastic, Sunburst and others), and the software Apple2Forge builds on. It's linked from the README, library, legal and notices pages, and the wiki footer.
- Corrected the description of the disk-to-app tools. They are not "standalone": a T1 app needs your own Apple II+ ROM installed on the Mac that runs it. T1 emulates the Apple ][+ only and has been tested end to end with Number Munchers only. T2 works for Number Munchers v1.3 only. See [Make a Mac app from your disk](Make-a-Mac-App-from-Your-Disk).

## [0.1.0] - 2026-10-11

First public release.

### Added
- **Library menu** with about 1,200 educational titles in ten subjects: Math, History, Social Studies, Science, Geography, Health, Arts, Writing, Literature and Reading. See [Educational library](Educational-Library).
- **Library ▸ Download Educational Library…** downloads about 2,300 disk images (about 330 MB), builds the catalog, and test-boots every title to find the machine it needs. You can pick the default folder or your own, and Apple2Forge remembers the choice. Starting a stopped download again resumes it.
- **Library ▸ Change Library Location…**, **Show Library in Finder** and **Rebuild Catalog**.
- Multi-disk titles start with all disks in place (side A in drive 1, side B in drive 2). The **Disk** menu inserts and ejects sides while the game runs. See [Disk swapping](Disk-Swapping).
- Enhanced Apple //e emulation (128K, 65C02, 80 columns) for titles that need it. Other titles run on an Apple ][+ with a 16K Language Card.
- Display keys F3–F6 (hi-res colour modes, phosphor persistence) and a joystick mode on F7. See [Playing games](Playing-Games).
- Command-line modes: `--dump-menu`, `--print-library`, `--set-library=DIR`, `--download-to=DIR`, `--print-launch=ID`. See [Command-line tools](Command-Line-Tools#apple2forge-command-line-modes).
- Developer tools that wrap an Apple ][+ disk image you own into a Mac app (T1, emulator wrap; needs your own ROM installed to run; tested end to end with Number Munchers), and a recompiled "T2-hybrid" build for Number Munchers v1.3 only. See [Command-line tools](Command-Line-Tools).

### Fixed
- Up and Down arrows work on the Apple ][+ as well as the //e. They send Ctrl-K and Ctrl-J, which II+ games such as Number Munchers read as up and down.
- The Library and Disk menus stay usable while a game window is selected.
- Disk images saved in ProDOS sector order boot correctly instead of scrambled.
- 65C02 decimal-mode `ADC`/`SBC` set the N and Z flags correctly, so ProDOS 8 2.x starts on the //e.

### Known issues
- Disks are write-protected: progress, scores and student records are not saved. See [FAQ](FAQ).
- Some titles don't boot on either machine. Those with no boot sector are greyed out; the others are still offered on the Apple ][+. See [Troubleshooting](Troubleshooting).
- If the game window is brought forward through its Dock icon or the app switcher, the menu bar may show no menus. Click the Apple2Forge window to get them back.
- The bundled emulator contains Apple's 256-byte Disk II boot PROM and a 2 KB Apple ][ text font adapted from the character-generator ROM, both from upstream apple2tc. See [third-party notices](Third-Party-Notices#apple-firmware).
- The app is ad-hoc signed, not notarized: see [first launch](Getting-Started#first-launch).

[Unreleased]: https://github.com/roto31/Apple2Forge/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/roto31/Apple2Forge/releases/tag/v0.1.0
