This CSV contains information about the Alchemy formulas in the game.

A lot of info about the Alchemy formulas has been obtained from this page: https://datacrystal.romhacking.net/wiki/Secret_of_Evermore:ROM_map

This CSV contains usually **35 rows** (may vary) of extracted data and a total of **22 columns**.

**Suffix added to the CSV file:**
> *_alchemyinfo*

Detail of the data extracted for each column and a detailed description of it:

- **Index**
> The index of the Alchemy formula, starting in 0.

- **Alchemy Name**
> The name of the Alchemy formula. This is the name displayed in the game in the menus and texts that refer to this alchemy formula.

- **Alchemy Description**
> The description of the Alchemy formula.

- **Spell Might Value**
> The base power of the Alchemy formula. The higher the value, the greater the damage, although the final damage will depend on the level of the formula.

- **TargetFlags**
> Flag that determines who this spell can be cast on. Really funny and unexpected things can happen if this parameter is changed! (also some bugs)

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
> String que describe el tipo de influencia de la fórmula de alquimia. Su valor puede ser:
> - `Direct Attack`
> - `Healing`
> - `Other`
> - `(unknown)`

- **Learned Alchemy Flags (Addresses)**
> XXXXXXXXXX

- **Learned Alchemy Flags (Bit weights)**
> XXXXXXXXXX

- **[PTR] Behaviour Script**
> XXXXXXXXXX

- **[PTR] Invocation Script**
> XXXXXXXXXX

- **[PTR] Sprite Info**
> XXXXXXXXXX

- **Unknown maybe Sprite related**
> XXXXXXXXXX

- **[PTR] Alchemy Name**
> XXXXXXXXXX

- **[PTR] Alchemy Description**
> XXXXXXXXXX
