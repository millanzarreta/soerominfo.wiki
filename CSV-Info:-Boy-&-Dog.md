This CSV contains information about various miscellaneous values related to the Boy and the Dog. For each unit, the value of the stats according to the level, the amount of total accumulated experience needed to reach each of the levels, and information about various specific functions are collected. For each function, the starting and ending memory address, the size in bytes of the function, the content of the function in hexadecimal, and the CRC32 corresponding to the function content are provided. 

A lot of info about the Boy & Dog has been obtained from this page: https://datacrystal.romhacking.net/wiki/Secret_of_Evermore:ROM_map

This CSV contains **2 rows** of extracted data and a total of **807 columns**. One row refers to the Boy's data, while the other row refers to the Dog's data.

**Suffix added to the CSV file:**
> *_boydoginfo*

Detail of the data extracted for each column and a detailed description of it:

- **Index**
> The index of the Unit. **0** is the index of the *Boy*, **1** is the index of the *Dog*.

- **Unit Name**
> Name of the Unit. The value can be **Boy** or **Dog**.

- **Exp Needed Per Level [00..98]**
> A total of 99 values, one for each level. Each value indicates the amount of total accumulated Experience that is needed to get to the next level. As an example, `Exp Needed Per Level [01]` indicates the total accumulated Experience that must be obtained to get from level 1 to 2.

- **Evade Per Level [000..110]**
> A total of 111 values, one for each level. Each value indicates the value of the Evasion stat for that level. As an example, `Evade Per Level [01]` indicates the value of the Evasion stat for the unit when the unit is level 1.

- **Hit Per Level [000..110]**
> A total of 111 values, one for each level. Each value indicates the value of the Hit stat for that level. As an example, `Hit Per Level [01]` indicates the value of the Hit stat for the unit when the unit is level 1.

- **MaxHP Per Level [000..110]**
> A total of 111 values, one for each level. Each value indicates the value of the Health Points (HP) stat for that level. As an example, `MaxHP Per Level [01]` indicates the value of the Health Points (HP) stat for the unit when the unit is level 1.

- **Base Defense Per Level [000..110]**
>  A total of 111 values, one for each level. Each value indicates the value of the Base Defense stat for that level. As an example, `Base Defense Per Level [01]` indicates the value of the Base Defense stat for the unit when the unit is level 1.

- **Base Attack Per Level [000..110]**
> A total of 111 values, one for each level. Each value indicates the value of the Base Attack stat for that level. As an example, `Base Attack Per Level [01]` indicates the value of the Base Attack stat for the unit when the unit is level 1.

- **Magic Defense Per Level [000..110]**
> A total of 111 values, one for each level. Each value indicates the value of the Magic Defense stat for that level. As an example, `Magic Defense Per Level [01]` indicates the value of the Magic Defense stat for the unit when the unit is level 1.

- **[FUNC][ADDR] Level_Up**
> `Level_Up` function. Start and end address of this function.

- **[FUNC][SIZE] Level_Up**
> `Level_Up` function. Size in bytes of this function.

- **[FUNC][STR] Level_Up**
> `Level_Up` function. Text string with the hexadecimal value contained in the function. The bytes of the same instruction are separated by spaces, and two bytes of different instructions are separated using the semicolon character (;). 

- **[FUNC][CRC] Level_Up**
> `Level_Up` function. CRC32 of all the binary raw content of this function.

- **[FUNC][ADDR] Stats_Established**
> `Stats_Established` function. Start and end address of this function.

- **[FUNC][SIZE] Stats_Established**
> `Stats_Established` function. Size in bytes of this function.

- **[FUNC][STR] Stats_Established**
> `Stats_Established` function. Text string with the hexadecimal value contained in the function. The bytes of the same instruction are separated by spaces, and two bytes of different instructions are separated using the semicolon character (;).

- **[FUNC][CRC] Stats_Established**
> `Stats_Established` function. CRC32 of all the binary raw content of this function.

- **[FUNC][ADDR] Weapon_Exp_Handling**
> `Weapon_Exp_Handling` function. Start and end address of this function.

- **[FUNC][SIZE] Weapon_Exp_Handling**
> `Weapon_Exp_Handling` function. Size in bytes of this function.

- **[FUNC][STR] Weapon_Exp_Handling**
> `Weapon_Exp_Handling` function. Text string with the hexadecimal value contained in the function. The bytes of the same instruction are separated by spaces, and two bytes of different instructions are separated using the semicolon character (;).

- **[FUNC][CRC] Weapon_Exp_Handling**
> `Weapon_Exp_Handling` function. CRC32 of all the binary raw content of this function.

- **[FUNC][ADDR] Attack_Calculation**
> `Attack_Calculation` function. Start and end address of this function.

- **[FUNC][SIZE] Attack_Calculation**
> `Attack_Calculation` function. Size in bytes of this function.

- **[FUNC][STR] Attack_Calculation**
> `Attack_Calculation` function. Text string with the hexadecimal value contained in the function. The bytes of the same instruction are separated by spaces, and two bytes of different instructions are separated using the semicolon character (;).

- **[FUNC][CRC] Attack_Calculation**
> `Attack_Calculation` function. CRC32 of all the binary raw content of this function.

- **[FUNC][ADDR] Establish_Main_Ring_Info**
> `Establish_Main_Ring_Info` function. Start and end address of this function.

- **[FUNC][SIZE] Establish_Main_Ring_Info**
> `Establish_Main_Ring_Info` function. Size in bytes of this function.

- **[FUNC][STR] Establish_Main_Ring_Info**
> `Establish_Main_Ring_Info` function. Text string with the hexadecimal value contained in the function. The bytes of the same instruction are separated by spaces, and two bytes of different instructions are separated using the semicolon character (;).

- **[FUNC][CRC] Establish_Main_Ring_Info**
> `Establish_Main_Ring_Info` function. CRC32 of all the binary raw content of this function.

- **[FUNC][ADDR] Update_Palettes_Status_Outline**
> `Update_Palettes_Status_Outline` function. Start and end address of this function.

- **[FUNC][SIZE] Update_Palettes_Status_Outline**
> `Update_Palettes_Status_Outline` function. Size in bytes of this function.

- **[FUNC][STR] Update_Palettes_Status_Outline**
> `Update_Palettes_Status_Outline` function. Text string with the hexadecimal value contained in the function. The bytes of the same instruction are separated by spaces, and two bytes of different instructions are separated using the semicolon character (;).

- **[FUNC][CRC] Update_Palettes_Status_Outline**
> `Update_Palettes_Status_Outline` function. CRC32 of all the binary raw content of this function.

- **[FUNC][ADDR] Update_Last2colors_Status_Outline**
> `Update_Last2colors_Status_Outline` function. Start and end address of this function.

- **[FUNC][SIZE] Update_Last2colors_Status_Outline**
> `Update_Last2colors_Status_Outline` function. Size in bytes of this function.

- **[FUNC][STR] Update_Last2colors_Status_Outline**
> `Update_Last2colors_Status_Outline` function. Text string with the hexadecimal value contained in the function. The bytes of the same instruction are separated by spaces, and two bytes of different instructions are separated using the semicolon character (;).

- **[FUNC][CRC] Update_Last2colors_Status_Outline**
> `Update_Last2colors_Status_Outline` function. CRC32 of all the binary raw content of this function.

- **[FUNC][ADDR] Establish_Current_Palette_Row_Default_And_Udpate**
> `Establish_Current_Palette_Row_Default_And_Udpate` function. Start and end address of this function.

- **[FUNC][SIZE] Establish_Current_Palette_Row_Default_And_Udpate**
> `Establish_Current_Palette_Row_Default_And_Udpate` function. Size in bytes of this function.

- **[FUNC][STR] Establish_Current_Palette_Row_Default_And_Udpate**
> `Establish_Current_Palette_Row_Default_And_Udpate` function. Text string with the hexadecimal value contained in the function. The bytes of the same instruction are separated by spaces, and two bytes of different instructions are separated using the semicolon character (;).

- **[FUNC][CRC] Establish_Current_Palette_Row_Default_And_Udpate**
> `Establish_Current_Palette_Row_Default_And_Udpate` function. CRC32 of all the binary raw content of this function.

- **[FUNC][ADDR] Spell_Instruction_Status_Outline_Palette_Bits_Set**
> `Spell_Instruction_Status_Outline_Palette_Bits_Set` function. Start and end address of this function.

- **[FUNC][SIZE] Spell_Instruction_Status_Outline_Palette_Bits_Set**
> `Spell_Instruction_Status_Outline_Palette_Bits_Set` function. Size in bytes of this function.

- **[FUNC][STR] Spell_Instruction_Status_Outline_Palette_Bits_Set**
> `Spell_Instruction_Status_Outline_Palette_Bits_Set` function. Text string with the hexadecimal value contained in the function. The bytes of the same instruction are separated by spaces, and two bytes of different instructions are separated using the semicolon character (;).

- **[FUNC][CRC] Spell_Instruction_Status_Outline_Palette_Bits_Set**
> `Spell_Instruction_Status_Outline_Palette_Bits_Set` function. CRC32 of all the binary raw content of this function.

- **[FUNC][ADDR] Update_Status_Outline_Status_Removal**
> `Update_Status_Outline_Status_Removal` function. Start and end address of this function.

- **[FUNC][SIZE] Update_Status_Outline_Status_Removal**
> `Update_Status_Outline_Status_Removal` function. Size in bytes of this function.

- **[FUNC][STR] Update_Status_Outline_Status_Removal**
> `Update_Status_Outline_Status_Removal` function. Text string with the hexadecimal value contained in the function. The bytes of the same instruction are separated by spaces, and two bytes of different instructions are separated using the semicolon character (;).

- **[FUNC][CRC] Update_Status_Outline_Status_Removal**
> `Update_Status_Outline_Status_Removal` function. CRC32 of all the binary raw content of this function.
