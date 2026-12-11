**Empire 2026** is a modern reimagining of the classic strategy game Empire. It keeps the core that made the original unforgettable: a vast map, readable unit icons, slow-burn territorial strategy, and the emotional weight of veteran units that survive against the odds. Around that core it adds clear tile graphics in a pixel or classic style instead of ASCII, mouse-driven controls, and a command panel that makes managing units and production smooth without overwhelming the player.

## Release v0.75

Version 0.75 is the first tagged release. Download it from the [v0.75 release page](https://github.com/joealessi/Empire/releases/tag/v0.75). The download is `Empire2026-v0.75-win-x64.zip` for 64-bit Windows: unzip it anywhere and run `Empire.exe`.

## The game

You begin with one city, two armies and a tank, in a large and mostly unknown world, against up to seven computer opponents. Every unit matters.
- **Land.** Armies secure ground, tanks break fronts, and artillery shells from a distance but must be placed with care. Sappers build new bases and bridges, and miners open the mines that pay for machines.
- **Sea.** Patrol boats guard coastlines, and submarines lurk along shipping lanes until a destroyer's sonar finds them.
- **Air.** Long-range bombers fly planned strike missions that need real foresight and protection. Fighter escorts and tankers make deep strikes possible, at a cost. Anti-aircraft guns, and the fog of war, mean you can never be sure what waits beyond your scouting range.
- **Spies** walk among the enemy looking like ordinary armies, until they give themselves away by attacking.

The war now reaches into orbit. Satellites watch the map from above, live a limited time and fall back to earth, damaging whatever lies beneath them. Repair missions keep them up, and anti-satellite weapons bring them down. An orbital station takes troops aloft in shuttles and lands them behind enemy lines. Nuclear missiles can be fired at a city, and missile defences, on the ground or in orbit, may stop them.

Every empire has to pay its way. Gold comes from cities; steel, oil and uranium come from mines that pay only while their supply lines hold. Every unit beyond what its home city or base supports costs upkeep. A market trades surplus for gold, and prices follow scarcity. Cities and bases spend their people on **civic upgrades**: Industry, walls, watchtowers, housing, roads and highways, High Technology, missile defence and more.

**ENN**, the Enterprise News Network, reports the war on a small television at the top of the screen: battles, first contacts, cut supply lines, launches, falls and nuclear strikes, with commentators. It never reveals what your fog of war hides.

The pace remains thoughtful. Turns have weight. The map slowly reveals itself. Veterans emerge not because you ground experience but because they *survived* decisions you still remember twenty turns later, and when one is promoted, you name it.

This project is built in C# and WPF, with a clear separation between the deterministic strategy engine and the user interface. Every rule is explicit and inspectable: the odds of a fight are shown before you attack, and every outcome can be explained.

This is a strategy game where nothing is disposable, information is precious, and the battlefield tells its own stories. The goal isn't to make Empire "bigger", but to make it as good as you remember it being.

## Where to start

- [Units](Units): every land, sea, air and space unit, with its numbers, costs and rules.
