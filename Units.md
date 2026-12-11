Every piece in Empire 2026 v0.75, grouped by where it fights. Each page gives the unit's numbers as the game's code has them, what it costs to build and to keep, where it can be built, and the rules that apply only to it.

## Land

- [Army](Army): the cheap foot soldier; holds ground, garrisons cities, crosses mountains.
- [Tank](Tank): the main attacking unit on land; strong against armies, kept off mountains.
- [Artillery](Artillery): fires at range without reply; fragile up close.
- [Anti-Aircraft](Anti-Aircraft): a ground unit with a large bonus against aircraft.
- [Sapper](Sapper): builds bases and bridges, and cuts enemy supply lines.
- [Miner](Miner): builds mines on steel, oil and uranium.
- [Spy](Spy): looks like an ordinary army to the enemy until it attacks.

## Sea

- [Patrol Boat](Patrol-Boat): cheap coastal craft; weaker on the open ocean.
- [Destroyer](Destroyer): escort and submarine hunter, with sonar.
- [Submarine](Submarine): dives out of sight and torpedoes ships.
- [Battleship](Battleship): the strongest gun at sea; batters coastal cities.
- [Carrier](Carrier): a floating airfield for eight aircraft.
- [Transport](Transport): carries six land units across water.

## Air

- [Fighter](Fighter): fast, short-ranged; escorts bombers and hunts them.
- [Bomber](Bomber): flies planned strike missions against structures and units.
- [Tanker](Tanker): refuels a bombing run in the air.

## Space

- [Orbiting Satellite](Orbiting-Satellite): sweeps a wide strip of the map each round.
- [Geosynchronous Satellite](Geosynchronous-Satellite): watches one area from a fixed station.
- [ASAT Satellite](ASAT-Satellite): destroys an enemy satellite, and itself with it.
- [Comms Satellite](Comms-Satellite): protects your supply lines from sappers in its footprint.
- [Missile Defence Satellite](Missile-Defence-Satellite): stops enemy ICBMs aimed inside its footprint.
- [Orbital Station](Orbital-Station): the base in orbit that shuttles dock with.
- [Shuttle](Shuttle): lifts two land units to the station and lands them anywhere.
- [ICBM](ICBM): a nuclear missile fired from a city or base.
- [Satellite Repair Mission](Satellite-Repair-Mission): adds rounds to a satellite's life in orbit.

## Reading the unit pages

**Life** is how many hits a unit can take. **Power** and **Toughness** are its attack and defence. **Movement** is the movement points it gets each turn. **Vision** is how many squares it sees in every direction.

**Combat.** In each round of a fight both sides roll 1 to 100.
- The attacker adds 5 × its Power and subtracts 5 × the defender's Toughness.
- The defender adds 5 × its own Power and subtracts 5 × the attacker's Toughness.
- The defender also adds its terrain bonus: mountain +10, hills +5, forest +3, coastal water +2. It adds +10 when it stands on a structure.
- Either side adds +5 if it is a veteran, and any matchup bonus listed on its page. A matchup bonus counts whichever side attacked.

The higher score wins the round, and the loser loses 1 life; a tie costs both sides 1. An attack lasts at most 3 rounds, so both units can survive it. The odds are shown before you attack.

**Experience.** A unit that destroys an armed enemy and survives gains 1 to 3 experience: one more than the amount by which the loser's Power plus Toughness beats its own. At 3 it becomes a veteran (+5 on every combat roll). At 6 it becomes elite (+1 Power and +1 Toughness). Destroying an unarmed unit (Power 0) earns nothing.

**Attacking a city, base or mine** is a single strike from an adjacent square. The chance to hit is 30% + 7% × Power − 0.4% × the structure's defence, kept between 10% and 95%. The defence is scaled down as the structure loses life. A hit does 0.6 to 1.4 × Power damage, at least 1. City walls add 50 to the defence, a base's 35 and a mine's 10. Each unit kept inside a city or base adds +3, counting at most 8 units; shuttles and ICBMs are not counted. Bombers use their own hit chance (see [Bomber](Bomber)).

**Movement costs.** On land, plains and open land cost 1, forest 1.5, hills 2 and mountains 3. Tanks, artillery and anti-aircraft cannot enter mountains. A bridge costs a land unit 1. On its owner's road a land unit pays 1 whatever the ground, or 0.75 on a highway, and any vehicle may cross a mountain by road. Every sea square costs a ship 1; a patrol boat pays 1.5 on the open ocean. An aircraft pays 1 for any square. One player may have at most 3 units on a square; satellites are not counted.

**Vision.** Units on the ground, at sea and in the air see in a square around them, and mountains block their line of sight. Satellites see their whole square from orbit, with nothing blocking it. A unit of yours inside one of your [Comms Satellite](Comms-Satellite) footprints sees 1 square further.

**Build points.** A city adds 8 production points a turn and a base 10; the Industry upgrade adds 12.5%. The unit appears when its points are reached. Points left over go to the next item in the queue. A unit's resources, and any populace it takes, are paid when you add it to the queue. Nothing is built while your upkeep goes unpaid.

**Upkeep.** Every unit has a home: the city or base that built it.
- **What a home keeps free.** A city keeps 3 army-class units and 1 machine for nothing. A base keeps 2 army-class units. A mine, or a structure under full siege, keeps none. Among machines, the dearest to keep takes the free place.
- **What everything else pays each turn.** Army class (Army, Spy, Sapper, Miner): 0.2 gold. Mechanized machines: 0.4 gold. Heavy units (Bomber, Carrier, Battleship, Submarine and every satellite): 0.8 gold.
- **Oil.** A machine also burns oil, but only if it takes oil to build: 0.25 a turn, or 0.5 for a heavy unit.
- **If you cannot pay.** A unit with no gold loses 1 life a turn, but never its last. A machine with no oil cannot move; an aircraft in the air loses a life instead. Nothing is built until the bill is met.

See also [Home](Home).
