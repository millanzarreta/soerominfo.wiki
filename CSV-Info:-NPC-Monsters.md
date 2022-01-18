This CSV contains information about the NPC Monsters in the game. In Hack ROMs, usually, to modify the stats or properties of the enemies, the values ​​indicated in this file are modified, but on other occasions, some function is added or changed that modifies the values at runtime, without the need to modify these values, keep it consider. 

A lot of info about the NPC Monsters has been obtained from this page: https://datacrystal.romhacking.net/wiki/Secret_of_Evermore:ROM_map

This CSV contains usually **91 rows** (may vary) of extracted data and a total of **28 columns**. Each row refers to a different NPC monster.

**Suffix added to the CSV file:**
> *_npcinfo*

Detail of the data extracted for each column and a detailed description of it:

- **Index**
> The index of the NPC monster, starting in **0**.

- **NPC Name**
> The name of NPC. This is the name displayed when the NPC is selected as the target of a spell.

- **HP**
> The Health Points stat of the NPC. The upper limit is **32767** and you should not set a value higher than this, as it often causes bugs (most often the NPC becomes immortal).

- **Attack**
> The Attack Points stat of the NPC. Determines the physical damage done.

- **Defense**
> The Defense Points stat of the NPC. Determines the reduction of physical damage taken.

- **Magic Defense**
> The Magic Defense stat of the NPC. Determines the reduction of damage taken from alchemy spells. 

- **Evade**
> The Evade stat of the NPC. Determines the likelihood of evading physical attacks.

- **Hit**
> The Hit stat of the NPC. Determines the likelihood of landing physical attacks.

- **Aggresion Range**
> The Aggresion Range of the NPC. This stat is not well known, it is speculated that it determines the range at which the NPC becomes aggressive towards the player or the dog and attempts to attack.

- **Aggresion Chance Code**
> The Aggresion Chance Code of the NPC. This stat is not well known, it is speculated that it determines the probability of the NPC becoming aggressive and attempting to attack the player or dog when within range.

- **Aggresion Chance (%)**
> The Aggresion Chance Code of the NPC mentioned above but calculated in percent (%).

- **Unique Trait Flags**
> Certain special unique flags that some enemy NPCs may have. If the NPC has no special flags, the value is **0**. Only five flags are known and for some it is not known exactly how it affects the behavior: *Bit 0 = FLAG01_TARSKULL_SALABOG (unknown alteration)*; *Bit 1 = FLAG_MINUS30_HIT_PENALTY_VS_AI_PLAYER_CHARACTER (-30 Hit penalty vs. AI Player Character)*; *Bit 2 = FLAG03_ROCK (unknown alteration)*; *Bit 3 = FLAG04_BRIDGE (unknown alteration)*; *Bit 4 = FLAG_PROJECTILE_ATTACKS_WONT_HIT (projectile attacks won't hit)*

- **Unique Trait Flags Desc**
> String describing the NPC's unique trait flags mentioned above. The possible flags are the following (it can have more than one):
> - `NONE`
> - `(FLAG01_TARSKULL_SALABOG)`
> - `(FLAG_MINUS30_HIT_PENALTY_VS_AI_PLAYER_CHARACTER)`
> - `(FLAG03_ROCK)`
> - `(FLAG04_BRIDGE)`
> - `(FLAG_PROJECTILE_ATTACKS_WONT_HIT)`
> - `(UNKNOWN_FLAGS)`

- **Attack Properties**
> If **0** the attack is normal. If it is **different from 0**, the attack has special characteristics.

- **Attack Properties Desc**
> String describing the NPC's attack properties mentioned above. The possible values are the following:
> - `Normal`
> - `If hits, don't do normal damage, but grab and do a few rounds of periodic damage`
> - `Don't attempt attack if Insect Incense possessed`
> - `If hits, 1/4 chance of inflicting Poison`
> - `Don't attempt attack if Insect Incense possessed + If hits, 1/4 chance of inflicting Poison`
> - `If hits, 1/8 chance of inflicting Plague`
> - `If hits, inflicts Poison`
> - `If hits, 1/8 chance of inflicting Plague, 1/8 chance of inflicting Confound, 3/4 chance of inflicting nothing`
> - `(unknown)`

- **Experience**
> The experience points that the NPC grants to the player when defeated.

- **Money**
> The number of coins the NPC awards to the player upon defeat. The currency type cannot be specified. The type of currency corresponding to the region in which the NPC is located will be awarded.

- **Chanze Prize Drop Code**
> This code determines the chance that the NPC will drop a prize after being defeated.

- **Chanze Prize Drop (%)**
> The Chanze Prize Drop of the NPC mentioned above but calculated in percent (%).

- **Chargeup limit**
> The Chargeup Limit of the NPC.

- **Chargeup gain per frame**
> The Chargeup value stat of the NPC. Is the Chargeup that the NPC gains per frame. I don't know exactly how this stat works. I speculate that this stat and the Chargeup Limit may be related to the cooldown of the NPC to re-perform some actions (such as attacking or even casting certain spells), but I don't know if this is really the case or how it works exactly. 

- **Unknown maybe collision related**
> The purpose of this value is currently unknown. It is speculated that it may be related to the collisions.

- **Palette**
> The color palette used by the NPC.

- **Death Script - NoSpoils**
> Related to the Script that is executed when the NPC dies and leaves no spoils.

- **Death Script - Spoils**
> Related to the Script that is executed when the NPC dies and leaves spoils.

- **Block Script**
> Related to the Script that is executed when the NPC blocks a physical attack from the player.

- **[PTR] NPC Stats**
> Pointer to the NPC Stats (the address in ROM where the NPC stats are located).

- **[PTR] NPC Name**
> Pointer to the NPC Name (the address in ROM where the NPC name string is located).
