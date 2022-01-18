This CSV contains information about the Call Bead spells in the game.

A lot of info about the Call Bead spells has been obtained from this page: https://datacrystal.romhacking.net/wiki/Secret_of_Evermore:ROM_map

This CSV contains usually **16 rows** (may vary) of extracted data and a total of **13 columns**. Each row refers to a different call bead spell.

**Suffix added to the CSV file:**
> *_callbeadinfo*

Detail of the data extracted for each column and a detailed description of it:

- **Index**
> The index of the Call Bead spell, starting in **0**.

- **Call Bead Spell Name**
> The name of the Call Bead spell. This is the name displayed in the game in the menus and texts that refer to this call bead spell.

- **Spell Might Value**
> The base power of the Call Bead spell. The higher the value, the greater the effect (damage/healing), although the final effect will normally depend on other factors as well.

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

- **Influence Type**
> Integer representing the influence type of the call bead spell. Although this categorization has not been ultimately used in the game, it is present in the ROM data. This parameter classifies a call bead spell as a *direct attack* spell, a *healing* spell, or a miscellaneous (*other*) spell.

- **Influence Type Desc**
> String that describes the influence type of the aforementioned call bead spell. Its value can be:
> - `Direct Attack`
> - `Healing`
> - `Other`
> - `(unknown)`

- **[PTR] Invocation Script**
> Pointer to the Call Bead Spell Invocation Script function (the address in ROM where the Call Bead Spell Invocation Script is located).

- **[PTR] Sprite Info**
> Pointer to the Call Bead Spell Sprite Info (the address in ROM where the Call Bead Spell Sprite Info is located).

- **[PTR] Sprite Related**
> The purpose of this value is currently unknown. It is speculated that it may be related to its Sprite (we will call it *Sprite-Related*). This field contains the pointer value to the Call Bead Spell Sprite-Related (the address in ROM where the Call Bead Spell Sprite-Related is located).

- **Unknown Value 1**
> The purpose of this value is currently unknown.

- **Unknown Value 2**
> The purpose of this value is currently unknown.

- **[PTR] Call Bead Spell Name**
> Pointer to the Call Bead Spell Name (the address in ROM where the Call Bead spell name string is located).
