Spawning monsters and creating monster spawns is an integral part of Arganium.  They supply pressure on the Marines to continually move forward, find Secrets, and activate Hackswitches.

## Level Editing
Spawning monsters relies on having monster spawns in a map.  These are located under *Things -> Properties -> ... -> Map Spot*.  In order to work with the spawnEnemy.acs code an appropriate tag number must be assigned.  The current convention is <*Tag of the Area, 1-9*>*1*.  You may place as many Enemy Spawners as you wish, but be warned that when spawning they will all spawn the chosen enemy type.

## Script Control
To control monster spawns you'll use the "Arganium SpawnEnemy" script.  It takes a number of variables:
* *Spawner*:  tag number of this Area concatenated with 1.
* *MonstType*:  number of the monster to spawn.
* *Fog*:  whether to set the NoFog value.  Zero by default to show fog on spawn, can be set to one to remove Fog. (optional)
* *MonstID*:  unique monster identifier, almost never needed.  Defaults to zero if not specified. (optional)

__Usage Examples__
> pukename "Arganium SpawnEnemy" 11 2

This spawns a monster type 2 at all Enemy Spawners in the first Area with teleport fog and MonsterID 0.

> pukename "Arganium SpawnEnemy" 61 1 0 999

This spawns a monster type 1 at all Enemy Spawners in the sixth Area with no teleport fog and MonsterID 999.
