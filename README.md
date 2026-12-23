# Awesome A2VERA [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of **Apple II VERA / A2VERA** resources — hardware, emulators, games, converters, and tools for bringing the VERA (Versatile Embedded Retro Adapter) FPGA video & sound card to the Apple II family.

VERA is the FPGA graphics and sound system designed by Frank van den Hoef for the Commander X16, featuring tile and bitmap modes up to 256 colors, 128 hardware sprites, and a 16-voice PSG + PCM audio engine. With the **A2VERA** adapter card, the Apple II, II+, //e, and IIgs can drive a real VERA card alongside an on-board Yamaha YM2151 / OPM2151 FM synthesis chip in Slot 2 or Slot 4 — powering a growing ecosystem of emulators, demos, development tools, and arcade-grade game ports.

The A2VERA concept and emulator integration were initially pioneered by Michael Morrison, as presented in his [KansasFest 2026 Session](https://www.youtube.com/watch?v=XbqqLpzCAD4).

## Contents

- [Hardware](#hardware)
- [Emulators](#emulators)
- [Games](#games)
- [Converters & Compilers](#converters--compilers)
- [Tools, Demos & Utilities](#tools-demos--utilities)
- [Documentation](#documentation)
- [Talks, Videos & Media Coverage](#talks-videos--media-coverage)
- [Credits](#credits)
- [Contributing](#contributing)

## Hardware

- [A2VERA — Lectronz (Wavicle)](https://lectronz.com/products/a2vera-apple-ii-vera-video-card-with-fm-audio) — Apple II adapter board (II, II+, //e, IIgs) for the VERA video card with FM audio (also available on [Tindie](https://www.tindie.com/products/wavicle/a2vera-apple-ii-vera-video-card-with-fm-audio/)).
- [Open VERA Module](https://ifilot.github.io/open-vera-module/) — Community-maintained open-source fork of the VERA module, offering KiCad hardware designs, FPGA bitstream firmware, and testing tools for understanding or building VERA cards.
- [OPM2151 Drop-in Replacement for YM2151 — Lectronz (Wavicle)](https://lectronz.com/products/opm2151-drop-in-replacement-for-ym2151) — Pin-compatible, cycle-accurate FPGA replacement for the vintage Yamaha YM2151 FM-synthesis chip, included with the A2VERA kit (also on [Tindie](https://www.tindie.com/products/wavicle/opm2151-drop-in-replacement-for-ym2151/)).
- [VERA 8-Bit Video Card — Tindie (Wavicle)](https://www.tindie.com/products/wavicle/vera-8-bit-video-card/) — The VERA video module itself, featuring dual video outputs and SPI SD card interface.
- [VERA Module](https://github.com/fvdhoef/vera-module) — The original VERA FPGA module design by Frank van den Hoef.
- [VERA Module RBL-A2](https://github.com/gianlucarenzi/Vera-Module-RBL-A2) — Open-source Apple II slot card combining an iCE40UP5K VERA FPGA with an ESP32-S3 for slot bus handling and a 256 KB Slinky-compatible ProDOS RAM disk (`/SLINKY`) with boot ROM (pre-production W.I.P.; companion [VERA-HDMI-Expansion](https://github.com/gianlucarenzi/Vera-HDMI-Expansion) available).
- [VeraBridge](https://github.com/ifilot/VeraBridge) — Arduino Mega-based hardware driver and standalone smoke-test rig for VERA modules; tests VRAM readback, display modes, sprites, tile scrolling, PSG audio, and SPI SD card reading over an 8-bit parallel bus without requiring a host computer.

## Emulators

- [a2emu-vera](https://github.com/sandlbn/a2emu-vera) — Lightweight C/SDL2 Apple ][+ / //e emulator (based on Reinette II plus) with A2VERA video, PSG/PCM, SPI SD card, `ymfm` YM2151 FM audio, and a headless `a2run` test runner; actively extended in [gianlucarenzi/a2emu-vera](https://github.com/gianlucarenzi/a2emu-vera) with RBL-A2 card support, `/DEVICE SELECT` YM2151 mapping, VERAQD QuickDraw engine (`--veraqd`), AppleMouse II, RamWorks III / RAM2E II (up to 8 MB), No-Slot Clock, and the `a2fs` SDK.
- [Apple2TS](https://github.com/ct6502/apple2ts) — **World's first A2VERA emulator (browser)**; modern Apple II / IIgs emulator ([PR #545](https://github.com/ct6502/apple2ts/pull/545)) in TypeScript featuring comprehensive VERA card emulation on Slot 2 (`$C200`) and Slot 4 (`$C400`), real-time VERA Monitor debugger with auto-open on video start ([PR #395](https://github.com/ct6502/apple2ts/pull/395), [PR #553](https://github.com/ct6502/apple2ts/pull/553)), automated slot URL parameters ([PR #415](https://github.com/ct6502/apple2ts/pull/415), [PR #451](https://github.com/ct6502/apple2ts/pull/451)), rendering performance boosts ([PR #469](https://github.com/ct6502/apple2ts/pull/469), [PR #529](https://github.com/ct6502/apple2ts/pull/529), [PR #535](https://github.com/ct6502/apple2ts/pull/535)), native VERA SPI SD card mounting with animated drive UI ([PR #472](https://github.com/ct6502/apple2ts/pull/472)), and Yamaha YM2151 / OPM2151 FM audio synthesis with slot audio settings and audio-clock CPU scheduling ([PR #528](https://github.com/ct6502/apple2ts/pull/528), [PR #530](https://github.com/ct6502/apple2ts/pull/530), [PR #534](https://github.com/ct6502/apple2ts/pull/534)).
- [AppleWin (anomixer fork)](https://github.com/anomixer/AppleWin) — **World's first A2VERA emulator (Windows EXE, single monitor)**; Windows emulator fork with native-speed VERA and Yamaha YM2151 / OPM2151 FM chip emulation on Slot 2 and Slot 4, running VERA graphics and authentic Commander X16-grade audio (PSG + PCM + FM) smoothly at 60 FPS.
- [microM8](https://paleotronic.com/software/microm8/) — Cross-platform Apple II / IIgs emulator with built-in A2VERA card emulation (added in the [Nov 2026 release](https://paleotronic.com/software/microm8/release-notes/)), supporting 640×480 VERA video, PSG/PCM audio, YM2151 FM synthesis, and virtual SD card mounting.

## Games

- [Alter Ego (Apple II + VERA)](https://github.com/anomixer/alter-ego) — Port of the NES homebrew platform game ([web player](https://anomixer.github.io/alter-ego/)) with all 26 levels, VERA tile and sprite graphics, and both streamed PSG and live FamiTone audio versions; featured in Apple2TS New Releases ([PR #537](https://github.com/ct6502/apple2ts/pull/537)).
- [cx16-othello (VERA)](https://github.com/anomixer/cx16-othello-vera) — Apple II + VERA port of the venerable Othello (reversi) game, featuring mouse click support for menu and font options, and YM2151 FM / PCM soundtrack options.
- [Freegemas (Apple //e VERA)](https://github.com/anomixer/freegemas) — Apple //e port of the open-source Bejeweled-style game ([web player](https://anomixer.github.io/freegemas/)), with 320×240 graphics, VERA hardware-sprite gems, keyboard and mouse controls (supports direct mouse operation in VERA Monitor [PR #491](https://github.com/ct6502/apple2ts/pull/491)), and PSG music / PCM effects; featured in Apple2TS New Releases ([PR #537](https://github.com/ct6502/apple2ts/pull/537)).
- [Mine Rescue (H.E.R.O.)](https://github.com/anomixer/x16-hero-vera) — Apple II + VERA port of the Activision classic, featuring smooth multi-directional scrolling tilemaps, dynamic multi-frame sprites, authentic PSG sound effects, and dual PSG / YM2151 FM soundtrack options; featured in Apple2TS New Releases ([PR #500](https://github.com/ct6502/apple2ts/pull/500)).
- [Time Pilot (VERA)](https://github.com/anomixer/Time-Pilot) — Full port of Konami's 1982 arcade classic to Apple II + VERA ([web player](https://anomixer.github.io/Time-Pilot/)): dual-slot support, 128 hardware sprites with 32-way rotation, VRAM-streamed PCM/PSG audio, and zero-disk runtime; featured in Apple2TS New Releases ([PR #445](https://github.com/ct6502/apple2ts/pull/445)).

## Converters & Compilers

- [aloevera](https://github.com/yeastplume/aloevera) — Command-line graphical asset processing pipeline in Rust that converts modern images into VERA-ready tilesets, tilemaps, sprites, and bitmaps for ca65 assembly or raw binary output.
- [gimp-vera-tileset-plugin](https://github.com/jestin/gimp-vera-tileset-plugin) — GIMP plugin to export indexed images into VERA-compatible tileset and palette binaries.
- [Prog8](https://github.com/irmen/prog8) — A structured, high-level programming language and compiler targeting 6502/65C02 systems. Features first-class support for VERA registers and VeraFX hardware acceleration, making it an excellent development environment for A2VERA software.
- [smb1transpiler](https://github.com/fletto2/smb1transpiler) — Rebuild the Apple II + VERA port of Super Mario Bros. from your own NES and SNES ROMs using standard C compilers; contains no copyrighted Nintendo assets.
- [tmx2vera](https://github.com/jestin/tmx2vera) — Command-line tool that converts Tiled `.tmx` maps into binary tile layers and collision maps directly loadable into VERA VRAM.

## Tools, Demos & Utilities

- [a2d-vera](https://github.com/anomixer/a2d-vera) — Apple II DeskTop (A2DeskTop) VERA integration ([web launcher](https://anomixer.github.io/a2d-vera/)): includes `vera-mirror` (mirrors the 560×192 DHGR desktop onto VERA's 640×480 VGA output as a second display) and `vera-sd` (boots DeskTop 1.5 with the resident VeraSD ProDOS driver to mount the VERA SD card as a 32 MiB volume).
- [a2vera](https://github.com/misterblack1/a2vera) — 6502 assembly test routines and diagnostics suite for driving the VERA module on a real Apple II, including SD-DIAG, SD-HIRES, and SD-SLIDES.
- [BEVERAGE](https://github.com/anomixer/beverage) — All-in-one 32 MB bootable ProDOS compilation (*BEyond VERA Gaming Experience*, [web launcher](https://anomixer.github.io/beverage/)) bundling 11 A2VERA games, music players, demos, and utilities behind an animated Theme Park launcher with clock-synced `DAY`/`NIGHT` themes, stereo PSG music, mouse/keyboard controls, a built-in Wiki About viewer, and automatic return-to-launcher on app exit.
- [Furnace](https://github.com/tildearrow/furnace) — Multi-system chiptune tracker with first-class native support for both the VERA 16-channel PSG and the YM2151 / OPM2151 FM synthesis chips (Commander X16 / cross-platform VERA tool).
- [veramusic](https://github.com/anomixer/veramusic) — Apple II VERA audio suite ([web launcher](https://anomixer.github.io/veramusic/)): includes a 6-track PSG + 8 kHz PCM jukebox, floppy VRAM preload player, and `melodius.hdv` (a 94-track ZSM/ZCM streaming player). Automatically detects both the VERA card and FM chip on Slot 2 or Slot 4 to unleash full Commander X16-grade audio (PSG + PCM + FM).
- [verasdtool](https://github.com/anomixer/verasdtool) — VERA SD toolkit ([web launcher](https://anomixer.github.io/verasdtool/)) with a hex sector editor, an Apple2TS-compatible FAT32 formatter, and an optimized resident ProDOS block driver for raw volumes up to 32 MiB and A2DeskTop. Its FAT32 file client remains preliminary and is not a ProDOS filesystem driver.
- [veratest](https://github.com/anomixer/veratest) — Comprehensive graphics and sound test suite ([web launcher](https://anomixer.github.io/veratest/)) for real Apple II hardware, AppleWin, and Apple2TS. Includes `veratest.po` (7-in-1 flagship interactive test suite with Mode 7, sprites, text modes, and FM+PSG chiptunes) and `slideshow.hdv` (32 MB 375-image 256-color slideshow), featuring dynamic auto-detection for both the VERA card and FM chip in Slot 2 or Slot 4.
- [ZSound](https://github.com/ZeroByteOrg/zsound) — Standardized audio engine and toolset for VERA PSG, PCM, and YM2151 FM audio, defining the streaming `.ZSM` music format (Commander X16 audio framework).

## Documentation

- [Understanding VERA (BoxLambda)](https://epsilon537.github.io/boxlambda/understanding-vera/) — Deep dive into the VERA architecture: VRAM block layout, scanline rendering pipeline, palette and sprite generation, and the iCE40 UltraPlus 5K FPGA implementation.
- [VERA Programmer's Reference](https://github.com/X16Community/x16-docs/blob/master/VERA%20Programmer's%20Reference.md) — The official and authoritative technical reference covering VERA register maps, video layers, sprite attributes, PSG audio, and SPI controllers.

## Talks, Videos & Media Coverage

- [Apple2Games.com — Apple 2 Emulators](https://apple2games.com/wiki/Apple_2_Emulators.html) — Community wiki overview highlighting A2VERA capabilities and listing the AppleWin VERA fork.
- [KansasFest 2026 Session Recording](https://www.youtube.com/watch?v=XbqqLpzCAD4) — A2VERA presentation by Michael Morrison detailing the hardware concept, architecture, and live software demos.

## Credits

- **Adrian Black ([@misterblack1](https://github.com/misterblack1))** — Creator of the `a2vera` hardware test and diagnostic suite (SD-DIAG, SD-HIRES, SD-SLIDES).
- **David Murray (The 8-Bit Guy)** — Creator and visionary of the Commander X16 project.
- **Frank van den Hoef ([@fvdhoef](https://github.com/fvdhoef))** — Creator and hardware designer of the VERA FPGA system.
- **Joe "Wavicle" Burks ([@jburks](https://github.com/jburks))** — Hardware designer and creator of the A2VERA adapter board and OPM2151 FM module.
- **Michael Morrison ([@code-bythepound](https://github.com/code-bythepound))** — Initiator of the A2VERA emulator project; creator of the VERA TypeScript core port for Apple II emulation in Apple2TS.
- **Michael Steil ([@mist64](https://github.com/mist64))** — Creator of the Commander X16 emulator and architecture.

## Contributing

Contributions are welcome! If you have built or found an A2VERA-related project — hardware, emulator support, game port, demo, converter, or utility — please open a pull request or issue to add it to this list.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
