# Third-party files

The machines in the CentiDragon menu need ROMs and disks that this project didn't write. They are here, in
`thirdparty/dragon/`, in the same layout as the menu's `dragon` folder, so they copy straight into it. The release's
`centidragon-dragon-folder.zip` already has them.

Most of these files are publicly available from two archives. Thank you to both:

- **[The Dragon Archive](https://archive.worldofdragon.org)**, for the Dragon files;
- **[The Color Computer Archive](https://colorcomputerarchive.com)**, for the CoCo files.

The Dragon Beta's `big80x2` disk was built by Mike Miller (bluearcus) on 2026-11-28, from Phill Harvey-Smith's
reverse engineering of the Beta OS disk ([prime6809/DragonBetaOS](https://github.com/prime6809/DragonBetaOS)),
with year-2000 patches based on work by Soren Roug
([roug.org](https://www.roug.org/retrocomputing/os/os9/dragon64)). Thank you to all three.

If you hold the rights to any of them and want it removed, please open an issue.

| In `dragon/` | What it is | For | From |
|---|---|---|---|
| `dos/ddos.rom` (also `n9l1/`, `dplus/`, and `dosplus/sdc/BANK1.ROM`) | DragonDOS 1.1C ROM, 8K | E, 1, P, D | The Dragon Archive |
| `dosplus/sdc/BANK0.ROM` | DOSPlus 5.0 with Pere Serrat's DW4 & SDC extender 0.25.15 (`DP50PSR-DW4.ROM` from `DW42-2515FULL.ZIP`), 15K | D | The Dragon Archive |
| `dosplus/sdcard/SDCX.VDK` | Coco SDC Explorer 1.35 by Guillaume Major, Dragon build | D | The Dragon Archive |
| `dplus/os9v12.dsk` | Compusense OS-9 V1.2 for the Dragon Plus, system disk. A repaired copy: its `drvr51` module passes its CRC | P | The Dragon Archive |
| `dplus/EDITPLUS.VDK` | Compusense EditPlus v2.2.2 and v3.0.0 | P | The Dragon Archive |
| `dplus/FLEX20.VDK` | Compusense FLEX 2.0 | P | The Dragon Archive |
| `beta/beta_bt.rom` | Dragon Beta (Dragon 128) boot ROM, 16K | B | The Dragon Archive |
| `betachar.rom` | Dragon Beta character ROM, 8K (Tether's web view of the Beta's screen) | B | The Dragon Archive |
| `beta/f0` | Dragon Beta OS-9 Level II system disk (1984) | B | The Dragon Archive |
| `beta/big80x2` | Dragon Beta OS-9 Level II boot disk "big-80x2": 80 tracks on both sides, year-2000 dates, `/DD`, `/null`, `SS.ScSiz`. Its `big-80x2.dmk` converted to the raw sectors the Centipede reads, with the 1984 disk's `greeting` put back. B's Disk 0 by default | B | Mike Miller (bluearcus) |
| `coco3/sdc/BANK0.ROM` | SDC-DOS 1.75 for the CoCo SDC, 16K | C with S | The Color Computer Archive |
| `coco3/sdcard/SDCX.DSK` | Coco SDC Explorer 1.35 by Guillaume Major, CoCo build | C with S | The Color Computer Archive |
| `n9l2/DESKMATE.DSK` | Tandy's DeskMate on a Dragon NitrOS-9 Level 2 disk (`Deskmate_L2_Dragon_FINAL.dsk`, SHA-256 below), with its CONFIG.RES folders set for `/D1` (the tfr9 fork's `v5/os/deskmate/cfgd1.py`) | 2 (V) | The Color Computer Archive |
| `dosplus/sdcard/cocomaxd.dsk` | Colorware's CoCo Max II, a Dragon conversion (`cocomax.dsk`), fixed to run under DOSPlus (the tfr9 fork's `v5/os/cocomax`: a DOSPlus file layer and other fixes) | D | The Color Computer Archive |

## BASIC09 (`basic09/`)

The OS-9 disks of items 1, 2 and C get BASIC09 and RunB from these modules (the tfr9 fork's
`v5/scripts/add-basic09.sh`, with `B09DIR` set to this folder; `v5/os/basic09/README` there has the details, and its
`y2k.py` fixes `DATE$` for 2000 and later on the way in). Level 2's BASIC09 itself is Tandy's, from the upstream
tfr9 tree.

| In `basic09/` | What it is | For | From |
|---|---|---|---|
| `basic09.l1` | Dragon Data BASIC09, edition 22 (`CMDS/BASIC09` of "BASIC09 (1983)(Dragon Data Ltd)") | 1 | The Dragon Archive |
| `gfx.l1` | The same disk's GFX (VDG graphics for BASIC09) | 1 | The Dragon Archive |
| `inkey` | The same disk's INKEY | 1, 2, C | The Dragon Archive |
| `runb` | RunB, edition 22 (`CMDS/RunB` of the Compusense OS-9 V1.2 disk, `dragon/dplus/os9v12.dsk`) | 1, 2, C | The Dragon Archive |

```
89b3bd973fdfdbe9007cb059178b3ea75be25f6939e21db1f3ea774745036f52  basic09/basic09.l1
2c7266842a924f263270e438231b94d0ffd7c59c9187021003a1b2100b0dd815  basic09/gfx.l1
6a3a8c7cc1a3b8511b812cd0dfbfa559b344c46938570d2015a24117b9b6a8e3  basic09/inkey
21d55098eedf5f04e02ff55769c33c6ac26a0757d19995bbd905350f91ab6f14  basic09/runb
```

The Centipede firmware itself also contains the CoCo 3 BASIC and Disk Extended Color BASIC 1.1 ROM images, which
the upstream Centipede firmware ([strickyak/tfr9](https://github.com/strickyak/tfr9)) builds in.

## Checksums (SHA-256)

```
d226a7857bd90207b2cee1adf76c7af8a86237516023aa530328d69022a36479  dos/ddos.rom (and its copies)
617184c7b5127d57b5c80204a7e6ee534c312f4ec5ecdc1afee7ebbb1eb3ad55  dosplus/sdc/BANK0.ROM
dad53e2a8a354201215786188adc27b73dd2838657767cf053c8beb2132b2755  dosplus/sdcard/SDCX.VDK
77ce68cae3d84b08e641e1d227864c4514e347ba4b04b34c9d8a491ebf69d2c9  dplus/os9v12.dsk
dae646bf275fdcb8fb96c52be29b58ad2808241f352f729d79fcc6f95a6095d1  dplus/EDITPLUS.VDK
0c1409fbaf217cd20278d25c48063fb6449e94ed41fca09b96f11946ba60dd48  dplus/FLEX20.VDK
a4729fea3d99d6e129a4e46529164381b1935318b6a95e19bc62eaf67be29694  beta/beta_bt.rom
2f93e1a24fa2dc366000e7b1664ad5a270c84104119a03c6722b53cf643f4799  betachar.rom
4cc711bc69811ac6b5054e974b67ba49799281e0b427a3d889d11adb033669e1  beta/f0
7d4ab3d9df3ed1b1d9d522984c108de7d76455da38064ba176a1ab337f142ce4  beta/big80x2
f7396401eef662fe77e48229d06b53d6f7532e7996171c8173fe9fa06137a67f  coco3/sdc/BANK0.ROM
62cc173313e4abb8b7d0c285fc7851ba051bd00cdd1e50d0e8aa7f83334509e1  coco3/sdcard/SDCX.DSK
b06e949fb85900d58c95a7ad489aa780306c623c3db8e14f2fd29a5bd41b8586  n9l2/DESKMATE.DSK
110e692f5430aa6cefc1a0fc7af7874aac38f8b6301e49723ddea30b6d16506d  dosplus/sdcard/cocomaxd.dsk
```

The two disks above as they came, before the fixes:

```
6698705d6babfbcf34dd5ce4d67cb44919ad89dafd1a5099a2e2f413c2cdf12d  Deskmate_L2_Dragon_FINAL.dsk
405f56526a955f37f6baa554b83a9d288aaa697fb71553a3bc72a9c1144973b7  cocomax.dsk
```
