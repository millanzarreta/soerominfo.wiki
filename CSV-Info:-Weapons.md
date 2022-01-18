This CSV contains information about the Weapons in the game. In Hack ROMs, usually, to modify the base damage or properties of the weapons, the values ​​indicated in this file are modified, but on other occasions, some function is added or changed that modifies the values at runtime, without the need to modify these values, keep it consider. 

A lot of info about the Weapons has been obtained from this page: https://datacrystal.romhacking.net/wiki/Secret_of_Evermore:ROM_map

This CSV contains usually **15 rows** (may vary) of extracted data and a total of **27 columns**. Each row refers to a different Weapons.

**Suffix added to the CSV file:**
> *_weaponinfo*

Detail of the data extracted for each column and a detailed description of it:

- **Index**
> The index of the Weapon, starting in **0**.

- **Weapon Name**
> The name of the Weapon. This is the name displayed in the game in the menus and texts that refer to this weapon.

- **Attack Power**
> The base attack power of the Weapon. The higher the value, the greater the damage, although the final damage will depend on the attack charge power level, the enemy defense, a random variance up or down of 25%, and other factors.

- **Familie**
> Value that indicates to which family the Weapon belongs. **$00** for *Sword*, **$02** for *Axe*, **$04** for *Spear*, and **$06** for *Bazooka*.

- **Familie Desc**
> String indicating the aforementioned family of the Weapon. Its possible values are:
> - `Sword`
> - `Axe`
> - `Spear`
> - `Bazooka`
> - `(unknown)`

- **Obtained Flags (Addresses)**
> This field contains the memory address where it is stored if the user has obtained this weapon. This memory address refers to a single byte.

- **Obtained Flags (Bit weights)**
> The memory address mentioned above refers to a single byte (8 bits). Only 1 bit is needed to indicate if the user has (**1**) or has not (**0**) obtained the weapon, so this byte has the capacity to indicate if up to 8 weapons have been obtained. As the memory address of this byte is the same for these spells, the value of this field (*Bit weights*) is necessary to indicate which bit is the one that points to this weapon.

- **Description**
> The description of the Weapon. Bazooka ammo has no description.

- **Unknown Raw Data [01]**
> The purpose of this value is currently unknown. It is the value number **1** of a list of unknown values.

- **Unknown Raw Data [02]**
> The purpose of this value is currently unknown. It is the value number **2** of a list of unknown values.

- **Unknown Raw Data [03]**
> The purpose of this value is currently unknown. It is the value number **3** of a list of unknown values.

- **Unknown Raw Data [04]**
> The purpose of this value is currently unknown. It is the value number **4** of a list of unknown values.

- **Unknown Raw Data [05]**
> The purpose of this value is currently unknown. It is the value number **5** of a list of unknown values.

- **Unknown Raw Data [06]**
> The purpose of this value is currently unknown. It is the value number **6** of a list of unknown values.

- **Unknown Raw Data [07]**
> The purpose of this value is currently unknown. It is the value number **7** of a list of unknown values.

- **Unknown Raw Data [08]**
> The purpose of this value is currently unknown. It is the value number **8** of a list of unknown values.

- **Unknown Raw Data [09]**
> The purpose of this value is currently unknown. It is the value number **9** of a list of unknown values.

- **Unknown Raw Data [10]**
> The purpose of this value is currently unknown. It is the value number **10** of a list of unknown values.

- **Unknown Raw Data [11]**
> The purpose of this value is currently unknown. It is the value number **11** of a list of unknown values.

- **Unknown Raw Data [12]**
> The purpose of this value is currently unknown. It is the value number **12** of a list of unknown values.

- **Unknown Raw Data [13]**
> The purpose of this value is currently unknown. It is the value number **13** of a list of unknown values.

- **Unknown Raw Data [14]**
> The purpose of this value is currently unknown. It is the value number **14** of a list of unknown values.

- **Unknown Raw Data [15]**
> The purpose of this value is currently unknown. It is the value number **15** of a list of unknown values.

- **Unknown Raw Data [16]**
> The purpose of this value is currently unknown. It is the value number **16** of a list of unknown values.

- **[PTR] Data Info**
> Pointer to the Alchemy Formula Name (the address in ROM where the Weapon data info is located).

- **[PTR] Weapon Name**
> Pointer to the Weapon Name (the address in ROM where the Weapon name string is located).

- **[PTR] Weapon Description**
> Pointer to the Weapon  Description (the address in ROM where the Weapon description string is located). Bazooka ammo has no description.
