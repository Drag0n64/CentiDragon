# Building CentiDragon v1.1

Everything builds on Linux. The steps below were run on Ubuntu 24.04 (x86-64) from a fresh
`git clone --recursive` of this repository; see "What was checked" at the end.

You get:

| Output | From | Goes to |
|---|---|---|
| `centipede32z.uf2` | `tfr9/v5` | the Centipede 32Z (BOOTSEL copy, or Tether) |
| `tether.win-amd64.exe` | `tfr9/v5/host` | the Windows PC that installs the menu |
| NitrOS-9 disks | `nitros9`, `tfr9/v5/scripts` | the menu's `dragon` folder |
| the menu's `dragon` folder | `tfr9/v5/scripts/make-dragon-menu.sh` | the Centipede's flash (Tether mode 9071) |
| `kernelrpi.img` | `RGBtoHDMI/src` | the RGBtoHDMI's SD card |

## 1. The sources

```
git clone --recursive https://github.com/Drag0n64/CentiDragon.git
cd CentiDragon
export CD=$PWD
```

tfr9 and nitros9 are at the commits tagged `centidragon-v1.1` in their forks; RGBtoHDMI is at `centidragon-v1.0`,
unchanged since.

## 2. Tools

**Ubuntu packages:**

```
sudo apt install git make cmake gcc g++ python3 rsync golang \
                 gcc-arm-none-eabi libnewlib-arm-none-eabi
```

- `gcc-arm-none-eabi` 13.2 was used (Ubuntu 24.04's). RGBtoHDMI needs binutils 2.39 or later, so Ubuntu 22.04's
  is too old.
- Tether's `go.mod` asks for Go 1.25.1. An older `go` fetches it by itself (`GOTOOLCHAIN=auto`, the default).

**The coco-shelf** ([strickyak/coco-shelf](https://github.com/strickyak/coco-shelf)) supplies the Pico SDK 2.3.0,
picotool, lwtools 4.25 and ToolShed (`os9`, `decb`). Its `prepare-ubuntu-24-04.sh` lists the packages it needs.
Only these parts of it are needed:

```
git clone https://github.com/strickyak/coco-shelf.git
cd coco-shelf
make ANON=1 MIRROR=1 lwtools.done toolshed.done pico-sdk.got picotool.done
export SHELF=$PWD
export PATH=$SHELF/bin:$PATH
```

The v1.0 builds used an existing shelf (`main` at 526629a); this partial shelf build wasn't re-run for v1.0.
See the shelf's README if a step there fails.

## 3. The Centipede firmware

```
make -C $CD/tfr9/v5 SHELF=$SHELF centipede32z
```

Output: `tfr9/v5/build/centipede32z.uf2`. (`make tfr911h` builds another board's firmware; it isn't needed.)

`make -C $CD/tfr9/v5 SHELF=$SHELF centipede32z-ddiag` builds the separate DragonDiag firmware,
`build/centipede32z-ddiag.uf2`: the Centipede as Phill Harvey-Smith's DragonDiag test card, with no boot menu
(`tfr9/v5/firmware/lib/ddiag/README.md`). It needs the card's diag ROM, which isn't in this repository.

## 4. Tether for Windows

```
cd $CD/tfr9/v5/host
GOWORK=off CGO_ENABLED=0 GOOS=windows GOARCH=amd64 \
  go build -a -ldflags '-extldflags "-static"' -o ../build/tether.win-amd64.exe ./cmd/tether
```

`GOWORK=off` matters: the shelf writes a `go.work` that would otherwise take over. `make -C $CD/tfr9/v5 tethers`
builds Tether for every platform.

## 5. The NitrOS-9 disks

```
export NITROS9DIR=$CD/nitros9
```

**Level 1** (menu item 1), from the fork's Dragon 64 recipes:

```
make -C $NITROS9DIR/recipes/d64/w80
make -C $NITROS9DIR/recipes/d64/vdg
```

Outputs: `nitros9/recipes/d64/w80/l1_d64_w80.dsk` and `nitros9/recipes/d64/vdg/l1_d64_vdg.dsk`. Then BASIC09,
RunB, GFX and INKEY into their `CMDS` (`tfr9/v5/os/basic09/README`):

```
cd $CD/tfr9/v5
export B09DIR=$CD/thirdparty/basic09
for d in w80 vdg; do sh scripts/add-basic09.sh $NITROS9DIR/recipes/d64/$d/l1_d64_$d.dsk 1; done
```

**Level 2** (items 2 and C), the CoCo 3 port with the Dragon keyboard and the go commands:

```
cd $CD/tfr9/v5
export B09DIR=$CD/thirdparty/basic09
for c in vdg w64 w80; do
  MACHINE=dragon64 CONSOLE=$c BOOTDEV=emudsk sh scripts/make-coco3-go-dsk.sh   # item 2
  MACHINE=dragon64 CONSOLE=$c BOOTDEV=floppy sh scripts/make-coco3-go-dsk.sh   # item C (DOS)
done
```

Outputs: `tfr9/v5/build/dragon64-go-{vdg,w64,w80}.dsk` and `dragon64-go-{vdg,w64,w80}-dos.dsk`, with BASIC09 and
RunB in `CMDS` (the script runs `add-basic09.sh`, which needs `B09DIR=$CD/thirdparty/basic09`, as above).

## 6. The menu's `dragon` folder

`make-dragon-menu.sh` puts the menu, the NitrOS-9 disks and the third-party files (`thirdparty/dragon/`) into
one folder. Its inputs are environment variables (its header describes each); the defaults are paths on the machine
it was written on, so set them all.

Two of v1.1's inputs aren't built here yet: the OS-9 app disk (`APPS`, a folder with `OS9APPS.VDK` and
`OS9APPS.DSK`) and P's 720K system disk (`PDISK`, `OS9V12.VDK`). Take them from the v1.1 release's menu folder
(`dplus/OS9APPS.VDK`, `coco3/OS9APPS.DSK`, `dplus/OS9V12.VDK`):

```
cd $CD/tfr9/v5
T=$CD/thirdparty/dragon
mkdir -p build/win-run/pc-beta
cp $T/beta/beta_bt.rom $T/beta/f0 $T/betachar.rom build/win-run/pc-beta/
N9L1_W80=$NITROS9DIR/recipes/d64/w80/l1_d64_w80.dsk \
N9L1_VDG=$NITROS9DIR/recipes/d64/vdg/l1_d64_vdg.dsk \
C3GO=$CD/tfr9/v5/build \
W80TEST=$CD/RGBtoHDMI/src/cocovga_tools/dragon/W80TEST.VDK \
DDOS_ROM=$T/dos/ddos.rom DPLUS_DSK=$T/dplus/os9v12.dsk EDITPLUS=$T/dplus/EDITPLUS.VDK \
DOSPLUS=$T/dosplus/sdc/BANK0.ROM SDCX=$T/dosplus/sdcard/SDCX.VDK SDCDOS=$T/coco3/sdc/BANK0.ROM COCOSDCX=$T/coco3/sdcard/SDCX.DSK \
BETA_BIG=$T/beta/big80x2 DESKMATE=$T/n9l2/DESKMATE.DSK COCOMAX=$T/dosplus/sdcard/cocomaxd.dsk \
APPS=<folder with OS9APPS.VDK and OS9APPS.DSK> PDISK=<OS9V12.VDK> \
bash scripts/make-dragon-menu.sh
cp $T/dplus/FLEX20.VDK build/win-run/dragon/dplus/
```

Output: `tfr9/v5/build/win-run/dragon`, the same as the release's menu folder. The script stops if any input is
missing. FLEX isn't one of its inputs, hence the last line.

`DESKMATE.DSK` and `cocomaxd.dsk` in `thirdparty/` are already fixed. The fixes are made from the disks as they
came by the tfr9 fork's `v5/os/deskmate/cfgd1.py` and `v5/os/cocomax/mkfix.py` (their READMEs; `CREDITS.md`
has both disks' checksums before and after).

## 7. The RGBtoHDMI kernel

```
cd $CD/RGBtoHDMI/src/scripts
cmake -G "Unix Makefiles" -DCMAKE_TOOLCHAIN_FILE=../toolchain-arm-none-eabi-rpi.cmake ../
make -j4
```

Output: `RGBtoHDMI/src/scripts/kernelrpi.img`, for the Pi Zero, Zero 2 W and Pi 1-3 with GPU capture, the
only setup W80 has been used on. The other toolchain files (`-rpi4`, `-rpiA`, `-rpiA4`) build the other kernels;
W80 hasn't been tried with them. Run `./clobber.sh` between them.

## 8. Installing

1. **The Centipede:** hold BOOTSEL and copy `centipede32z.uf2` to the RP2350 drive (or, with Tether running,
   `tether -just-reflash`).
2. **The menu:** on Windows, with the `dragon` folder at `C:\tfr9-run\dragon`:
   ```
   tether.win-amd64.exe -centipede -wire=COM5 -pc C:\tfr9-run\dragon -bootmode=9071
   ```
   This copies the folder into the Centipede's flash and makes the menu the power-on screen. Use your COM port.
   Restart afterwards (one known issue: the menu shown straight after the install can run out of memory).
   `-bootmode=9070` shows the menu from the PC without installing.
3. **RGBtoHDMI:** start from an upstream RGBtoHDMI release (Beta 66 or later) on the SD card. Replace
   `kernelrpi.img`, and copy `src/scripts/Palettes/MC6847_LC.bin` to `/Palettes/` and
   `src/scripts/Profiles/6-12_BIT_YUV_Analog/MC6847/` to the same place under `/Profiles/`. In the OSD pick the
   `6-12_BIT_YUV_Analog` → `MC6847` → `MC6847_Lumacode` profile; W80 is on whenever CoCoVGA is
   (`RGBtoHDMI/W80.md`).

## Optional checks

- Host tests: `make -C $CD/tfr9/v5/tests/host`.
- W80 decoder tests on the PC: `make -C $CD/RGBtoHDMI/src/cocovga_tools test`.
- The XRoar end-to-end checks (`RGBtoHDMI/src/cocovga_tools/xroar/verify.sh`) need a patched XRoar and your
  own Dragon ROMs; see that folder's README.

## What was checked

- **v1.1:** the firmware was built from the `centidragon-v1.1` sources and has the same sources and the same memory
  layout (every RAM symbol at the same address) as the build tested on the Dragon, `213e11f4…`. The menu's Tcl
  files, compacted by step 6, are the same file for file as the menu that runs on the Dragon. The v1.1 sources
  haven't been built from a fresh clone yet. The notes below are v1.0's.
- **Built from a fresh `git clone --recursive`** of this repository (Ubuntu 24.04 under WSL), with the tools of
  step 2 already installed (a coco-shelf at `main` 526629a): steps 3 to 7 all built, and step 6, run as written,
  made the release's menu folder. The firmware has the same memory layout (52,804 bytes of heap at power-on) as the build that was tested
  on a Dragon 64, `aa656b89…`, which came from the same sources in another folder.
- **Not re-run for v1.0:** installing the tools on a new machine (step 2).
- **The release's binaries** were built this way too, with build-machine paths left out of them:
  ```
  CFLAGS="-ffile-prefix-map=$HOME/=" CXXFLAGS="-ffile-prefix-map=$HOME/=" make -C $CD/tfr9/v5 SHELF=$SHELF centipede32z
  go build -trimpath ...      # Tether, otherwise as in step 4
  ```
  So they differ byte for byte from a plain build, in those strings only.
