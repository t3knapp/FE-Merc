# Design

**Status:** DRAFT

<!-- Only Tyler changes this to APPROVED. No implementation code until then. -->

**In one breath:** you lead a small mercenary band through a large land that doesn't wait for you. Walk where you like, take contracts, trade between towns, talk or bluff your way through trouble, and when that fails, fight it out in Fire Emblem combat with people who stay dead.

**How to read this:** *Tyler* marks what Tyler asked for. Everything else is Claude's proposal and open to change, including every name and number. The three choices that shape the most are at the top of [section 7](#7-open-questions-and-risks).

## 1. Goal

A hack of Fire Emblem: The Sacred Stones (US) about a mercenary band in a vast open world (*Tyler*). It should feel like Dwarf Fortress's hero mode or Battle Brothers, with D&D-style encounters that lead into Fire Emblem combat (*Tyler*). You travel, trade, sell services and complete contracts (*Tyler*). It is made for Tyler to play, on a phone or any GBA emulator.

What each inspiration brings:

| From | We take | We leave |
|---|---|---|
| **Battle Brothers** | Contracts, wages and food, hiring nobodies, injuries, renown, permanent death | Hex combat, long equipment lists |
| **Dwarf Fortress hero mode** | Go anywhere, rumors that lead to real places, named enemies who remember you, deeds the world talks about | A world simulated in full detail |
| **D&D** | A situation, several ways through it, a visible die roll, and the right person for the job | Classes and spells from the rulebook |
| **Fire Emblem** | All combat: grid, weapon triangle, classes, growths, animations | Chapters, a fixed cast, a linear story |

## 2. Non-goals

- A linear story with chapters and cutscenes
- A map invented from nothing in each new game. The land is hand-made, and who and what is in it changes
- Simulating every inhabitant. Towns, factions and bands are simulated, single villagers are not
- Running an estate or holding a castle
- Multiplayer, or several saved games at once. One band uses the room of all three
- New battle animations of our own. We use the original's and the community's free ones, with credit
- Changing *The Colosseum* (`FE_RH`). We copy tools from it, and it stays as it is

## 3. Behaviors

### The world

- **B1:** From a town, the player can walk the band's figure over a map of the land in any direction the ground allows, across region borders, without choosing from a list of chapters.
- **B2:** Each step costs time by terrain: road least, then plains, forest, hills. Mountains and deep water block the way. The screen shows day and hour.
- **B3:** Every new game has the same land and towns, but different contracts, prices, bands, rumors and people for hire. The same seed gives the same start.
- **B4:** Other bands (bandits, monsters, caravans, patrols) are visible on the map, move while time passes, and either chase, flee or ignore the player.
- **B5:** Touching a hostile band starts an encounter. Moving away in time avoids it.
- **B6:** Each town has a kind (village, market town, castle, port) that decides which services it offers, and a condition that changes: a raided town has fewer goods and higher prices until it recovers.

### Contracts and services

- **B7:** Each town's board offers up to three contracts, each showing the job, the place, the days left, the pay and a danger of one to three skulls.
- **B8:** The first version has five kinds: clear a camp, escort a caravan, deliver a parcel, hunt a named beast, defend a town.
- **B9:** The player can haggle once for each contract. It is a visible roll: success raises the pay, failure lowers the giver's opinion.
- **B10:** Finishing a contract pays gold and raises renown and that town's opinion. Failing or letting it lapse lowers both, and the town remembers.
- **B11:** Higher renown opens contracts with more skulls and better pay.
- **B12:** Between contracts the band can sell a service in town for a day's pay: guard duty, healing, training the militia. What is on offer depends on who is in the band.

### Trade

- **B13:** Towns buy and sell trade goods at prices set by what they make and lack, so a good bought where it is made sells for more where it is short.
- **B14:** Selling a lot of one good in one town lowers its price there, and the price recovers over days.
- **B15:** The band can carry a limited load. Goods, food and spare gear share it.

### Encounters

- **B16:** An encounter shows a situation in words and two to four choices. At least one choice never needs a roll.
- **B17:** A choice with a roll shows who will try it, their bonus and the number needed before the player commits. Then it shows the die: d20 plus bonus against that number.
- **B18:** Bonuses come from the person's stats, class and background, so a former thief is better at a lock than a knight is.
- **B19:** A result can change the fight that follows: more or fewer enemies, who surprises whom, where each side starts, or no fight at all.
- **B20:** The player can always see how a fight looks on paper (danger in skulls) before choosing to fight.

### Fights

- **B21:** Fights use Fire Emblem's rules: player and enemy phases, weapon triangle, hit and critical chances, terrain.
- **B22:** The battlefield matches where the band stands: forest in a forest, a bridge at a crossing, streets in a town.
- **B23:** Battlefields are put together from hand-made pieces, so two fights in the same kind of place usually differ. Every one lets both sides reach each other.
- **B24:** A fight brings up to 8 of the band and up to 16 enemies.
- **B25:** The band can retreat by leaving over its own map edge. Whoever is left behind is lost, and the contract may fail.
- **B26:** Enemies who are losing badly can flee or yield. The player can let them go, rob them or hire one.

### The band

- **B27:** The player makes a captain at the start: name, look, background and one of several starting bands.
- **B28:** The band holds up to 16 people. They are hired in towns, and each has a name, face, class, background and one or two quirks.
- **B29:** Everyone draws daily wages and eats. Without pay or food their mood falls, and someone whose mood is at the bottom leaves.
- **B30:** Someone who falls in a fight is dead or badly hurt, by a roll. Dead is for good. An injury lowers a stat for some days, or for good if it is bad.
- **B31:** People gain experience and levels, and change class at a town that can teach it.
- **B32:** Deeds are remembered: who killed the named beast, who survived which fight. A page shows each person's story, and the fallen stay on a memorial.

### The world remembers

- **B33:** Each faction and town has an opinion of the band that changes prices, contracts and whether its patrols attack.
- **B34:** An enemy leader who escapes can come back later, stronger, by the same name, and mentions the last meeting.
- **B35:** Taverns give rumors. Each points to something that is really on the map at that moment.

### Goals, death and saving

- **B36:** The player picks an ambition, such as "own 5,000 gold" or "kill the Beast of the North". Reaching it gives renown and a new choice.
- **B37:** When the captain dies, the player names a successor from the band and goes on. The game ends when nobody is left, or when the player retires.
- **B38:** The end shows what became of the band: days, deeds, the fallen and the wealth.
- **B39:** The game saves by itself in the world and during a fight. Switching off at any point and coming back resumes there. A choice or roll can't be undone by reloading.
- **B40:** After a new release of the hack, a save from the last one still works.

## 4. Architecture

```
            +------------------- the world clock --------------------+
            |  towns, prices, factions, bands, contracts, rumors     |
            +--------+----------------------------------^------------+
                     | what is near                     | results
                     v                                  |
   travel map --> encounter (words, choices, d20) --> battle builder --> FE fight
        ^            |        no fight                                      |
        +------------+--------------- aftermath: loot, wounds, deaths <-----+
```

| Part | Job | How sure we are |
|---|---|---|
| **Tables** (text files in the repo) | Towns, goods, contracts, encounters, classes, backgrounds, battle pieces | Sure. The Colosseum works this way |
| **World state** | One compact record of everything that changes, with a version number | Sure about the method. Its size is the main limit |
| **World clock** | One function that moves the world forward by an hour. The only place where prices, bands and towns change | New, simple rules |
| **Travel map** | Shows a region and moves figures over it | **Unproven.** Plan: use the engine's own battle map view for it. First spike |
| **Encounter engine** | Runs an encounter from a table: text, choices, checks, results | Likely. Menus and dialogue exist |
| **Battle builder** | Terrain, encounter result and enemy list in, map and units out | **Partly proven.** The Colosseum fills fights at run time from tables. Joining map pieces is new. Second spike |
| **Fight** | The original's engine with our hooks | Sure |
| **Aftermath** | The only way a fight changes the world | New, simple |
| **Band** | The game's own units, plus our record of background, quirks, mood, injuries and deeds | Likely |

**Rules between parts:** a fight never changes the world directly, only through the aftermath. Contracts, rumors and named enemies point to records in the world state, so nothing is promised that doesn't exist. The world clock and all rules for prices, checks and contracts are plain C without screen code, so the same source is also compiled on a PC and tested over thousands of days in seconds.

### Limits, read from the game's source

| Limit | Number | What it means for us |
|---|---|---|
| Save memory | 32 KB in all | The original's second and third saved games, link arena and extra map take about 12 KB. That is the room for our world. The budget is 8 KB |
| Free working memory | about 5 KB found in The Colosseum | The world doesn't fit in it. Most of it stays in save memory and is read from there, or we free screens we don't use |
| One map | about 40 by 38 tiles | The world is many regions, each one map. Twelve regions make about 18,000 tiles |
| Fighters saved in a fight | 51 of ours, 50 enemies | Far more than we need |
| Different people | 255 numbers | Hired people reuse numbers, so their names and faces live in our own record |
| Classes | 127, all taken | New classes replace ones we don't use |
| Stats and health | 31 and 63 | Long games need slow growth |
| Cartridge | 32 MB, of which the original fills 16 | Plenty for maps, words and art |

"Vast" is therefore limited by save memory and by how much we write and draw, not by the cartridge.

**A first budget for the 8 KB:** 40 towns at 32 bytes, 48 bands at 24, 24 contracts at 16, 16 extra records for the band at 64, 32 named enemies at 24, 40 fallen at 24, and 2 KB spare. That is about 7.4 KB including the spare. There is no room for a full second copy, so each record gets its own check sum, and a save cut off halfway costs one record and not the game.

## 5. Stack and why

- **Base: Fire Emblem: The Sacred Stones (US).** It is the one GBA game in the series with a world map and roaming monsters. Its source has been decompiled, which a hack this far from the original needs. Tyler already has a working way to build, test and play such a hack on a phone.
- **Code: C against the headers of [fireemblem8u](https://github.com/FireEmblemUniverse/fireemblem8u), compiled with [agbcc](https://github.com/pret/agbcc).**
- **Build and tests: Python 3.13,** with the scripts copied from `FE_RH/game` and then changed here: hooks, tables, text, pictures, map painter, community figures and faces, and tests that play the real game in mGBA.
- **Checks:** ruff for lint and format, mypy for types, `unittest` for tests, as in The Colosseum. clang-format for C is new, and is a new tool to say yes to.
- **Delivery:** a UPS patch. The game file never goes into the repository.

| Looked at | Why not |
|---|---|
| **[Lex Talionis](https://lt-maker.readthedocs.io/)**, a Fire Emblem engine in Python | The strongest rival: no GBA limits at all. But it isn't a romhack, its [guide](https://lt-maker.readthedocs.io/en/latest/source/guides/setup_tutorials/How-To-Play-LT-Games.html) treats Android as a side path, and none of Tyler's tools carry over. It is the fallback if the two spikes fail |
| **FEBuilderGBA** | Good for chapters made by hand. Most of this hack is new systems, which are code |
| **[The C skill system](https://feuniverse.us/t/fe8-modern-c-skillsystem-3-3-0-lts/24614)** | Brings many skills we don't need and takes memory we do. The Colosseum went without it too |
| **The Blazing Blade or The Binding Blade** | No world map to start from |

**Has it been done?** We found hacks with random runs on this game: [Hetja's Quest](https://feuniverse.us/t/fe8-hetjas-quest-v0-8-03-000-10-31-2025/20622) picks its path, battles and events at random, and [Illusory Dungeon](https://feuniverse.us/t/fire-emblem-illusory-dungeon-a-fire-emblem-rogue-like-fe8/20754) draws from ready chapters. A short search found no free-roaming world like this one, so nobody has shown us how.

## 6. Milestones

Each one ends in something Tyler can play or see.

- **M0: Setup.** Hooks, pre-commit, CI, docs, the build copied from The Colosseum, one passing test in the real game
- **Spike A: walk.** Move a figure over one region and cross into a second (B1, B2). Throwaway code
- **Spike B: battlefields.** Join pieces into a map and fight on it (B22, B23). Throwaway code
- **M1: One region.** Walk, clock, three towns, saving (B1, B2, B39)
- **M2: One loop.** A board with "clear a camp", a fight, pay, wages and food, death (B7, B10, B21 to B25, B29, B30). **The first version that is a game**
- **M3: Encounters.** The engine, the die and the first twelve encounters (B16 to B20, B26)
- **M4: The band.** Captain, hiring, backgrounds, quirks, levels, successors (B27, B28, B31, B37)
- **M5: Trade and services** (B6, B12 to B15)
- **M6: A living world.** Bands that move, factions, rumors, seeds (B3 to B5, B33, B35)
- **M7: All contracts,** haggling and renown (B8, B9, B11)
- **M8: Memory.** Deeds, returning enemies, ambitions, the end page (B32, B34, B36, B38)
- **M9: The whole land.** All regions and towns, saves that survive a new version (B40), balance, version 1

## 7. Open questions and risks

### For Tyler, most important first

1. **How do you travel?** Drafted as walking freely over the land (B1). The other way is roads between towns, as in the original, which is safer and quicker to build but less open.
2. **What if the captain dies?** Drafted as a successor taking over (B37). The other way is that the story ends with the captain, as in Dwarf Fortress.
3. **Is there an end?** Drafted as open-ended, with ambitions you pick (B36). The other way is a great threat that grows and must be faced.

### Assumed until Tyler says otherwise

- Fights are smaller and quicker than an original chapter: up to 8 against 16, about 5 to 10 minutes
- The tone is grounded and grim with some dry humor, and monsters are rare and frightening
- The land is our own and not Magvel
- Fire Emblem's rules stay as they are at first. Tricks from The Colosseum can come later

### Risks

| Risk | What we do |
|---|---|
| The travel map doesn't work in the battle view, or feels slow | Spike A comes first. Roads between towns is the way back |
| Built battlefields are dull or unfair | Spike B, larger hand-made pieces, and a check that every map can be crossed |
| The world doesn't fit in the save, or in working memory | A fixed budget for both, checked by the build. Spike A measures how fast save memory can be read |
| Too much to write. Encounters are what makes the world feel alive | Encounters are plain tables with blanks for names and places. Twelve first, then we see how quickly they repeat |
| The economy breaks: trade beats fighting, or wages crush a new band | The rules run on a PC over thousands of days before anyone plays |
| It grows without end | M2 is a small whole game. After it we can stop at any milestone |
