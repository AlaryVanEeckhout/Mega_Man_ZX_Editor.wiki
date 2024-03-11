# Useful external tools for NDS ROM Hacking
### Specs Info
- [GBATEK NDS Reference](https://problemkaputt.de/gbatek-nds-reference.htm)
### Emulating
- [DeSmuME](https://desmume.org/)
### Modifying
- [Crystaltile2](https://www.romhacking.net/utilities/818/)(Translation incomplete, can be unstable and crash at times, but still very much usable and extremely useful)
### Reverse-Engineering
- [Ghidra](https://github.com/NationalSecurityAgency/ghidra) with the [NTRGhidra Extension](https://github.com/pedro-javierf/NTRGhidra)
- [No$GBA](https://problemkaputt.de/gba.htm)(Interface is not the best, but it somewhat works)
- [Nitro Debugger](https://github.com/pleonex/NitroDebugger)(it's old and lacks clarity in how you're supposed to make it work)
# Info on file types
- Bin: most common file type. Used to store any kind of data(from code to graphics to dialogue text).
- [SDAT](https://ndspy.readthedocs.io/en/latest/appendices/sdat-structure.html): sound data file; can be opened with Crystaltile2 (or [VGMTrans](https://github.com/vgmtrans/vgmtrans), apparently)
- VX: movie files; has not been decoded yet([this discussion](https://gbatemp.net/threads/vx-2-avi-approach.116828/) and [this discussion](https://gbatemp.net/threads/player-of-vx-file.125374/) seem to be about as much as it is known on how the files work)