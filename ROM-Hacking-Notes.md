# Useful external tools for NDS ROM Hacking
### Specs Info
- [GBATEK NDS Reference](https://problemkaputt.de/gbatek-nds-reference.htm)
### Emulating
- [DeSmuME](https://desmume.org/)
- [No$GBA](https://problemkaputt.de/gba.htm) (see [Reverse-Engineering](https://github.com/AlaryVanEeckhout/Mega_Man_ZX_Editor/wiki/ROM-Hacking-Notes/#reverse-engineering))
- [Other emulators](https://emulation.gametechwiki.com/index.php/Nintendo_DS_emulators#Emulators) (May not have as many debug features)
### Modifying
- [Crystaltile2](https://www.romhacking.net/utilities/818/) (Translation incomplete, can be unstable and crash at times, but still very much usable and extremely useful)
- [Tinke](https://github.com/pleonex/tinke) (old, no longer supported. more info on the linked page)
### Reverse-Engineering
- [Ghidra](https://github.com/NationalSecurityAgency/ghidra) with the [NTRGhidra Extension](https://github.com/pedro-javierf/NTRGhidra)
- [No$GBA](https://problemkaputt.de/gba.htm) (Interface is not the best, but it somewhat works. A GBA and NDS emulator with breakpoints and other essential debugging features.)
- [Nitro Debugger](https://github.com/pleonex/NitroDebugger) (it's old and lacks clarity in how you're supposed to make it work)
# Info on file types
- BIN: **Bin**ary file. Default file type. Used to store any kind of data(from code to graphics to dialogue text).
- [SDAT](https://ndspy.readthedocs.io/en/latest/appendices/sdat-structure.html): **S**ound **Dat**a file. Can be opened with [VGMTrans](https://github.com/vgmtrans/vgmtrans) ([MKDS Course Modifier](https://www.romhacking.net/utilities/1285/) shows SSEQ instructions and can play individual SWAV files within SWAR files. CrystalTile2 can also open it, but has less features. More info [here](https://gota7.github.io/NitroStudio2/)).
- [VX](https://wiki.multimedia.cx/index.php/Actimagine_Video_Codec): movie file. Has not been entirely decoded yet ([the actimagine package](https://github.com/CharlesVanEeckhout/actimagine) can now decode and re-encode the video (not audio) properly enough to be read by the game without any problems. [here](https://codecs.multimedia.cx/2020/08/) is an interesting read on the format)
### Mega Man ZX Advent only
- NBFC: **N**itro **B**asic **F**ile **C**haracter
- NBFP: **N**itro **B**asic **F**ile **P**alette
- SRL: self-contained ROM. Contains ndsheader, arm9, arm7, bit-filled fnt, and banner.
- [AHX](https://gbatemp.net/threads/the-various-audio-formats-of-the-ds.305167/#post-3834714): audiovisual effect file.

## File Structures (WIP)
Bin files have a header with data such as the amount of pointers (referred to here and in the editor as "Entry Count") and the pointers (4 bytes each: 3 bytes for relative address, 4th byte being an lz10 compression indicator with a value of 0x80 if compressed and 0x00 otherwise), followed by the End-Of-File pointer allowing us to determine file size.

<details>
<summary>

### Dialogue file</summary>
_This kind of file is named with "m\_" or "talk\_" at the start,<br> then a letter depending on what kind of dialogue it is (ex = extra, gd = guardian, hn = hunter, m = mission, q= quest, sys = system, tw = town),<br>
a two-digit number representing when the dialogue appears chronologically,<br>
two letters indicating the language (en or jp),<br> and a number based on the version of the story (1 = Vent/Grey, 2 = Aile/Ashe)<br>_
At 0x00: File size<br>
At 0x02: Header size<br>
From 0x04 to 0x04 + 2\*Header size: pointers to dialogue text<br>
</details>

<details>
<summary>

### Font file</summary>
At 0x00: Char width (must be an even number)<br>
At 0x02: Char height<br>
At 0x04: Indexing space (the amount of space each char takes up in file)<br>
At 0x08: Char count (Info never directly used; =file size/indexing space)<br>
At 0x0C: File size<br>
At 0x10: Unused string (probably the path of the source bitmap file before it was converted to bin)<br>
</details>

<details>
<summary>

### Level file</summary>
At 0x00: Entry Count (mostly 7, but 3 for Debug Room)<br>
At 0x04: pointer to level data (comprssed)<br>
At 0x08: pointer to gfx table<br>
At 0x0C: pointer to palette table<br>
At 0x10: pointer to ??? (background/sky related?)<br>
At 0x14: pointer to animated palettes<br>
At 0x18: pointer to level data for radar scope (the same for Model PX and LX, comprssed)<br>
At 0x1C: pointer to End-Of-File<br>
#### Level data
At 0x00: pointer to meta-tile definition<br>
At 0x04: pointer to meta-tile collisions<br>
At 0x08: pointer to screen definitions (how meta-tiles are placed in each unique screen of the stage; Each screen is 16x12 meta-tiles, each meta-tile is stored in one word)<br>
#### Graphics Table
_Chunks of 16 bytes<br>_
At 0x00: relative pointer to start of graphic<br>
At 0x04: data size, oam_tile_indexing,  oam_tile_offset<br>
At 0x08: ???<br>
At 0x0C: relative pointer to end of data<br>
At 0x10: 00 00 08 00<br>
#### Palette Table
At 0x00: Entry Count<br>
From 0x04 To 0x04 + 4\*EntryCount: pointer to palette header
##### Palette Header
_The data at 0x04 and 0x08 is used to represent each palette (Palettes are stored in BGR15 format)<br>_
At 0x00: Palette count<br>
At 0x04: ID of palette (?)<br>
At 0x08: pointer to palette<br>
</details>

<details>
<summary>

### Level overlay</summary>
_Overlays are compressed with BLZ (Backwards LZ10). The level related overlays (from 43 to 116 in ZX) contain data for entity placement, screen layout on each layer, camera scroll modes, and additional screen-related parameters. The structure of the levels is seemingly the same as in [Rockman Zero 3](https://github.com/mmzret/rmz3/blob/main/src/stage/resistance_base/landscape.c)_
#### Entity Slots
From 0x00 to End: 12-byte Entry (attr: 1 byte, kind: 1 byte, subkind: 1 byte, role: 1 byte, modifier: 1 byte, unknown: 7 bytes)<br>
#### Entity Coordinates
At 0x00: 0x80000000 0x8000 0x0000<br> 
From 0x08 to End-0x08: 8-byte Entry (x: 4 bytes, y: 2 bytes, slotID: 2 bytes)<br>
At End: 0x7FFFFFFF 0x7FFF 0x0000<br>
#### Screen layout
At 0x00: Real width (determines used layout space)<br> 
At 0x01: skip (?)<br>
At 0x02: width (determines how screens wrap)<br>
At 0x03: height<br>
From 0x04 to 0x04 + width*height: screen ID<br>
#### Pointer table
_The most important structure in the overlay. Has pointers to essentially everything background-related in the file.<br>
Unfortunately, the table is not at the start of the overlay, and there are no pointers to it in the file. Instead, the main ARM9 file contains a list of pointers to those tables. Note: in both ARM9 and overlays, pointers are in RAM instead of being relative to ROM._<br>
At 0x00: ???<br>
At 0x04: pointer to first table<br>
At 0x08: pointer to tileset/screenset name<br>
At 0x0C: 00 00 00 00<br>
At 0x10: pointer to main layer screen layout<br>
At 0x14: pointer to background (?) screen layout<br>
At 0x18: pointer to far background (?) screen layout<br>
At 0x1C: pointer to foreground (?) screen layout<br>
At 0x20: pointer to radar screen layout<br>
At 0xC8: pointer to tileset offset (?) map<br>
At 0xEC: pointer to unknown table (has pointer to outside of overlay)<br>
At 0xF0: pointer to screen behavior (?) map<br>
At 0xF4: pointer to camera scroll screen layout<br>
</details>

<details>
<summary>

### Model file</summary>
Contains [packed geometry commands](https://problemkaputt.de/gbatek-ds-3d-i-o-map.htm)

At 0x00: Entry Count<br>
From 0x04 to 0x04 + 4\*Entry Count: pointers to 3D models<br>
At 0x04 + 4\*Entry Count: File size<br>

#### Model Header
At 0x00: Name Count (?)<br>
From 0x04 to 0x04 + 0x4C\*Name Count: Name string (0x40 bytes), ??? (0x4 bytes), ptr to geometry (0x4 bytes), geometry data size (0x4 bytes)<br>
At 0x04 + 0x4C\*Name Count: 3D data<br>
</details>

<details>
<summary>

### OAM file</summary>
At 0x00: Entry Count<br>
From 0x04 to 0x04 + 4\*Entry Count: pointers to OAM sections<br>
At 0x04 + 4\*Entry Count: File size<br>
#### OAM Section
At 0x00: pointer to OAM Table<br>
At 0x04: pointer to Animation Table<br>
At 0x08: pointer to Palette Table<br>
At 0x0C: pointer to ???<br>
##### OAM Table
At 0x00: 04 00 00 00 (constant 4-byte value)<br>
At 0x04: pointer to OAM (2 bytes)<br>
At 0x06: Object count<br>
At 0x07: Graphic Section ID<br>
###### OAM
_Shapes are Square (1x1, 2x2, 4x4, 8x8), Wide (2x1, 4x1, 4x2, 8x4) and Tall (1x2, 1x4, 2x4, 4x8).<br>
The exact dimensions are selected using sizeIndex.<br>_
At 0x00-0x01: Tile ID (0x000 to 0x3FF)<br>
At 0x01: Tile attributes (0x04 = horizontal flip, 0x08 = vertical flip, & 0x30 = sizeIndex, & 0xC0 = shape)<br>
At 0x02: X position<br>
At 0x03: Y position<br>
##### Animation Table
At 0x00: 04 00 00 00 (constant 4-byte value)<br>
At 0x04: pointer to Animation (2 bytes)<br>
###### Animation
_Animations are just groups of two bytes (Frame ID, Frame Duration).<br>
However, there are special values (duration 0xFE = Frame ID becomes looping point index for animation; duration 0xFF = end animation; duration 0 = delay of 0xFF frames).<br>
At the first frame of an animation, the special values have no effect, and instead duration values will act as expected.<br>_
At 0x00: OAM frame index<br>
At 0x01: Frame duration<br>
##### Palette Table
At 0x00: Palette Count<br>
At 0x01: Amount of colors by which palette should be shifted to the right<br>
At 0x02: Last color index for palettes<br>
At 0x03: ??? (usually 0x00?)<br>
At 0x04: BGR15 color palette (2 bytes per color)<br>
</details>

<details>
<summary>

### Palette Animation file</summary>
At 0x00: Entry Count<br>
At 0x04: pointer to animation table<br>
From 0x08 to 0x08 + 4\*(Entry Count - 1): pointer to palette (by chunks of 2 BGR15 colors)<br>
At 0x04 + 4\*EntryCount: File size<br>
#### Animation table
_Animations are structured the same as in OAM files<br>_
At 0x00: Header size<br>
From 0x00 to 4\*Header size: pointers to animations<br>
#### Palette
At 0x00: Frame Count<br>
At 0x01: Color slot 0 (index of color in 4bpp palette that will be replaced during animation)<br>
At 0x02: Color slot 1<br>
</details>

## Note
### Level data
The game contains files that are named after its areas (example: a01.bin for area A-1, l01.bin for area L-1, x02.bin for area X-2. t01.bin is the "Test" area, aka the [debug room](https://tcrf.net/Mega_Man_ZX#Debug_Room)).<br>
Those files contain data that is directly related to the corresponding (sub) area (l01.bin contains data for rooms in L-1 and x02.bin contains data for rooms in X-2). Those files contain level data (tile set, collision set, screen tiles) that has been compressed with Lempel-Ziv 77 type 0x10 (A.K.A. LZ10), 8bpp graphics (uncompressed if used for graphics animation), color palettes. The room layouts and entity placements are stored in ARM9 overlays loaded at RAM address 0x02194000.
### ZXA Sprites
In this game, not all tiles are 8 per 8 pixels. In fact, it looks like all graphics (for sprites, at least) have a tile width that corresponds to the width of the graphic itself. For instance, Vent/Aile Model ZX have a tile width of 0x20 for their body while the hair and some helmet parts right after that instead have a width of 0x10 and the hand tile right before is 0x8 pixels wide. Having a tile width that isn't 8 is not very practical for loading graphics to VRAM. However, the corresponding OAM entries are in a different format that allows to change the tile width that should be used for the graphics of each object, and sprites (as well as level screens on the foreground?) in this game appear to be rendered by the 3d engine, strangely enough.
# Other
https://gbatemp.net/threads/gbatemp-rom-hacking-documentation-project-new-2016-edition-out.73394/<br>
https://gbatemp.net/threads/how-can-i-see-the-code-in-a-nds-file.629210/#post-10110225<br>
https://haroohie.club/blog/2022-10-19-chokuretsu-compression<br>
https://www.starcubelabs.com/reverse-engineering-ds/<br>
https://wiki.vg-resource.com/Nintendo_DS