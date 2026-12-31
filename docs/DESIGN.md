# Design

**Status:** DRAFT

<!-- Only Tyler changes this to APPROVED. No implementation code until then. -->

**In one breath:** you lead a small mercenary band through a large land that doesn't wait for you. Walk where you like, take contracts, trade between towns, talk or bluff your way through trouble, and when that fails, fight it out in Fire Emblem combat with people who stay dead.

**How to read this:** *Tyler* marks what Tyler asked for. Everything else is Claude's proposal and open to change, including every name and number. The biggest choices still open are at the top of [section 7](#7-open-questions-and-risks).

## 1. Goal

A Fire Emblem hack about a mercenary band in a vast open world (*Tyler*). It should feel like Dwarf Fortress's hero mode or Battle Brothers, with D&D-style encounters that lead into Fire Emblem combat (*Tyler*). You travel, trade, sell services and complete contracts (*Tyler*). It is made for Tyler to play, mostly on a phone. The base game is still open ([section 5](#5-stack-and-why)).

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
- A great threat or final showdown in version 1. It can be added later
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

- **B36** (*Tyler*)**:** The player picks an ambition, such as "own 5,000 gold" or "kill the Beast of the North". Reaching it gives renown and a new choice.
- **B37** (*Tyler*)**:** When the captain dies, the player names a successor from the band and goes on. The game ends when nobody is left, or when the player retires.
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

### Limits of The Sacred Stones, read from its source

These hold if we build on it. "Can it be raised?" is what we know today, not something we have tried.

| Limit | Number | Can it be raised? | What it means for us |
|---|---|---|---|
| Size of the land | 32 MB cartridge, half of it free | No need. A region of 40 by 38 tiles takes about 3 KB before packing | Hundreds of regions fit. Drawing and filling them is the limit |
| Save memory | 32 KB in all, about 12 KB of it free for the world | **Probably, to 128 KB.** Other GBA games save that way, and emulators [recognize it by a marker in the game](https://zork.net/~st/jottings/GBA_saves.html). The game's saving code would have to be rewritten | Sets how much the world remembers. The draft plans with 8 KB |
| Working memory | 256 KB, nearly all in use. The Colosseum found 5 KB in what link play leaves | Somewhat. Link play holds about 12 KB in all, and the memory for battle animations is idle while traveling | Most of the world stays in save memory and is read when needed |
| One map | about 40 by 38 tiles | Not easily | The land is many regions, and each is one map |
| Fighters in a fight | 51 of ours and 50 enemies saved | No need | Far more than we need |
| Different people | 255 numbers | Not easily | Hired people reuse numbers. Their names and faces live in our own record |
| Classes | 127, all taken | Not easily | New classes replace ones we don't use |
| Stats and health | 31 and 63 | Not easily | Long games need slow growth |
| Speed | A 16.8 MHz processor | No | Fine for dozens of bands an hour. Not for a simulated history of a whole land |

**A first budget for the 8 KB:** 40 towns at 32 bytes, 48 bands at 24, 24 contracts at 16, 16 extra records for the band at 64, 32 named enemies at 24, 40 fallen at 24, and 2 KB spare. That is about 7.4 KB including the spare. There is no room for a full second copy, so each record gets its own check sum, and a save cut off halfway costs one record and not the game.

## 5. Stack and why

**The base is open.** Tyler, 2026-12-31: "let's talk technical limits first before choosing sacred stones for sure." There are two real candidates.

| | The Sacred Stones (US) | [Lex Talionis](https://gitlab.com/rainlash/lt-maker) |
|---|---|---|
| **What it is** | The GBA game, changed. A real romhack | A free engine in Python that looks and plays like GBA Fire Emblem. A fangame, not a romhack |
| **On a phone** | Any GBA emulator, full speed, offline | Since autumn 2026 it [exports to a web page](https://gitlab.com/rainlash/lt-maker/-/blob/master/docs/source/getting_started/Build-For-Web.md) with touch buttons. Starts in 5 to 20 seconds. Saves live in the browser and can be exported |
| **How much the world remembers** | 12 KB, perhaps about 100 KB | No limit that matters to us |
| **People, classes, stats** | 255, 127, 31 | No fixed limits |
| **Free walking** | We build it | Built in: walk a figure over a map, visit marked places, talk to people, and others move by themselves. Time, terrain cost and crossing regions would be ours |
| **Fire Emblem combat** | The original, ready | Rebuilt in the engine, ready: triangle, classes, growths, battle animations, enemy AI |
| **Roads between towns** | In the original | Built in |
| **Assembled battlefields, prices, contracts** | We build them in C | We build them in Python, which is quicker to write and test |
| **What Tyler has already** | Build, tests, art import, all from The Colosseum | Nothing carries over except art and design |
| **Biggest unknown** | Free walking, and the bigger save | Speed of a large world in a phone's browser |

**What keeping the original engine saves:** all of the fighting, menus, animations and sound, plus the tools from The Colosseum. Lex Talionis brings the fighting too, so the real savings of the romhack are the tools, the known speed, and the original's exact feel. The new parts (world, prices, contracts, encounters) are ours to build on either one, and are quicker in Python.

**Claude's recommendation: Lex Talionis, if it runs well on Tyler's phone.** Free walking, the biggest risk of this design, is already there, and the world can grow without a save limit. **The Sacred Stones, if being a real GBA romhack matters to Tyler, or if the phone test disappoints.** The design as drafted fits on it.

**The phone test:** play [Blades of Elibe](https://windwardbound.itch.io/fire-emblem-echoes-blades-of-elibe-part-1), a finished first part made with this engine that [runs in the browser](https://feuniverse.us/t/lex-talionis-fire-emblem-echoes-blades-of-elibe-part-1-22-65-chapters/38070). It shows the speed and feel of ordinary fights, and says nothing about a large world.

**If it is The Sacred Stones**

- **Code: C against the headers of [fireemblem8u](https://github.com/FireEmblemUniverse/fireemblem8u), compiled with [agbcc](https://github.com/pret/agbcc).**
- **Build and tests: Python 3.13,** with the scripts copied from `FE_RH/game` and then changed here: hooks, tables, text, pictures, map painter, community figures and faces, and tests that play the real game in mGBA.
- **Checks:** ruff for lint and format, mypy for types, `unittest` for tests, as in The Colosseum. clang-format for C is a new tool to say yes to.
- **Delivery:** a UPS patch. The game file never goes into the repository.

**If it is Lex Talionis:** Python on our own copy of the engine, with the same checks, delivered as a web page. Sections 4 and 6 would need another pass, and the behaviors in section 3 stay.

| Also looked at | Why not |
|---|---|
| **FEBuilderGBA** | Good for chapters made by hand. Most of this hack is new systems, which are code |
| **[The C skill system](https://feuniverse.us/t/fe8-modern-c-skillsystem-3-3-0-lts/24614)** | Brings many skills we don't need and takes memory we do. The Colosseum went without it too |
| **The Blazing Blade or The Binding Blade** | The same limits of the console, and no world map to start from |

**Has it been done?** We found hacks with random runs on this game: [Hetja's Quest](https://feuniverse.us/t/fe8-hetjas-quest-v0-8-03-000-10-31-2025/20622) picks its path, battles and events at random, and [Illusory Dungeon](https://feuniverse.us/t/fire-emblem-illusory-dungeon-a-fire-emblem-rogue-like-fe8/20754) draws from ready chapters. A short search found no free-roaming world like this one, so nobody has shown us how.

## 6. Milestones

Each one ends in something Tyler can play or see.

- **M0: Setup.** Hooks, pre-commit, CI, docs, the build copied from The Colosseum, one passing test in the real game
- **Spike A: walk.** Move a figure over one region, cross into a second, and save to 128 KB on Tyler's phone (B1, B2). Throwaway code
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

### For Tyler

1. **Which base?** The Sacred Stones or Lex Talionis, compared in [section 5](#5-stack-and-why).
2. **How do you travel?** Drafted as walking freely over the land (B1). The other way is roads between towns, as in the original, which is safer and quicker to build but less open.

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
