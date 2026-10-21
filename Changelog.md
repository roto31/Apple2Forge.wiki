# Changelog

All notable changes to this project (the native conversion toolkit and the bundled Apple2Forge app) are listed here. Version numbers are Apple2Forge's. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Documentation

- [Docs index](Documentation-Index)
- [Wiki home](https://github.com/roto31/Apple2Forge/wiki)

## [Unreleased]

## [0.7.0] - 2026-10-20

First run now installs Python for you: on a Mac without Apple's Command Line Tools, Apple2Forge offers to install them before the ROM and library steps.

### Added
- **Install Apple's Command Line Tools?** at first run, when Python is missing and the ROM download or library download needs it. Apple2Forge opens Apple's installer and continues by itself once the tools are installed; **Continue Without** skips it. See [Getting started](Getting-Started#first-run-setup-command-line-tools-roms-and-library).

### Changed
- **Download and Install** (ROMs) and **Library ▸ Download Educational Library…** offer the same install instead of stopping with "python3 is missing".

### Known limitations
- Not yet run on macOS 13 to 26: the minimum versions are checked on each binary's build record.
- Not yet run on an Intel Mac; the Intel code was tested under Rosetta only.

## [0.6.0] - 2026-10-19

Apple's Disk II boot ROM and character ROM are no longer built into the app: they come from files you install, like the system ROMs.

### Added
- Two more files in the ROM folder: `disk2-p5.rom`, the Disk II boot ROM that every title needs to boot its disk, and `apple2plus-video.rom`, the Apple ][+ character ROM (optional). **Download and Install** and `tools/05_fetch_rom.sh` fetch both. If you finished setup with an earlier version, Apple2Forge asks once for the boot ROM. See [Installing ROMs](Installing-ROMs#which-files).
- Without the Apple ][+ character ROM, Apple ][+ text uses a font drawn for Apple2Forge.

### Security
- **No Apple firmware in the app any more.** Up to 0.5.0 the bundled emulator contained the Disk II boot ROM and the Apple ][+ character ROM; both now come from files you install. See [Third-party notices](Third-Party-Notices#apple-firmware).

### Known limitations
- Not yet run on macOS 13 to 26: the minimum versions are checked on each binary's build record.
- Not yet run on an Intel Mac; the Intel code was tested under Rosetta only.

## [0.5.0] - 2026-10-18

Favorites, lesson plans and saved places; a new app icon and Liquid Glass controls on macOS 26; and games start again on macOS 14 to 26.

### Added
- **Favorites and Recents** menus, a **Manage Favorites** window, and lesson plans you can export and import (`.a2lesson`); importing replaces Favorites and lists any titles your library doesn't have. See [Favorites and Recents](Apple2Forge-App#favorites-and-recents) and [Lesson plans](Apple2Forge-App#lesson-plans).
- **Saved places:** the game window's Save button, plus automatic saves when you close the window or quit. Starting a saved title again offers **Resume**, **Start Over** or **Cancel**. See [Saved places](Apple2Forge-App#saved-places).
- Game windows show the machine model and use Apple II case colours.
- **App icon:** a glowing floppy disk on an anvil over the six classic stripes, with Light, Dark, Clear and Tinted styles on macOS 26. See [Apple2Forge — Appearance](Apple2Forge-App#appearance).

### Changed
- **Liquid Glass on macOS 26:** buttons, the Library banner, the Build tab's drop highlight and the model badge use Liquid Glass, while windows keep the beige Apple II look. macOS 14 and 15 look as before. See [Apple2Forge — Appearance](Apple2Forge-App#appearance).

### Fixed
- **Games wouldn't start on macOS 14 to 26** in 0.4.0: the bundled emulator required macOS 27. The emulator and the T1 and T2-hybrid apps now run on macOS 13 or later, and Apple2Forge on macOS 14 or later, as documented in [Getting started — requirements](Getting-Started#requirements).

### Build
- The emulator and T2 engine builds target macOS 13, and new gates fail any build whose binaries need a newer macOS than declared. See [Building from source](Building-from-Source#prerequisites).
- New `tools/62_build_icon.sh` compiles the app icon; `tools/60_build_app.sh` runs it, so building the app now needs Xcode 26 or later. See [Building from source](Building-from-Source#4-tools60_build_appsh).

### Known limitations
- Saved places resume only on the Apple ][+; titles that need the //e always start from the title disk.
- The macOS 13 target was checked on each binary's build record, and the release was tested on macOS 27; it hasn't yet been run on macOS 13 to 26 or on an Intel Mac.

## [0.4.0] - 2026-10-11

Apple2Forge now runs on Intel Macs as well as Apple silicon, and it's signed and notarized, so it opens without the Privacy & Security step.

### Added
- **Intel support.** Apple2Forge.app, its emulator, and the T1 and T2-hybrid apps the toolkit builds are universal binaries (arm64 + x86_64). The Intel half was tested under Rosetta on Apple silicon. See [Getting started — requirements](Getting-Started#requirements) and [FAQ](FAQ#does-it-run-on-an-intel-mac).
- **First-run setup:** Apple2Forge can download and install ROMs on first launch, or you can choose your own files. It can also download the educational library to the default folder; if you skip that step, the Library tab reminds you with **Download Now…**. See [Getting started](Getting-Started#first-run-setup-command-line-tools-roms-and-library) and [Installing ROMs](Installing-ROMs#option-1-first-launch-in-apple2forge).
- T1 apps can bundle every disk and side of a title, pick Apple ][+ or enhanced //e automatically, and swap disks from a **Disk** menu. See [Make a Mac app from your disk](Make-a-Mac-App-from-Your-Disk), [Playing games — T1 disk menu](Playing-Games#changing-disks-in-a-t1-app), and [Apple2Forge — Build tab](Apple2Forge-App#build-a-disk).

### Security
- The release is signed with a Developer ID (hardened runtime, secure timestamp) and notarized by Apple, with the ticket stapled. The first launch no longer needs **Open Anyway**. See [First launch](Getting-Started#first-launch).

### Build
- `tools/15_build_a2emu_norom.sh`, `tools/50_recompile.sh`, `tools/60_build_app.sh` build universal binaries and fail if a slice is missing; `tools/20_wrap_t1.sh` and `tools/55_wrap_t2.sh` refuse a non-universal engine. `tools/00_setup.sh` accepts Intel Macs and refuses a Rosetta shell. See [Building from source](Building-from-Source#prerequisites).
- New `tools/65_sign_notarize.sh`: Developer ID signing, notarization, stapling and the release zip, for builders with their own certificate. See [Building from source](Building-from-Source#5-tools65_sign_notarizesh-optional).

### Known limitations
- Not yet run on an Intel Mac; only under Rosetta.
- T1 and T2-hybrid apps the toolkit builds are still ad-hoc signed; a copy moved to another Mac needs the [first-launch steps](Getting-Started#first-launch).
- Releases are about twice as large (two architectures).

## [0.3.0] - 2026-10-11

A cleaner picture by default, buttons over the game, and a new Settings window that can install your ROMs.

### Added
- **Smooth picture, now the default.** Sharp, evenly scaled pixels and solid hi-res colours, worked out from the rules in Apple's *Apple //e Technical Reference Manual*. **Classic** keeps the earlier picture, with the colour fringes of a monitor. F3 now cycles smooth, colour, colour (140-pixel), monochrome and monochrome (140-pixel). See [Playing games](Playing-Games#display-style).
- **Buttons over the game:** Restart, Joystick, Picture, Sound and Full screen. They appear when the mouse moves over the game and fade a few seconds later. They never take your typing away from the game. Restart needs two clicks and isn't shown in T2 apps. See [Playing games](Playing-Games#buttons-over-the-game).
- **Settings tabs:** Picture, Sound, Machine, Controls and Build. Sound off, Fast (5×) speed and Start in joystick mode apply when a title starts. See [Apple2Forge](Apple2Forge-App#settings).
- **ROM picker** on the Machine tab. A chosen file is checked by size and by the Monitor's ID bytes before it's copied in. Files matching Apple's original chips are named by part number. The file it replaces is kept in a backup folder, and **Restore Previous** puts it back. An original (unenhanced) //e or a //c ROM is refused. See [Installing ROMs](Installing-ROMs#option-4-in-settings).
- **[Technical references](Technical-References):** the Apple manuals and firmware the emulation was checked against, with page numbers, and two places where the emulator differs from the manuals.
- Emulator options `--display=smooth|classic` and `--controls=fade|always|hidden`. T1 and T2 apps accept both. See [Command-line tools](Command-Line-Tools#the-emulator-a2emu).

### Changed
- Settings moved from one long page into tabs. The project folder, the ROM builds use, and the builds folder are on the **Build** tab.

### Docs
- New FAQ entries ("Why do the games look sharper than a real Apple II?", "How do I know the emulation is accurate?") and a troubleshooting entry for a blurry, striped or fringed picture.
- [Building from source](Building-from-Source) lists the two new emulator patches.
- The Settings screenshot now shows the Machine tab.

### Known limitations
- Restart boots the disks the title started with. After a **Disk** menu swap, the Disk menu still shows the swapped disk; choose it again to put it back in. See [Playing games](Playing-Games#buttons-over-the-game).

## [0.2.0] - 2026-10-11

The repository now holds the whole project: the [native conversion toolkit](Native-Conversion-Toolkit), and [Apple2Forge](Apple2Forge-App), documented as the app bundled with it. The public history was squashed into one commit; the v0.1.0 tag still points at the first release.

### Added
- **Build tab** in Apple2Forge. Drop `.dsk`, `.do`, `.po` or `.nib` images on it, or on the app icon, and each disk runs through Analyze → Wrap (T1) → Package, one disk at a time. Each stage shows PASS, FAIL or SKIPPED with its log.
  - A compatibility report gives the tier reached, the reasons it isn't higher, whether T2 is possible, and next steps.
  - **Export T1 App…** copies the built app.
  - **Try T2** runs Capture → Coverage → Recompile (T2) for profiled disks (Number Munchers v1.3 4am crack, about 9 minutes).
  - **Cancel** stops a build and its child processes.
  - It needs a source checkout of this repository, chosen in Settings. See [Apple2Forge: Build tab](Apple2Forge-App#build-tab).
- **Record Coverage…** and **Replay** (`tools/45_record.sh`): play a disk in a window and save the keys and the code that ran, then check that a replay runs exactly the same code. See [Command-line tools](Command-Line-Tools#recording-your-own-play-session).
- **Settings** (project folder, ROM files, builds folder, apple2tc commit) and a first-run **setup check** that runs `tools/00_setup.sh` and lists each gate and missing file with its fix.
- Command-line modes `--build=DISK [--t2]`, `--project=DIR`, `--builds-dir=DIR`, `--drop=PATH` and `--quit-after-build=S`. See [Command-line tools](Command-Line-Tools#apple2forge-command-line-modes).
- `tools/t2/profiles.json`: the disks T2 is attempted for, matched by SHA-256.
- `tools/60_build_app.sh --release`: distribution build with no project path recorded and debug symbols stripped. It fails if a local path is found in the bundle.
- `tools/25_check_t1.sh APP.app`: boots a T1 app's own emulator and disk without a window on the Apple ][+ and reports whether the disk starts. It uses the same rules as the library's compatibility check (exit 0 boots, 1 does not, 2 can't check). Measured results for 11 disks are in [Make a Mac app from your disk](Make-a-Mac-App-from-Your-Disk#results-so-far).
- `tests/stage6_build_gate.sh`: the Build tab's gate, B1–B11.

### Changed
- Apple2Forge opens on the **Build** tab. The Library tab and **Library** menu work as before.
- Docs reorganised around the two parts of the project:
  - New: [Native conversion toolkit](Native-Conversion-Toolkit), with the Number Munchers case study and its measured results, and [Apple2Forge](Apple2Forge-App).
  - New sections: the Build tab in [Architecture](Architecture), [Signal flow](Signal-Flow#build-tab) and [Troubleshooting](Troubleshooting#build-tab), and [Using the Build tab instead](Make-a-Mac-App-from-Your-Disk#using-the-build-tab-instead).
  - New wiki pages: Native Conversion Toolkit and Apple2Forge App.
- Screenshots of the app's UI in the README, [Apple2Forge](Apple2Forge-App), [Getting started](Getting-Started), [Educational library](Educational-Library), [Disk swapping](Disk-Swapping) and [Make a Mac app from your disk](Make-a-Mac-App-from-Your-Disk), and the same pages in the wiki. They cover:
  - the Build tab setup check and build reports
  - Settings
  - the Library tab, Library menu, download location alert and download progress
  - the Disk menu

  They show the app only, no game screens.

### Fixed
- Settings listed the ROM-free emulator under **Apple II ROM** as a "12288 bytes" ROM file. The section now shows only the two Apple II+ ROM files.

### Security
- The 0.1.0 app's binary contained the build Mac's source-folder path (a user name and folder names; no credentials) in its debug symbols. 0.2.0 is built with `--release`, which strips them and checks for local paths.

### Docs
- New guide: [Make a Mac app from your disk](Make-a-Mac-App-from-Your-Disk). It covers requirements, step-by-step commands, what each gate checks, the boot check, limits (Apple ][+ only, one disk, read-only, ROM needed on every Mac), troubleshooting, and the Number Munchers-only T2 path.
- New page: [Credits](Credits). It credits the Asimov Apple II archive, the folder the library downloads from (<https://mirrors.apple2.org.za/ftp.apple.asimov.net/images/educational/>) on the APPLE2.ORG.ZA mirror, the original publishers (MECC, Scholastic, Sunburst and others), and the software Apple2Forge builds on. It's linked from the README, library, legal and notices pages, and the wiki footer.
- Corrected the description of the disk-to-app tools. They are not "standalone": a T1 app needs your own Apple II+ ROM installed on the Mac that runs it. T1 emulates the Apple ][+ only and has been tested end to end with Number Munchers only. T2 works for Number Munchers v1.3 only. See [Make a Mac app from your disk](Make-a-Mac-App-from-Your-Disk).
- Corrected the system requirements. The release is arm64 (Apple silicon) only, not "Apple silicon or Intel".

### Known issues
- The Build tab needs a source checkout of this repository. A downloaded app alone reports "project folder not found" there; the Library tab is unaffected.
- The in-window mouse drag wasn't automated in testing. The gate sends the same open-file event as a drop on the app icon.
- Disks are still write-protected, and the bundled emulator still contains the Disk II boot PROM and the text font ([notices](Third-Party-Notices#apple-firmware)).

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

[Unreleased]: https://github.com/roto31/Apple2Forge/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/roto31/Apple2Forge/releases/tag/v0.2.0
[0.1.0]: https://github.com/roto31/Apple2Forge/releases/tag/v0.1.0
