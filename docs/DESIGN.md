# Design

**Status:** DRAFT

<!-- Only Tyler changes this to APPROVED. No implementation code until then. -->

**In one breath:** you lead a small mercenary band through a large land that doesn't wait for you. Walk where you like, take contracts, trade between towns, talk or bluff your way through trouble, and when that fails, fight it out in Fire Emblem combat with people who stay dead.

**How to read this:** *Tyler* marks what Tyler asked for. Everything else is Claude's proposal and open to change, including every name and number. What is still open is at the top of [section 7](#7-open-questions-and-risks).

## 1. Goal

A Fire Emblem fan game about a mercenary band in a vast open world (*Tyler*). It should feel like Dwarf Fortress's hero mode or Battle Brothers, with D&D-style encounters that lead into Fire Emblem combat (*Tyler*). You travel, trade, sell services and complete contracts (*Tyler*). It is made for Tyler to play in a phone's browser, and it also runs on a PC.

It is built on [Lex Talionis](https://gitlab.com/rainlash/lt-maker), a free engine that plays like the GBA games. So it isn't a romhack in the strict sense, and there is no GBA file ([section 5](#5-stack-and-why)).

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
- Multiplayer
- A GBA version
- New battle animations of our own. We use what the engine brings and the community's free art, with credit (*Tyler*)
- Changing *The Colosseum* (`FE_RH`). We borrow from it, and it stays as it is

## 3. Behaviors

### The world

- **B1** (*Tyler*)**:** The whole band travels as one figure on a zoomed-out map of the land, as in Final Fantasy. From a town the player can walk it in any direction the ground allows, without choosing from a list of chapters.
- **B2:** One tile on this map is about an hour's walk. Each step costs time by terrain: road least, then plains, forest, hills. Mountains and deep water block the way. The screen shows day and hour, and the world moves only when the band moves or rests.
- **B3:** Every new game has the same land and towns, but different contracts, prices, bands, rumors and people for hire. The same seed gives the same start.
- **B4:** Other bands (bandits, monsters, caravans, patrols) are figures on the same map. They take their step when the player does, and either chase, flee or ignore the player.
- **B5:** Meeting a hostile band starts an encounter. If it comes to a fight, the view changes to a battlefield, and afterwards back to the same place on the map.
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

Written for single fighters as in Fire Emblem. Tyler wants the combat to "flow like an FE game" and is thinking about squads, see [Which combat](#which-combat). B21, B24 and B28 change with that choice.

- **B21:** Fights use Fire Emblem's rules: player and enemy phases, weapon triangle, hit and critical chances, terrain.
- **B22:** The battlefield matches where the band stands: forest in a forest, a bridge at a crossing, streets in a town.
- **B23:** Battlefields are put together from hand-made pieces, so two fights in the same kind of place usually differ. Every one lets both sides reach each other.
- **B24:** A fight brings up to 8 of the band and up to 16 enemies.
- **B25:** The band can retreat by leaving over its own map edge. Whoever is left behind is lost, and the contract may fail.
- **B26:** Enemies who are losing badly can flee or yield. The player can let them go, rob them or hire one.
- **B43** (*Tyler*, "for now")**:** A clash plays as a full Fire Emblem battle animation, with both fighters large on their own screen. The player can turn this off and see it on the map, or skip it.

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
- **B39:** The game saves by itself in the world and during a fight. Closing the browser at any point and coming back resumes at the last step or action. A choice or roll can't be undone by reloading.
- **B40:** After a new release of the game, a save from the last one still works.
- **B41:** The player can export the save to a file and load it on another device.
- **B42:** On Tyler's phone, walking and fighting stay smooth (30 frames a second or better) with the whole land in play, and a day passing never freezes the screen for more than half a second.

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

**Two halves.** The *world* is plain Python that knows nothing about the engine. The *bridge* shows it on the screen and turns it into fights. The world half can be tested, and played by a computer over thousands of days, without starting the game.

| Part | Half | Job | How sure we are |
|---|---|---|---|
| **Tables** | World | Towns, goods, contracts, encounters, backgrounds, battle pieces, as text files | Sure |
| **World state** | World | Everything that changes, in one structure with a version number | Sure |
| **World clock** | World | Moves the world forward by an hour. The only place where prices, bands and towns change | New, simple rules |
| **Rules** | World | Checks, prices, contracts, wages, moods | New, simple |
| **Battle plan** | World | From ground, encounter and enemies to a grid of terrain and a list of who stands where | New. Must prove that both sides can reach each other |
| **World map** | Bridge | Our own screen inside the engine: the land, the band, other bands, the clock | **Tried, and it works,** see below. Speed on the phone is open. Spike A |
| **Encounter screen** | Bridge | Text, choices, the die | Likely. The engine has dialogue and choices. The die is ours |
| **Battle builder** | Bridge | Turns a battle plan into a map and units in the engine | **Tried in small, and it works:** a map made while running, a fight on it, and back. A save made in such a fight needs one small change in the engine to load. Joining pieces well is open. Spike B |
| **Fight** | Engine | Fire Emblem combat, animations and enemy AI | There |
| **Aftermath** | Bridge | The only way a fight changes the world | New, simple |
| **Band** | Both | Units in the engine, with background, quirks, mood, injuries and deeds in the world | Likely |

**Rules between parts**

- A fight never changes the world directly, only through the aftermath.
- Contracts, rumors and named enemies point to records in the world state, so nothing is promised that doesn't exist.
- The world half never imports the engine. A check enforces it.
- Our code lives in the game's own project folder, where the engine loads a game's custom code and its web export packs it. Where the engine has no opening for us, we keep a small, listed patch.

### Limits of Lex Talionis

Read from its source and guides on 2026-12-31. Tyler tried a game made with it on the phone: "Yeah works good". That was ordinary fights, not a large world.

| Limit | What we know | What it means for us |
|---|---|---|
| People, classes, stats | No fixed numbers. Caps are settings | The design sets them, not the engine |
| What the world remembers | No limit in the engine. Saves live in the browser's storage, and a button exports them | B41 matters: clearing browser data deletes a save |
| One map | No fixed size for our world map, since we draw only what is on the screen. A battlefield is kept as one picture | The land can be one map of 256 by 256 tiles or more, without regions |
| Speed | Python in a browser is much slower than on a PC, and can't do two things at once. [Measured below](#what-we-measured) | **The main limit.** The world moves in small slices while you walk. B42 is measured on the phone in every milestone |
| Start | 5 to 20 seconds, by its guide | Fine |
| Size of the download | itch.io allows 500 MB and 1,000 files | Fine |
| Offline | The page loads Python from the web | Needs a connection to start |
| Changes in the engine | It is still being actively developed | We stay on one version and move up on purpose |

### What we tried

On 2026-12-31 we ran the engine on a server without a screen, with throwaway code. A frame at 30 a second has 33 ms.

**A Final Fantasy style world map** as a screen of our own: a land of 256 by 256 tiles, the band as one figure, and other bands taking a simple step whenever it does.

| Bands | A usual frame | The slowest |
|---|---|---|
| 50 | 0.1 ms | 3 ms |
| 400 | 0.1 ms | 2 ms |

**There and back:** the band walked, met an enemy, and the engine built a battlefield that wasn't in its files. A hero fought there with the engine's own rules, won and gained experience. Then the world map came back at the same hour, and the hero had kept the experience. A save made in the middle of that fight didn't load at first, because the engine looks for the map in its files. With a small change it did.

**The engine's own walking mode** is meant for towns. It moves figures smoothly and plans their ways again and again: 50 bands on 60 by 60 tiles took 18 ms, and 62 ms on 120 by 120. We don't need it for the land. It may suit walking around inside a town.

**What this doesn't show:** the pictures were plain colors, the bands' steps were simple, and nothing ran on a phone. In a small test, Python built for browsers was about 3.6 times slower than normal Python on the same server, and a phone is slower again. Even so there is a lot of room.

## 5. Stack and why

**Not decided.** Tyler leans to Lex Talionis ("Kk I lean lt due to support"), then agreed that things fixed in an engine may not suit this game, and wasn't sure that it can handle a zoomed-out world map. [It can](#what-we-tried). Claude recommends Lex Talionis, changed wherever we need. The rest of this section is written for it.

### What Lex Talionis does for this design

| Part of the design | There already | We add | Works against us |
|---|---|---|---|
| **Fights** (B21, B24) | Triangle, classes, growths, animations, enemy AI, terrain, fog, permadeath | Balance | - |
| **Retreat, yielding** (B25, B26) | Scripts can remove or change sides of units | The rules | - |
| **Built battlefields** (B22, B23) | Maps and units can be made while the game runs | Joining the pieces | A saved fight looks for its map in the files. A small change |
| **World map** (B1 to B5) | Screens of our own fit in, and lead into a fight and back | The map, the clock, meetings | It thinks in chapters. One place, the end of a fight, needs to lead back to our map |
| **Walking around in a town,** if we want it | Free walking, places to visit, people to talk to | The towns | - |
| **Encounters** (B16 to B20) | Dialogue, choices, 224 script commands | The die, checks, results | Small screen: 240 by 160 dots |
| **Trade** (B13 to B15) | Shops, a market, a shared store, money | Prices that move, load | - |
| **The band** (B27 to B32) | Hiring made-up people, stat changes, tiredness, class changes, a book of records | Backgrounds, wages, mood, wounds, deeds | - |
| **Contracts, factions, rumors, memory** | Nothing | All of it | - |
| **Saving** (B39 to B41) | Saves, saving in a fight, export in the browser | The world's own part | - |

### Which combat

Tyler, 2026-12-31: "I do want the combat to flow like an FE game. Maybe more like symphony of war, or maybe we add our own take on it."

| | Single fighters | Small groups (our own take) | Full squads |
|---|---|---|---|
| **Like** | Fire Emblem | Between the two | Symphony of War |
| **One figure on the battlefield is** | One person | A named fighter with up to two followers | A leader and up to eight others, in rows |
| **A clash** | One against one | The leaders trade blows as in Fire Emblem, and each follower adds one strike or takes one blow | Everyone acts by themselves, and you watch |
| **You decide** | Every blow | Every clash, and who follows whom | Who is in a squad, and where it goes |
| **The band** (now 16 people) | 8 fight | 12 to 15 fight, as 4 or 5 groups | Only 2 squads, so it must grow to 40 or more |
| **People and deaths** | Everyone matters | Named fighters matter most, and followers can rise to be one | Single people blur |
| **On a phone** | Up to 8 moves a turn | 4 or 5 moves a turn | Few moves, long clashes, tiny figures |
| **Lex Talionis brings** | All of it | The map, turns, terrain, classes, animations. It knows a partner who strikes along, one for each side. We widen the clash, its preview and its picture | The map, turns, terrain and classes. We write the clash, preview, picture, squad screen and how the enemy judges a clash |
| **An own engine brings** | Nothing, we write it all | Nothing, we write it all | Nothing, we write it all |

The code that decides and shows a clash is about 4,700 lines of the engine's 109,000. Full squads replace most of that part, and leave the rest. **So squads make Lex Talionis less of a gift, but don't turn the choice around.**

**Claude's recommendation: small groups.** It keeps the flow of Fire Emblem, feels like leading a band and not eight heroes, gives nameless hirelings a place, and needs fewer moves on a phone. It can start as single fighters (M2) and add followers later, so nothing is lost if it isn't fun. We would try it on paper or in a spike before building on it.

**How followers would look in a battle animation**

- **They stand behind their leader,** a little back and to the side, partly covered. The engine already draws one partner like this, 20 dots behind. We add a second, further back.
- **They act in turn, never all at once.** The leader's exchange plays first, in full. Then each follower steps in for one strike with their usual animation. That keeps the picture readable on 240 by 160 dots.
- **A follower who takes a blow** changes places with the leader for that hit. The engine does this for a partner too.
- **A follower who falls** plays the usual death and the place stays empty.
- **The price is time.** Two full groups could show up to four extra strikes in a clash. So follower strikes need a shorter form or faster playback, and B43 lets the player skip.
- **Full squads** don't fit this way. Up to 18 figures at the usual size have no room on the screen, so they would need small figures or a new kind of scene. Keeping the animations speaks for single fighters or small groups.

### An engine of our own

There are two ways to make one.

| | Lex Talionis, changed by us | From the Sacred Stones source | From nothing |
|---|---|---|---|
| **What it is** | Python, free to change (MIT) | The original's C code, run without a GBA | Our own code, for example for the web |
| **Fights on day one** | Yes | Yes, and exactly the original's | No. Rules, AI, animations, menus, sound and saves come first. Lex Talionis spends about 109,000 lines on its engine. We would need a part of that |
| **The world: contracts, prices, bands** | We build it | We build it, in C | We build it |
| **Speed** | The main limit | Very fast | As fast as we make it |
| **Limits** | None that are fixed | Save and memory limits could go. But 127 classes, 255 people and stats of 31 are packed into its records, and each has to be widened by hand | None |
| **Phone** | Any browser | [One port](https://github.com/kalasyan/fire-emblem-ss-recomp) runs on Android and PC, [another](https://github.com/FT775/fe8-pc-port) on Windows and Linux only. We found none for iPhone or the web | Any browser |
| **Rights** | The engine is clear. Art from the original games is not | The original's code has no license, so nobody can grant the right to use it. The Android port's own layer is GPL-3.0. Players need their own game file | Ours. The art question stays |
| **From The Colosseum** | Art, balance tests, ideas | Also the C rules and what we know of the code | Art, balance tests, ideas |

**What we would really gain**

- **From nothing:** speed, and a base with no odd corners. Nothing the player sees is new, because everything special about this game is built by us in all three cases. The price is a long time before the first fight.
- **From the Sacred Stones source:** the exact original feel, and speed. The ports are only months old, and their code can't be copied into this public repository without care: we would keep our own changes here and fetch the rest, as The Colosseum does.
- **With Lex Talionis** most of the gain of an own engine is there: we may change any line. The world half (section 4) doesn't depend on it, so its rules and tests survive if we ever change the base.

**What would change our mind:** a world map or fights that are too slow on Tyler's phone, or a combat so different that little of the engine's is left. Then an own engine for the web is the next to weigh. The Sacred Stones source fits least, because its limits are fixed in the code.

### The stack

- **Engine: [Lex Talionis](https://gitlab.com/rainlash/lt-maker),** MIT license, at one fixed version (`f3c19a4`, 2026-12-29). A script fetches it, so it isn't copied into our repository.
- **Language: Python 3.12** with pygame-ce 2.5.7, the versions its browser build runs.
- **Tests:** `unittest`. The world half is tested alone. The bridge is tested with the engine's own test harness, which plays a level without a screen.
- **Checks:** ruff for lint and format, mypy for types, as in The Colosseum.
- **Delivery:** the engine's [web export](https://gitlab.com/rainlash/lt-maker/-/blob/master/docs/source/getting_started/Build-For-Web.md), on an itch.io page set to Draft, which only Tyler can open.
- **Art: free community pictures** (*Tyler*), mostly from the [community's collection](https://github.com/Klokinator/FE-Repo) that The Colosseum uses. Each artist is credited, and each one's terms are kept: some pictures may not be edited. We take it as a free fan game. Selling it would need other art.
- **Art stays out of this repository,** which is public. Part of what the engine brings, and much community art, comes from the original games. It is read from the fetched engine and a private folder.

**Why this base.** Fire Emblem combat exists in it, a world map of our own fits into it, the world can grow without a save limit, and rules are quicker to write and test in Python than in C on a GBA. The price is that it isn't a real GBA game, its feel is a close copy and not the original, and most of The Colosseum's tools stay behind.

### What carries over from The Colosseum (`FE_RH`)

| Carries over | Doesn't |
|---|---|
| The community faces, map figures and battle animations we picked, with their credits and terms (`docs/ART.md`). The engine's editor imports GBA animations and portraits | The build: hooks, compiler, ROM and patch scripts |
| The way of testing balance: rules in Python, a computer player, thousands of runs (`devtools/fightsim`) | Tests that press buttons in mGBA |
| Class, item and enemy facts of the original (`docs/library/data`) | C code of the fight rules |
| Ideas as design: legends, epithets, pasts, moments of mercy, how reports and playtests are written | Tables, unless a rule moves over as well |

### Looked at and not taken

| Base | Why not |
|---|---|
| **Fire Emblem: The Sacred Stones** as a romhack | A real GBA game with our tools ready. But only about 12 KB of its save is free for the world (perhaps more with a rewritten save), it has 255 people, 127 classes and stats up to 31, walking would be built from nothing, and everything is C |
| **[Tactile](https://feuniverse.us/t/tactile-srpg-game-engine-and-fexna/10614)**, another engine for games like this | It is set up with Visual Studio, and may not be sold. We found no web version, no walking mode, and no official release after early 2023. A quick look, not a test |
| **FEBuilderGBA** | Good for chapters made by hand. Most of this game is new systems |
| **The C skill system** | Brings many skills we don't need, and has the same GBA limits |
| **The Blazing Blade or The Binding Blade** | The same limits of the console, and no world map to start from |

**Has it been done?** We found romhacks with random runs: [Hetja's Quest](https://feuniverse.us/t/fe8-hetjas-quest-v0-8-03-000-10-31-2025/20622) picks its path, battles and events at random, and [Illusory Dungeon](https://feuniverse.us/t/fire-emblem-illusory-dungeon-a-fire-emblem-rogue-like-fe8/20754) draws from ready chapters. A short search found no free-roaming world like this one, on the GBA or on Lex Talionis, so nobody has shown us how.

## 6. Milestones

Each one ends in something Tyler can play or see.

- **M0: Setup.** Hooks, pre-commit, CI, docs, the engine fetched at its fixed version, one passing test, and an empty game that opens on Tyler's phone
- **Spike A: the world map on the phone.** The land with real pictures, 50 bands, smooth on Tyler's phone (B1, B2, B4, B42). Throwaway code
- **Spike B: battlefields.** Join pieces into a map, fight on it with battle animations, close the browser in the middle and resume (B22, B23, B39, B43). Throwaway code
- **M1: A small land.** World map, clock, three towns, saving (B1, B2, B39, B41)
- **M2: One loop.** A board with "clear a camp", a fight, pay, wages and food, death (B7, B10, B21 to B25, B29, B30, B43). **The first version that is a game**
- **M3: Encounters.** The engine, the die and the first twelve encounters (B16 to B20, B26)
- **M4: The band.** Captain, hiring, backgrounds, quirks, levels, successors (B27, B28, B31, B37)
- **M5: Trade and services** (B6, B12 to B15)
- **M6: A living world.** Bands that move, factions, rumors, seeds (B3 to B5, B33, B35)
- **M7: All contracts,** haggling and renown (B8, B9, B11)
- **M8: Memory.** Deeds, returning enemies, ambitions, the end page (B32, B34, B36, B38)
- **M9: The whole land.** All places and towns, saves that survive a new version (B40), smooth with everything in it (B42), balance, version 1

## 7. Open questions and risks

### For Tyler

1. **Which combat?** Single fighters, small groups or full squads, see [Which combat](#which-combat).
2. **Which engine, finally?** Lex Talionis changed by us, the Sacred Stones source, or our own from nothing, compared in [section 5](#an-engine-of-our-own). Tyler leans to the first.

### Assumed until Tyler says otherwise

- Fights are smaller and quicker than an original chapter: up to 8 against 16, about 5 to 10 minutes
- The tone is grounded and grim with some dry humor, and monsters are rare and frightening
- The land is our own and not Magvel
- Fire Emblem's rules stay as they are at first. Tricks from The Colosseum can come later

### Risks

| Risk | What we do |
|---|---|
| The game is slow in the phone's browser | Spike A measures it first. The world moves only in steps, and bands far away move roughly |
| Built battlefields are dull or unfair | Spike B, larger hand-made pieces, and a check that every map can be crossed |
| The engine changes under us | One fixed version, few patches, and tests at the seams |
| A save is lost with the browser's data | Export to a file (B41), with a reminder now and then |
| The page can't be shown to others, because of art from the original games | It stays a private draft. Sharing it is a separate decision |
| Too much to write. Encounters are what makes the world feel alive | Encounters are plain tables with blanks for names and places. Twelve first, then we see how quickly they repeat |
| The economy breaks: trade beats fighting, or wages crush a new band | The world half runs over thousands of days before anyone plays |
| It grows without end | M2 is a small whole game. After it we can stop at any milestone |
