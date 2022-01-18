# [Home] Secret of Evermore Rom Info
This Wiki will explain various features of the program and especially the meaning of the data extracted from the ROMs.

## ROM Support and I/O Information

The program supports both NTSC and PAL ROMs, with Header and without Header, but the value of pointers, memory addresses, and ROM file addresses will always be considered as if this header is not present. Therefore, except for the header presence indications in the *ROM Info* CSV, the output of the files should be the same whether a ROM with Header or one without Header is used if the SoE version is the same.

When the Header is present in a ROM from SNES, usually its size is 512 bytes. If its size is different, it can be specified to the program with the parameter *-h &lt;size&gt;* or *-hsize &lt;size&gt;*. The program automatically detects if a ROM has a Header or not. If there are any problems with this automatic detection, you can always specify it in the program directly with the parameter *-t &lt;0, 1 or 2&gt;* or *--type &lt;0, 1 or 2&gt;*, where *0* is the default behavior of auto-detection of header presence, *1* specifies a ROM without a header and *2* specifies a ROM with a header.

The program accepts Hacks and modified versions of the original SoE ROMs. Several have been tried and seem to cause no problems. If you find that the program does not extract the information correctly or crashes with a specific SoE Hack ROM, do not hesitate to report it in the [Issue Tracker](https://github.com/millanzarreta/soerominfo/issues), providing the input file as an attachment.

When a proper SoE ROM is passed to this program, it will generate several files in CSV format. The input ROM file is never modified, so you don't have to worry about the original file being corrupted. As the last parameter, a name can be specified for the output files (this name will be taken for each output file and a suffix will be added for each CSV). If an output filename is not specified to the program, one will be generated with the following format *rominforesult_&lt;inputfilename&gt;_YYMMDD_hhmmss_RRRRR*, where *&lt;inputfilename&gt;* is the name of the input file (without the extension), *YYMMDD* is the current *year*, *month*, and *day*, *hhmmss* is the current *hour*, *minute*, and *second*, and *RRRRR* are five random digits. Just like specifying a name directly for the output files, for each CSV file its corresponding suffix will be added to the end of the output filename.

Passing an incorrect non-ROM file as input to the program will normally display an error message, although it can occasionally run with unforeseen results, causing a crash or unreadable output files. The latter will happen especially if a ROM from a non-SoE game is passed to the program, for which all the extracted information is invalid, except perhaps the *ROM Info* if the execution does not fail. 

## CSV Format
The CSV format is a delimited text file that uses a comma (*,*) to separate values. If you prefer to use another character as a separator instead of the comma, this can be specified to the program with the *-s &lt;char&gt;* or *--spacer &lt;char&gt;* parameter. To delimit text strings within the CSV, double quotes (*"*) are used at the start and the end of the string, this behavior cannot be modified.

All the rows of the generated CSV files have the same number of columns. The first row of the CSV file contains the identification name of each data column, while the following rows already contain the data extracted from the ROM.

This format has been chosen for the data extraction due to its ease of use and viewing (it can be easily opened with any spreadsheet editor). It is also very easy to make comparisons between two CSVs from different ROMs, using various existing programs that allow you to compare CSV files, or even web applications that allow you to make such a comparison online. To facilitate the comparison of Hack ROMs and to be able to easily see what data has been modified, the CSV data already extracted for the original ROMs (unheadered) is provided in the repository so that they can be used as a basis for 
comparison.

## CSV Extracted Data Description
The information extracted in each of the fields of all the CSVs is detailed below:
- [ROM File](https://github.com/millanzarreta/soerominfo/wiki/CSV-Info:-ROM-File)
- [NPC Monsters](https://github.com/millanzarreta/soerominfo/wiki/CSV-Info:-NPC-Monsters)
- [Ingredients](https://github.com/millanzarreta/soerominfo/wiki/CSV-Info:-Ingredients)
- [Alchemy](https://github.com/millanzarreta/soerominfo/wiki/CSV-Info:-Alchemy)
- [Call Bead Spells](https://github.com/millanzarreta/soerominfo/wiki/CSV-Info:-Call-Bead-Spells)
- [Weapons](https://github.com/millanzarreta/soerominfo/wiki/CSV-Info:-Weapons)
- [Armors](https://github.com/millanzarreta/soerominfo/wiki/CSV-Info:-Armors)
- [Boy & Dog](https://github.com/millanzarreta/soerominfo/wiki/CSV-Info:-Boy-&-Dog)
