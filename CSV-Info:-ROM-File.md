This CSV contains information about the ROM file and its internal standard header ROM data (this means the standard header inside the ROM, also present in original cartridges, not the *Headered* or *Unheadered* ROM files).

A lot of info about the internal ROM header has been obtained from this page: https://snesdev.mesen.ca/wiki/index.php?title=Internal_ROM_Header

This CSV contains **1 row** of extracted data and a total of **34 columns**.

**Suffix added to the CSV file:**
> *_rominfo*

Detail of the data extracted for each column and a detailed description of it:

- **Filename**
> The filename of the input file, including the extension. The file path is not included.

- **Header Present**
> **0** if the ROM is an Unheadered ROM, **1** if the ROM is a Headered ROM.

- **Header Size**
> Size in bytes of the header of a Headered ROM (usually **512**). The value of this field is **0** for Unheadererd ROMs.

- **Valid fixed values**
> Values from `[0x00FFB6-0x00FFBC]` (7 bytes) should be fixed **$00**. The value of this field is **1** if these bytes are the valid **$00** fixed values, **0** otherwise.

- **ROM Checksum**
> The ROM checksum written in the ROM itself `[0x00FFDE-0x00FFDF]` (2 bytes).

- **ROM Complement Check**
> The ROM complement check written in the ROM itself `[0x00FFDC-0x00FFDD]` (2 bytes). The ROM complement check should be the result of `ROM_Checksum XOR 0xFFFF`.

- **Valid ROM Checksum & Complement**
> The XOR operation for ROM checksum and ROM complement check should result in *0xFFFF* (`ROM_Checksum XOR ROM_Complement_Check = 0xFFFF`). The value of this field is **1** if this condition is met, **0** otherwise.

- **ROM Real Checksum**
> The real ROM Checksum calculated by this program for the input ROM.

- **ROM Real Complement**
> The real ROM Complement Check calculated by this program for the input ROM.

- **Coincident Real & ROM Checksums**
> The value of this field is **1** if the internal and real checksum and complement are coincident, **0** otherwise. For original ROMs the internal and real checksum and complement check should be the same, if not, the ROM file is surely damaged, corrupted, or tampered with. For Hack Roms, it is possible that the author did not care to modify the internal checksum and complement check. This does not cause any functionality issues, although emulators commonly give a bad CRC warning if these values do not match.

- **ROM Name**
> The internal ROM name `[0x00FFC0-0x00FFE0]` (21 bytes).

- **Version**
> Version number of the ROM image. **1.0** for initial releases, increased as a developer makes changes. `[0x00FFDB]` (1 byte).

- **Region**
> A single byte `[0x00FFD9]` with the region of the game, also known as destination code.

- **Region Desc**
> The country or area of the region mentioned above.

- **Video Type**
> The video type (NTSC, PAL, or SECAM) of the region mentioned above.

- **Map Mode**
> One byte `[0x00FFD5]` that determines how the mapping should be in the ROM image. It also determines if the ROM is a *FastROM* or not. Format of the byte: *xx1AxxxB*. If both *A* bits are set, *FastROM* is set. If *B* is set, the ROM is *HiROM*. *x* is most likely unused.

- **Map Mode Desc**
> String with the description of the Map Mode mentioned above, the possible values are:
> - `LoROM` for `00100000` `(0x20)`
> - `HiROM` for `00100001` `(0x21)`
> - `SA-1 ROM` for `00100011` `(0x23)`
> - `LoROM + FastROM` for `00110000` `(0x30)`
> - `HiROM + FastROM` for `00110001` `(0x31)`
> - `ExLoROM` for `00110010` `(0x32)`
> - `ExHiROM` for `00110101` `(0x35)`
> - `(unknown)` for any other value

- **Type Code**
> This byte `[0x00FFD6]` determines what the ROM has, such as SRAM, RAM, and enhancement chips.

- **Type Code Desc**
> String with the description of the Type Code mentioned above. The possible values are:
> - `ROM Only`
> - `ROM + RAM`
> - `ROM + RAM + SRAM`
> 
> Additionally, if the cartridge has enhancement chips, one or more of the following can be added to the above values:
> - `DSP`
> - `SuperFX`
> - `OBC1`
> - `SA-1`
> - `SD01`
> - `SRTC`
> - `OtherChip`
> - `CustomChip`
> - `(unknown)`

- **Maker Code**
> A two hex code `[0x00FFB0-0x00FFB1]` (2 bytes) with the code of the company that makes the game.

- **Maker Code Desc**
> The maker code in an ASCII string format.

- **CompanyId**
> The CompanyId number extracted from maker code.

- **CompanyId Desc**
> String with the company name obtained from the previously mentioned CompanyId. This information is not always reliable. There is no information on the codes used by all companies. Some ROMs don't seem to use correct values and others simply reference *Nintendo*. 

- **Game Code**
> The game code `[0x00FFB2-0x00FFB5]` (4 bytes) in hex value.

- **Game Code Desc**
> The gamecode in an ASCII string format.

- **ROM Size Code**
> One byte `[0x00FFD7]` with the ROM size code. This code determines the internal ROM size. To calculate the size: `ROM size (Kbit) = (1 << ROM_Size_Code) * 8`.

- **ROM Size (Mbit)**
> The ROM size in Mbit calculated from ROM size code.

- **Calculated ROM Size (Mbit)**
> The ROM file size in Mbit. Strangely, it may not match the internal ROM size.

- **SRAM Size Code**
> This byte `[0x00FFD8]` determines the size of the SRAM file. To calculate the size: `SRAM size (Kbit) = (1 << SRAM_Size_Code) * 8`.

- **SRAM Size (Kbit)**
> The SRAM size in Kbit calculated from SRAM size code.

- **Expansion RAM Size Code**
> This byte `[0x00FFBD]` determines the size of the Expansion RAM. It should be the RAM size of the RAM an enhancement chip uses. Otherwise, it should be **$00**. It has these possible values: *$00*, *$01*, *$03*, *$05*, *$06*, *$07*. Which is: *None*, *16Kbit*, *64Kbit*, *256Kbit*, *512Kbit*, *1Mbit*. 

- **Expansion RAM Size (Kbit)**
> The Expansion RAM size in Kbit calculated from Expansion RAM Size Code.

- **Special Version**
> This byte `[0x00FFBE]` is used only in certain circumstances, such as a promotional event. Otherwise, it should stay **$00**.

- **Cartridge Type**
> This byte `[0x00FFBF]` is used to distinguish the cartridge from cartridges with the same type. Should stay at **$00**.
