A place for all things weapons

## Manufacturer Descriptions

* Dickshot = Massive weapons that break apart, room clearing type weapons like the BFG, high RISKvsREWARD

* Judicium = Few shots big damage / Jakobs, Judicium parts will have additional Crit bonus

* Elidia = Tech/organic with DoT, probably quicker firing that other manus 
 
* DaBoom = TORGUE basically, slow fire rate to balance the AoE damage from the weapons

***

## Item stats:

### base stats:
Base stats are stored in data_stores.py one for each weapon type. these wil;l be the lowest possible values for any weapon, however, part modifiers
may reduce these values further but consider base stats a level 1 white weapon.


### part modifiers:

part modifiers are loosely based off of the manufacturer spesific quirks (see descriptions above) these add or reduces various elements based off of the particular part which has been modified for example: 
   a barrel modification will effect:
      * accuracy
      * damage
      * bullet speed
      * barrel count (how many bullets are fired with each shot)

   where as the body modification effects:
      * fire rate
      * damage
      * reload time

### level and rarity increases:

this will be handled by a preset formular which will need to closely align with monster scalling to prevent weapons out DPS'ing enemies or doing little to no damage to them relative to thier health pool.

contained within items.py which is called when the items is first spawned it works as follows:

`
self.stat_increase_per_lvl = {

            'damage+': 1.25,

            'fire_rate': 1, # does not increase by level only increased by 'body' part modifiers

            'accuracy+': 0.1, 

            'clip_count+': 0.5,

            'reload_time': 1, # does not increase only increased by 'clip' part modifiers

            'total_ammo+': 2,

            'crit_damage_modifier': 1 # only increased by certain weapon parts

            }`

this may need to be put into data_stores,py and utilize a library in a library structure so that level increases are different per weapon type. (SMG, Assault rifle ,etc) then use:

`self.statincrease_per_level = lvl_modifier['SMG']`

***

## Critical hit workings:

### critical hit formula: 

`formula = (BaseDamage x 2) x (1 + critcal_bonuses)`

weapon level bonuses are calculated as part of the BaseDamage (pre-add)
critical_bonuses calculated from weapon parts and character bonuses (post add)

eg: a lvl 5 Judicium Sniper (base damage of 10) with Judicium Barrel and Grip: 10 x 1.25 per level (compounded)

`crit = (1.25 x (1.25 x (1.25 x (1.25 x (1.25 x 10))))) = 30.51 (30 BaseDamage [rounded down using !math.floor])`

`30 x 2 x (1 + 0.5 + 0.2 + 0.1) = critcal hit of 108 (around 3.5x BaseDamage)`

the "1" is always used in the post-add to keep bonuses positive otherwise multiplying by 0.x would decrease damage and if there are no additional bonuses from parts, the damage is multiplied by 1 (no change)

### ¿how do we trigger critical hits?

   *  purely random chance !random.randint(1,40) % 9 == 0:
   *  character stat (certain classes have a inherantly higher chance/percentage)
   *  weapon stat (possibly more likely with snipers/pistols. less likely with rockets and quick-fire weapons)
   *  based off enemy stat (crit damage chance as a percentage !if random.randint(1,100) in Range(1,20): [20% chance] )
   *  based off of hit-marker location [headshot, heartshot, etc .. weak points basically) (would required multiple hitboexes per sprite)
   *  based of "back attack" : if the enemy if facing the other direction then hits from behind = crit 

***

