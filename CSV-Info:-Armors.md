This CSV contains information about the Armors in the game. In Hack ROMs, usually, to modify the base defense or properties of the armors, the values ​​indicated in this file are modified, but on other occasions, some function is added or changed that modifies the values at runtime, without the need to modify these values, keep it consider. 

A lot of info about the Armors has been obtained from this page: https://datacrystal.romhacking.net/wiki/Secret_of_Evermore:ROM_map

This CSV contains usually **40 rows** (may vary) of extracted data and a total of **10 columns**. Each row refers to a different Armor.

**Suffix added to the CSV file:**
> *_armorinfo*

Detail of the data extracted for each column and a detailed description of it:

- **Index**
> The index of the Armor, starting in **0**.

- **Armor Name**
> The name of the Armor. This is the name displayed in the game in the menus and texts that refer to this armor.

- **Defense Effective Value**
> The base defense value of the Armor. The higher the value, the more physical damage is mitigated, so less physical damage is taken, although the final damage will depend on other factors as well. The armor's defense value is added directly to the character's defense value (although the added value can be modified by charm Armor Polish). This is the effective defensive value of the armor, but the value displayed in the menus comes from another value.

- **Defense Visual Value**
> The visual value of the base defense value of the Armor that is displayed in menus.

- **Default Sell Price**
> The sale value of the armor. This value is fixed for all currency types, being the value always the same regardless of the currency type. The type of currency the armor will be sold for will depend on the region where the sale is taking place.

- **Unknown_Pointer1**
> The purpose of this value is currently unknown, although it is known to be a pointer.

- **Unknown_Value1**
> The purpose of this value is currently unknown.

- **[PTR] Sprite Info**
> Pointer to the Armor Sprite Info (the address in ROM where the Armor Sprite Info is located).

- **[PTR] Data Info**
> Pointer to the Armor Data Info (the address in ROM where the Armor data info is located).

- **[PTR] Armor Name**
> Pointer to the Armor Name (the address in ROM where the Armor name string is located).
