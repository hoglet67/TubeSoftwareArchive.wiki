Welcome to Hoglet's Tube Software Archive.

This page is a "work in progress" and is mostly a scopeing exercise at the moment.

Contents by Co Processor Type:
- [6502 / 65816](#6502--65816)
- [Z80](#Z80)
- [6809](#6809)
- [80x86](#80x86)
- [ARM](#ARM)
- [PDP-11](#PDP-11)
- [32016](#32016)
- [68000](#68000)
- [Native ARM](#Native-ARM)
- [OPC](#OPC)
- [Ferranti F100](#Ferranti-F100)
- [Other](#Other)

## 6502 / 65816

Development:
* Acorn 65C102 Co Processor Support Disk (hibasic, hiedit, buffer)<br/>
https://stardot.org.uk/forums/viewtopic.php?t=5146
* Disk with various other standard versions of BBC Basic, ClockSP, Sphere, etc.<br/>
(We'll need to create this...thoughts as to contents???)
* the Dominic Beesley port of Communicator BASIC for the 65816<br/>
https://stardot.org.uk/forums/viewtopic.php?f=2&t=21159<br/>
BAS816D PAGE=&30600, HIMEM=&60000, includes 816 assembler<br/>
On Kortink 816: errors cause hard-crash of B-Em<br/>
On Dossy 816: more stable, but needs 0.03 client ROM to work<br/>
* the John Kortink port of BASIC 4r32 for the 65816<br/>
https://mdfs.net/Software/BBCBasic/65816/<br/>
https://guides.zeridajh.org/ReCo6502/Documentation/Software/software.html<br/>
https://www.zeridajh.org/hardware/reco6502/downloads/reco6502_122.zip<br/>
https://www.zeridajh.org/articles/me_various_sources/<br/>
HIBASIC_02 = 02 or 816, PAGE=&800, HIMEM=&B000, 224KB of extra data space useable by DIM EXT<br/>
HIBASIC_816 = 816 only, PAGE=&800, HIMEM=&B800, 448KB of extra data space useable by DIM EXT<br/>
Neither include an 816 assembler, just the stanard 65C02 assembler from Basic 4
* the John Kortink port of BAS128 for the ReCo (6502 or 65816)<br/>
BAS128P = Patched version of Acorn BAS128<br/>
Gives a 64KB combined program/data space<br/>
Assembler is 6502 only
Uses ReCo specific banked memory, controlled via registers at &FEF0
* 6502 Development Package (MASM)<br/>
https://stardot.org.uk/forums/viewtopic.php?p=34090#p34090
* Turbo MASM (maybe with MOS 1.20 Sources)<br/>
https://github.com/stardot/AcornOS120
* Dormann Tests<br/>
https://github.com/hoglet67/6502_65C02_functional_tests/tree/master/beeb
* BCD Tests<br/>
https://github.com/hoglet67/AtomSoftwareArchive/tree/master/tests/clark
* Econet File Server<br/>
https://www.beebmaster.co.uk/Econet/Level3.html
* Acornsoft C Compiler<br/>
https://stardot.org.uk/forums/viewtopic.php?t=3361
* Acornsoft P System<br/>
https://stardot.org.uk/forums/viewtopic.php?f=2&t=13909

Games:

* Acorn Tube Elite (Co Pro Edition - SNG45)<br/>
http://bbcmicro.co.uk/game.php?id=3471
* Acorn Tube Elite (Enhanced Edition - SNG47)<br/>
http://bbcmicro.co.uk/game.php?id=2088
* Acorn Tube Elite (Executive Edition)<br/>
https://stardot.org.uk/forums/viewtopic.php?f=1&t=2015&p=13943
* Acorn Chess<br/>
http://bbcmicro.co.uk/game.php?id=924
* Tube Adventures Disk<br/>
(Hoglet's BITD disk that allows the Level 9 Adventures to use 80-column text)<br/>
https://stardot.org.uk/forums/viewtopic.php?p=98176#p98176
* PunyInform Ozmoo adventures<br/>
https://stardot.org.uk/forums/viewtopic.php?f=2&t=19975<br/>
(Need to select the adventures to include, likely one disk per adventure)

Other:

* 6502 Life<br/>
https://github.com/hoglet67/6502Life<br/>
https://stardot.org.uk/forums/viewtopic.php?t=12010
* Twin Head Demo<br/>
https://stardot.org.uk/forums/viewtopic.php?f=64&t=22213
* Project A Simulator<br/>
(???)
* MEMC Simulator<br/>
(???)

Office:

* Hi Wordwise Plus<br/>
https://stardot.org.uk/forums/viewtopic.php?p=130730#p130730<br/>
https://stardot.org.uk/forums/viewtopic.php?f=2&t=20226
* Hi Inter-Sheet<br/>
https://stardot.org.uk/forums/viewtopic.php?p=130730#p130730<br/>
* Hi View<br/>
https://stardot.org.uk/forums/viewtopic.php?f=2&t=15945

CAD:

* BitStik CAD (Acorn)<br/>
https://stardot.org.uk/forums/viewtopic.php?f=3&t=10082<br/>
(can't find a copy of this)<br/>
(BitStick I version on BBCLives)<br/>
(BitStick II version in MAME)<br/>
* NovaCAD (Technomatic)<br/>
https://stardot.org.uk/forums/viewtopic.php?f=32&t=23755<br/>
(I think Nigel - Pernod - has this)
* 3-D Graphics Development System (Honeyfold Software)<br/>
https://stardot.org.uk/forums/viewtopic.php?f=2&t=8325<br/>
(can't find a copy of this)

## Z80

* Acorn CP/M System Disks (set of 7)<br/>
https://www.g7jjf.com/acornz80_disc_images.htm<br/>
https://mdfs.net/Mirror/Image/AcornCPM/
* Acorn CP/M Program Disks (set of 12)<br/>
https://www.g7jjf.com/acornz80_disc_images.htm<br/>
(These are made when you run through the full installation process)
* Colossal Cave<br/>
https://www.g7jjf.com/acornz80_disc_images.htm
* Hitchhiker<br/>
https://stardot.org.uk/forums/viewtopic.php?f=3&t=6727
* Planetfall<br/>
https://stardot.org.uk/forums/viewtopic.php?f=3&t=6727
* Zork<br/>
https://stardot.org.uk/forums/viewtopic.php?f=3&t=6727
* JGH Z80CPM1 (inc BBC Basic)<br/>
https://mdfs.net/Mirror/Archive/JGH/
* JGH Z80Utils<br/>
https://mdfs.net/Mirror/Archive/JGH/
* Double Density CPM from Slogger (using Opus DDOS)
* Z80 Winchester Utility Disk


## 6809

* 6809 BBC Basic<br/>
https://github.com/dominicbeesley/beeb6809
https://stardot.org.uk/forums/viewtopic.php?p=353242#p353242
* BBC Flex 9<br/>
https://stardot.org.uk/forums/viewtopic.php?p=183253#p183253

## 80x86

* Acorn Master 512 System Disks (Set of 4)<br/>
https://www.g7jjf.com/512_disc_images.htm<br/>
https://mdfs.net/Mirror/Image/DOSPlus/
* DOSPlus with Econet
* Shareware<br/>
http://www.cowsarenotpurple.co.uk/bbccomputer/master512/software.html

## ARM

* Acorn ARM Software Disks (set of 6)<br/>
https://www.g7jjf.com/acornArm_disc_images.htm<br/>
https://mdfs.net/Mirror/Archive/Acorn/ARMEval/
* Norcroft C Compiler<br/>
(v0.15) https://stardot.org.uk/forums/viewtopic.php?f=32&t=13419<br/>
(v1.39) https://stardot.org.uk/forums/viewtopic.php?p=181810#p181810<br/>
(v2.01A) (this has appeared from somewhere<br/>
(ANSI C Release 2) https://stardot.org.uk/forums/viewtopic.php?f=29&t=13979
* Boydie posted some in archive submissions: https://stardot.org.uk/forums/search.php?keywords=acorn+black+thursday


## PDP-11

* PDP-11 BBC Basic<br/>
https://mdfs.net/Software/PDP11/BBCBasic/
* PDP-11 Pi Spigot
https://github.com/hoglet67/pdp11pispigot/

## 32016

* Acorn PanOS 1.00 System Disks (set of 6)<br/>
https://mdfs.net/Mirror/Archive/Acorn/PanOS/Version100/
* Acorn PanOS 1.10 System Disks (set of 7)<br/>
https://mdfs.net/Mirror/Archive/Acorn/PanOS/Version110/
* Acorn PanOS 1.40 System Disks (set of 7)<br/>
https://mdfs.net/Mirror/Archive/Acorn/PanOS/Version140/
* Kermit<br/>
http://www.columbia.edu/kermit/archive.html
* Colossal Cave<br/>
https://stardot.org.uk/forums/viewtopic.php?f=40&t=10785
* Spice<br/>
https://stardot.org.uk/forums/viewtopic.php?p=165151#p165151
* Fortran Stuff<br/>
https://stardot.org.uk/forums/viewtopic.php?p=165222#p165222
* LinPack<br/>
https://stardot.org.uk/forums/viewtopic.php?p=134189#p134189
* BCPL<br/>
* Modula 2<br/>
* Reduce<br/>
* GCAL/Tex/dvi2ps<br/>
* Genix Source - Tape Image<br/>
* Acorn App Note that lists PanOS software
* Boydie posted some in archive submissions: https://stardot.org.uk/forums/search.php?keywords=acorn+black+thursday

## 68000

* I'm not aware of any software for this Co Pro (which is Matchbox only)

## Native ARM

* Support disk with various versions of ARM Basic V</br>
(e.g. John Kortink's versions that allow cross-assembly to 6502/65C02/65C816/6809)<br/>
https://www.zeridajh.org/software/basic6502/index.html<br/>
https://www.zeridajh.org/software/basic6809/index.html
* VDU Demos<br/>
Include a selection from my test disks
* Jan Vibe Demos<br/>
Include a selection from https://github.com/hoglet67/jan_vibe_archive/

Dudleysoft71:

* DOOM (ADL disk)<br/>
https://stardot.org.uk/forums/viewtopic.php?f=74&t=22776
* BQUAKE (ADL disk)<br/>
https://stardot.org.uk/forums/viewtopic.php?f=74&t=22777
* Frontier Elite II (HD)<br/>
https://stardot.org.uk/forums/viewtopic.php?f=53&t=19832
* Elite - The New Kind BBC Micro<br/>
https://stardot.org.uk/forums/viewtopic.php?f=74&t=22988
* Rick Dangerous / Rick Dangerous and The Great Escape<br/>
https://stardot.org.uk/forums/viewtopic.php?f=74&t=23478
* Fast Ray Tracing<br/>
https://stardot.org.uk/forums/viewtopic.php?f=29&t=21358

RobC

* ZX81 Emulator<br/>
https://stardot.org.uk/forums/viewtopic.php?f=3&t=14088
* Jupiter Ace Emulator<br/>
https://stardot.org.uk/forums/viewtopic.php?f=3&t=14193
* Spectrum Emulator<br/>
https://stardot.org.uk/forums/viewtopic.php?f=3&t=14354
* Amstrad CPC464 Emulator<br/>
https://stardot.org.uk/forums/viewtopic.php?f=3&t=16514

## OPC

* Demo Disk for OPC6 with various demos<br/>
https://github.com/revaldinho/opc/tree/master/opc6
* Demo Disk for OPC7 with various demos<br/>
https://github.com/revaldinho/opc/tree/master/opc7

## Ferranti F100

* Demo Disk with Pi Spigot<br/>
Actually, not sure this is possible yet, as we never implemented OSFILE in the ROM:<br/>
https://github.com/hoglet67/PiTubeDirect/blob/master/src/f100/tuberom.S#L535<br/>
Maybe just a !BOOT file to run *PI?

## Other

* JGH's Tube Utilities<br/>
https://mdfs.net/Mirror/Image/JGH/TubeUtil.ssd

