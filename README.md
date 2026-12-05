# CentiDragon Upgrader v1.1

**One cartridge, seven machines for the Dragon 64.** A Centipede 32Z in the cartridge port turns a Dragon 64 (or a
stock 32K Dragon 32) into a choice of machines at power-on, with 80-column text on HDMI through RGBtoHDMI. It needs
no PC once installed.

```
Dragon Centipede 32Z Boot Menu    v1.1

======================================
 Dragon 64
  [D] DOSPlus SDC   64K  VDG
  [E] DragonDOS     64K  VDG
  [P] Dragon Plus   128K VDG 80
  [1] NitrOS-9 L1   64K  W64 80 80c
  [2] NitrOS-9 L2   256K W64 80 80c
 [B] Dragon Beta    256K
 [C] CoCo 3         256K GIME 80c
--------------------------------------
 [S] Settings       [T] Tcl console
======================================
```

## The machines

| Key | Machine | What runs | Screens |
|---|---|---|---|
| D | DOSPlus with a CoCo SDC | Dragon BASIC with DOSPlus 5.0 and an emulated CoCo SDC (`SDIR`, `SDRIVE`, SDC Explorer) | TV |
| E | DragonDOS | Dragon BASIC with DragonDOS and four emulated drives | TV |
| 1 | NitrOS-9 Level 1 | NitrOS-9 on the Dragon 64 with an emulated DragonDOS controller | TV; `go32`, `go51`, `go64`, `go80`, `go80c`; 80x24 on HDMI |
| 2 | NitrOS-9 Level 2 | NitrOS-9 Level 2 on an emulated 256K CoCo 3 (GIME, MMU); DeskMate with VDG | 80x24 window, VDG 32x16 or W64; 80 columns on HDMI |
| P | Dragon Plus | Compusense OS-9 V1.2 (a 720K system disk) and FLEX 2.0 on an emulated Dragon Plus board | 80x24 on HDMI |
| B | Dragon Beta | The Dragon Beta (Dragon 128) with OS-9 Level II, from an 80-track double-sided boot disk | 80x25 on HDMI, or a 32x16 window on the TV |
| C | Become CoCo 3 | CoCo 3 BASIC, then NitrOS-9 from the floppy; optionally a CoCo SDC with SDC-DOS | TV; `WIDTH 80/40` and NitrOS-9 windows on HDMI |

Holding a machine's key at power-on boots it straight away with its last choices. Machines 1, 2 and C have a
settable real-time clock. The OS-9 machines (1, 2, P and C) have BASIC09 and an app disk as `/d1`.

## What's new in v1.1

- **FLEX on HDMI (P):** FLEX turns off the 50 Hz interrupt that drew P's 80-column picture. The Centipede now
  draws it from an NMI while FLEX runs, so FLEX shows at 80x24 on HDMI.
- **Boot screens on HDMI:** the Dragon Beta's "OS-9 is loading" (B), and NitrOS-9 Level 2's boot (2), which used to
  be blank or garbled while their boot code had interrupts off.
- **Dragon 32:** P and B start on a Dragon 32; a Dragon whose upper 32K fails the power-on test runs in 32K mode by
  itself; Settings can set the host RAM by hand (as found, 64K or 32K). The menu has more free memory.
- **BASIC09 and RunB** on the OS-9 disks of items 1, 2, P and C, with `DATE$` fixed for 2000 and later.
- **An OS-9 app disk** as `/d1` in items 1, 2, P and C.
- **P:** OS-9 V1.2 on a 720K system disk, with room for programs.
- **B:** Mike Miller's big-80x2 boot disk (80 tracks, both sides, year-2000 dates) as Disk 0, with the Dragon Data
  greeting; the 1984 disk (`f0`) is still there.
- **NitrOS-9 Level 2:** CLEAR works as CTRL, as in Level 1 (SHIFT+CLEAR still switches screens), and there are more
  screens to open (`/v1`, `/v2` and the windows `/w`, `/w1` to `/w7`, for example `iniz v1; shell i=/v1&`).
- **Tether's Files page** (`http://localhost:8080/files` while Tether runs and the Dragon shows the menu): the PC
  folder and the Centipede's flash side by side, to compare, copy and delete files.
- **Item D's files** moved into `dosplus/` (`dosplus/sdc/`, `dosplus/sdcard/`), like C's.
- **DeskMate in 2:** V (VDG) now boots into Tandy's DeskMate, from its disk in `/d1` (`n9l2/DESKMATE.DSK`); quit
  it for the OS-9 shell. The VDG disk also has `/D0`, the same drive as `/DD`. W and E boot as before.
- **CoCo Max II in D:** a Dragon conversion of Colorware's CoCo Max II, fixed to run under DOSPlus:
  `dosplus/sdcard/cocomaxd.dsk` (`SDRIVE` it as drive 1 or 2, then `RUN"COCOMAX"`).
- **D on a real Dragon:** disk sectors no longer come in with wrong bytes.
- **C:** `WIDTH 80` and NitrOS-9's 80 columns are no longer switched off for want of memory.

## What you need

- A **Dragon 64**, or a stock 32K **Dragon 32** (the firmware detects it at power-on and keeps the screens right).
- A **Centipede 32Z** cartridge (RP2350) in the cartridge port.
- For 80 columns on HDMI: an **RGBtoHDMI** on the Dragon's video, running the W80 build from this release.
- A Windows PC with USB, once, to install (Tether). Later it's optional: files can also come from the PC.
- Nothing else: the ROMs and disks the machines need are included (see "Third-party files" below).

## Quick start (no building)

From the [v1.1 release](https://github.com/Drag0n64/CentiDragon/releases/tag/v1.1):

1. **The Centipede:** hold its BOOTSEL button, plug it into the PC, and copy `centipede32z.uf2` to the RP2350
   drive that appears.
2. **The menu's files:** unzip `centidragon-dragon-folder.zip` to a folder on the PC, say `C:\tfr9-run\dragon`.
   It has everything the seven machines need.
3. **Install:** with the Centipede in the Dragon and its USB cable to the PC, run
   ```
   tether.win-amd64.exe -centipede -wire=COM5 -pc C:\tfr9-run\dragon -bootmode=9071
   ```
   (your COM port). It copies the folder into the Centipede's flash and makes the menu the power-on screen.
   Then switch the Dragon off and on. Tether isn't needed after that; `-bootmode=9070` shows the menu with the
   files on the PC instead. While Tether runs, `http://localhost:8080/files` copies single files either way.
4. **RGBtoHDMI** (for 80 columns on HDMI): on an SD card with an upstream RGBtoHDMI release (Beta 66 or later),
   copy the contents of `rgbtohdmi-w80.zip` over it. In its menu (OSD), pick the profile
   `6-12_BIT_YUV_Analog` → `MC6847` → `MC6847_Lumacode`.

Using the menu: a machine's key (or the arrows and ENTER) opens its screen, a letter toggles an option, a
digit picks a disk, and ENTER or B boots. On NitrOS-9 Level 1 and the Dragon Plus you type `BOOT`; on
Become CoCo 3, `DOS`. To install a newer version, run mode 9071 again: it also puts back the original of any
disk that has been written to, so keep copies of your own work.

## Third-party files

The machines need ROMs and disks that this project didn't write: DragonDOS, DOSPlus with the SDC extender, SDC-DOS,
SDC Explorer, Compusense OS-9 V1.2, EditPlus and FLEX for the Dragon Plus, the Dragon Beta's ROMs and OS-9
Level II disks (with Mike Miller's big-80x2 boot disk), Dragon Data's BASIC09, and Dragon conversions of Tandy's
DeskMate and Colorware's CoCo Max II. Most are publicly available from **[The Dragon Archive](https://archive.worldofdragon.org)**
and **[The Color Computer Archive](https://colorcomputerarchive.com)**: thank you to both. They are in the release's
menu folder, and in [`thirdparty/dragon/`](thirdparty/dragon) in the menu's layout.
[`thirdparty/CREDITS.md`](thirdparty/CREDITS.md) says what each one is, where it came from, and its checksum.

Put your own DragonDOS disks in `dos/`, and your SD card's disk images in `dosplus/sdcard/` (D) or `coco3/sdcard/` (C).

## Building from source

See **[BUILD.md](BUILD.md)**. The sources are three forks, as submodules of this repository: tfr9 and nitros9 at
the tag `centidragon-v1.1`, RGBtoHDMI at `centidragon-v1.0` (unchanged since):

| Folder | Fork | Upstream | What CentiDragon adds |
|---|---|---|---|
| `tfr9/` | [Drag0n64/tfr9](https://github.com/Drag0n64/tfr9/tree/centidragon-v1.1) | [strickyak/tfr9](https://github.com/strickyak/tfr9) | the Centipede 32Z firmware (`v5/`): the boot menu, the machine models (Dragon Plus, Dragon Beta, CoCo 3 on a Dragon, CoCo SDC), W80 pictures, the 32K host, the clock; Tether and its Files page; the menu's disk recipes; write-ups in `v5/doc/centidragon/` |
| `nitros9/` | [Drag0n64/nitros9](https://github.com/Drag0n64/nitros9/tree/centidragon-v1.1) | [nitros9project/nitros9](https://github.com/nitros9project/nitros9) | the go screen commands, W80 and Dragon Plus co-modules, the Dragon 64 recipes (`recipes/d64`), a Level 2 VTIO (CLEAR as CTRL) and kernel fix, the clock driver |
| `RGBtoHDMI/` | [Drag0n64/RGBtoHDMI](https://github.com/Drag0n64/RGBtoHDMI/tree/centidragon-v1.0) | [hoglet67/RGBtoHDMI](https://github.com/hoglet67/RGBtoHDMI) | W80: 80-column text pictures carried in the Dragon's 6847 screen and decoded to HDMI (`W80.md`) |

```
git clone --recursive https://github.com/Drag0n64/CentiDragon.git
```

## Status

v1.1 is a snapshot of work in progress.

- **Tried on a real Dragon 64:** the menu and its settings; D (DOSPlus with the SDC); E (DragonDOS); 2 (NitrOS-9
  Level 2, with the go commands and the clock); B (the Dragon Beta, with 80x25 on HDMI, and its big-80x2 disk);
  C with and without the CoCo SDC (SDC-DOS, mounting disks, SDC Explorer, SAVE and LOAD, `RUN @1`, `DOS` and
  NitrOS-9, with W80 on); FLEX on the Dragon Plus; DeskMate in 2 (V); CoCo Max in D from drive 2 (its main
  screen).
- **Tried on a real Dragon 32** (in 32K mode): the menu and the seven machines.
- **Not yet tried on a real Dragon:** the clock on items 1 and C; C's 80 columns since its memory fix; drawing and
  saving in CoCo Max.
- **Known issues:**
  - The Dragon Plus (P) once stopped the Centipede after OS-9 V1.2's login prompt. The bench doesn't reproduce it;
    switch the Dragon off and on.
  - Straight after a mode 9071 install, the menu can run out of memory. Switch the Dragon off and on.
  - Saving to a disk image in the Centipede's flash is slow (several seconds for a file).
  - BASIC09 on the Beta's big-80x2 disk prints an empty `DATE$` (its year-2000 patch runs on into the next routine).
    The BASIC09 on the other machines' disks has its own fix and is fine.
- The test notes and the history of every build are in `tfr9/v5/doc/centidragon/` (`DRAGON-TEST.md`,
  `DRAGON-MENU.md`).

## Credits and licences

CentiDragon builds on the projects above, and keeps each one's licence in its fork: the Centipede (tfr9) by
strickyak, NitrOS-9 by the NitrOS-9 Project, and RGBtoHDMI by hoglet67. The test benches use XRoar. The
ROMs and disks in `thirdparty/` come from The Dragon Archive and The Color Computer Archive (`thirdparty/CREDITS.md`). Two W80 font tables in the RGBtoHDMI fork (`src/w80_beta.c`,
`src/w80_font.c`) are taken from the Dragon Beta's and the Dragon Plus's character ROMs.
