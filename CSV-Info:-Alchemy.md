This CSV contains information about the Alchemy formulas in the game.

A lot of info about the Alchemy formulas has been obtained from this page: https://datacrystal.romhacking.net/wiki/Secret_of_Evermore:ROM_map

This CSV contains usually **35 rows** (may vary) of extracted data and a total of **22 columns**. Each row refers to a different alchemy formula.

**Suffix added to the CSV file:**
> *_alchemyinfo*

Detail of the data extracted for each column and a detailed description of it:

- **Index**
> The index of the Alchemy formula, starting in **0**.

- **Alchemy Name**
> The name of the Alchemy formula. This is the name displayed in the game in the menus and texts that refer to this alchemy formula.

- **Alchemy Description**
> The description of the Alchemy formula.

- **Spell Might Value**
> The base power of the Alchemy formula. The higher the value, the greater the effect (damage/healing), although the final effect usually will depend on the level of the formula.

- **TargetFlags**
> Flag that determines who this spell can be cast on. Really funny and unexpected things can happen if this parameter is changed! (also some bugs).

- **TargetFlags Description**
> String with the description of the TargetFlags mentioned above. The possible values are:
> - `Allies: Boy, Dog or multiple Boy & Dog (dog not selectable if dead)`
> - `Allies: only Boy allowed`
> - `Allies: only multiple Boy & Dog allowed (don't select him if it's dead)`
> - `Allies: only multiple Boy & Dog allowed (selects him both alive or dead)`
> - `Enemies: any enemy single target or multiple`
> - `Enemies: multiple is forced, all enemies on screen`
> - `Objects: boulders`
> - `Objects: hidden paths`
> - `Allies: only dead Dog allowed`
> -  `Allies: only one target allowed, Boy or Dog`
> - `(unknown)`

- **Ingredient1 Index**
> All alchemy spells use two ingredients. This is the index of the ingredient number **1** of the alchemy formula.

- **Ingredient2 Index**
> All alchemy spells use two ingredients. This is the index of the ingredient number **2** of the alchemy formula.

- **Ingredient1 Name**
> This is the name of the ingredient number **1** of the alchemy formula mentioned above.

- **Ingredient2 Name**
> This is the name of the ingredient number **2** of the alchemy formula mentioned above.

- **Ingredient1 Cost**
> The amount of ingredient number **1** that the alchemy formula consumes per use.

- **Ingredient2 Cost**
> The amount of ingredient number **2** that the alchemy formula consumes per use.

- **Influence Type**
> Integer representing the influence type of the alchemy formula. Although this categorization has not been ultimately used in the game, it is present in the ROM data. This parameter classifies an alchemy formula as a *direct attack* spell, a *healing* spell, or a miscellaneous (*other*) spell.

- **Influence Type Desc**
> String that describes the influence type of the aforementioned alchemy formula. Its value can be:
> - `Direct Attack`
> - `Healing`
> - `Other`
> - `(unknown)`

- **Learned Alchemy Flags (Addresses)**
> This field contains the memory address where it is stored if the user has learned this alchemy formula. This memory address refers to a single byte.

- **Learned Alchemy Flags (Bit weights)**
> The memory address mentioned above refers to a single byte (8 bits). Only 1 bit is needed to indicate if the user has (**1**) or has not (**0**) learned the alchemy formula, so this byte has the capacity to indicate if up to 8 alchemy formulas have been learned. As the memory address of this byte is the same for these spells, the value of this field (*Bit weights*) is necessary to indicate which bit is the one that points to this alchemy formula.

- **[PTR] Behaviour Script**
> Pointer to the Alchemy Formula Behaviour Script function (the address in ROM where the Alchemy Behaviour Script is located).

- **[PTR] Invocation Script**
> Pointer to the Alchemy Formula Invocation Script function (the address in ROM where the Alchemy Invocation Script is located).

- **[PTR] Sprite Info**
> Pointer to the Alchemy Formula Sprite Info (the address in ROM where the Alchemy Sprite Info is located).

- **Unknown maybe Sprite related**
> The purpose of this value is currently unknown. It is speculated that it may be related to its Sprite.

- **[PTR] Alchemy Name**
> Pointer to the Alchemy Formula Name (the address in ROM where the Alchemy name string is located).

- **[PTR] Alchemy Description**
> Pointer to the Alchemy Formula Description (the address in ROM where the Alchemy description string is located).
