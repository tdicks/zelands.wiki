A place for all things weapons

## Critical hit workings:

### critical hit formula: (BaseDamage x 2) x (1 + critcal_bonuses)
weapon level bonuses are calculated as part of the BaseDamage (pre-add)
critical_bonuses calculated from weapon parts and character bonuses (post add)

eg: a lvl 5 Judicium Sniper (base damage of 10) with Judicium Barrel and Grip: 10 x 1.25 per level (compounded) (1.25 x (1.25 x (1.25 x (1.25 x (1.25 x 10))))) = 30.51 (30 BaseDamage [rounded down using !math.floor])

30 x 2 x (1 + 0.5 + 0.2 + 0.1) = critcal hit of 108 (around 3.5x BaseDamage)

the "1" is always used in the post-add to keep bonuses positive otherwise multiplying by 0.x would decrease damage and if there are no additional bonuses from parts, the damage is multiplied by 1 (no change)

### ¿how do we trigger critical hits?

*  purely random chance !random.randint(1,40) % 9 == 0:
*  character stat (certain classes have a inherantly higher chance/percentage)
*  weapon stat (possibly more likely with snipers/pistols. less likely with rockets and quick-fire weapons)
*  based off enemy stat (crit damage chance as a percentage !if random.randint(1,100) in Range(1,20): [20% chance] )
*  based off of hit-marker location [headshot, heartshot, etc .. weak points basically) (would required multiple hitboexes per sprite)
*  based of "back attack" : if the enemy if facing the other direction then hits from behind = crit 

