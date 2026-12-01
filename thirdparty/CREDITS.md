# Third-party files

The machines in the CentiDragon menu need ROMs and disks that this project didn't write. They are here, in
`thirdparty/dragon/`, in the same layout as the menu's `dragon` folder, so they copy straight into it. The release's
`centidragon-dragon-folder.zip` already has them.

These files are public domain software, as made available by two archives. Thank you to both:

- **[The Dragon Archive](https://archive.worldofdragon.org)**, for the Dragon files;
- **[The Color Computer Archive](https://colorcomputerarchive.com)**, for the CoCo files.

If you hold the rights to any of them and want it removed, please open an issue.

| In `dragon/` | What it is | For | From |
|---|---|---|---|
| `dos/ddos.rom` (also `n9l1/`, `dplus/`, and `sdc/BANK1.ROM`) | DragonDOS 1.1C ROM, 8K | E, 1, P, D | The Dragon Archive |
| `sdc/BANK0.ROM` | DOSPlus 5.0 with Pere Serrat's DW4 & SDC extender 0.25.15 (`DP50PSR-DW4.ROM` from `DW42-2515FULL.ZIP`), 15K | D | The Dragon Archive |
| `sdcard/SDCX.VDK` | Coco SDC Explorer 1.35 by Guillaume Major, Dragon build | D | The Dragon Archive |
| `dplus/os9v12.dsk` | Compusense OS-9 V1.2 for the Dragon Plus, system disk. A repaired copy: its `drvr51` module passes its CRC | P | The Dragon Archive |
| `dplus/EDITPLUS.VDK` | Compusense EditPlus v2.2.2 and v3.0.0 | P | The Dragon Archive |
| `dplus/FLEX20.VDK` | Compusense FLEX 2.0 | P | The Dragon Archive |
| `beta/beta_bt.rom` | Dragon Beta (Dragon 128) boot ROM, 16K | B | The Dragon Archive |
| `betachar.rom` | Dragon Beta character ROM, 8K (Tether's web view of the Beta's screen) | B | The Dragon Archive |
| `beta/f0` | Dragon Beta OS-9 Level II system disk | B | The Dragon Archive |
| `coco3/sdc/BANK0.ROM` | SDC-DOS 1.75 for the CoCo SDC, 16K | C with S | The Color Computer Archive |
| `coco3/sdcard/SDCX.DSK` | Coco SDC Explorer 1.35 by Guillaume Major, CoCo build | C with S | The Color Computer Archive |

The Centipede firmware itself also contains the CoCo 3 BASIC and Disk Extended Color BASIC 1.1 ROM images, which
the upstream Centipede firmware ([strickyak/tfr9](https://github.com/strickyak/tfr9)) builds in.

## Checksums (SHA-256)

```
d226a7857bd90207b2cee1adf76c7af8a86237516023aa530328d69022a36479  dos/ddos.rom (and its copies)
617184c7b5127d57b5c80204a7e6ee534c312f4ec5ecdc1afee7ebbb1eb3ad55  sdc/BANK0.ROM
dad53e2a8a354201215786188adc27b73dd2838657767cf053c8beb2132b2755  sdcard/SDCX.VDK
77ce68cae3d84b08e641e1d227864c4514e347ba4b04b34c9d8a491ebf69d2c9  dplus/os9v12.dsk
dae646bf275fdcb8fb96c52be29b58ad2808241f352f729d79fcc6f95a6095d1  dplus/EDITPLUS.VDK
0c1409fbaf217cd20278d25c48063fb6449e94ed41fca09b96f11946ba60dd48  dplus/FLEX20.VDK
a4729fea3d99d6e129a4e46529164381b1935318b6a95e19bc62eaf67be29694  beta/beta_bt.rom
2f93e1a24fa2dc366000e7b1664ad5a270c84104119a03c6722b53cf643f4799  betachar.rom
4cc711bc69811ac6b5054e974b67ba49799281e0b427a3d889d11adb033669e1  beta/f0
f7396401eef662fe77e48229d06b53d6f7532e7996171c8173fe9fa06137a67f  coco3/sdc/BANK0.ROM
62cc173313e4abb8b7d0c285fc7851ba051bd00cdd1e50d0e8aa7f83334509e1  coco3/sdcard/SDCX.DSK
```
