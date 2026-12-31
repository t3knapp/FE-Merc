# Decisions

<!-- Significant decisions only. Newest on top. -->

<!--
## YYYY-MM-DD - <decision>

- **Why:**
- **Alternatives rejected:**
-->

## 2026-12-31 - FE-Merc is the home, FE_RH is for reuse

- **Decided by Tyler:** "One of my repos is another project, added for context or reuse of resources", and "Correct" to that being `FE_RH`
- **So:** tools are copied from it on purpose, piece by piece, and nothing is changed there

## 2026-12-31 - Leaning: Lex Talionis as the base

- **Status:** a lean, not yet final. Tyler: "Kk I lean lt due to support", and an engine of our own is weighed first. Before that Tyler asked to talk about limits first, tried a game made with the engine on the phone, and said "Yeah works good". Tyler has not said whether a real GBA romhack matters
- **Later that day:** Tyler agreed that things fixed in an engine may not suit this game, and asked whether Lex Talionis can handle such a world map. A throwaway test says yes ([DESIGN.md](DESIGN.md#what-we-tried)). Still open
- **Why:** free walking and the combat are there, no save limit, quicker to write and test
- **The price:** not a romhack, a close copy of the original's feel, and The Colosseum's build tools stay behind
- **Alternatives rejected:** The Sacred Stones and its decompilation as a GBA romhack, FEBuilderGBA alone, the C skill system. Reasons are in [DESIGN.md](DESIGN.md#5-stack-and-why)

## 2026-12-31 - A successor takes over when the captain dies

- **Decided by Tyler,** on a card: "A successor takes over" (B37)
- **Why:** the band is the hero, and a long game survives one bad roll
- **Alternatives rejected:** the story ending with the captain

## 2026-12-31 - The player picks the goals

- **Decided by Tyler,** on a card: "Goals you pick" (B36)
- **Why:** it fits a sandbox and gets to a playable game soonest
- **Alternatives rejected:** a growing threat with a finale, and both with the threat later. A threat can still be added after version 1

## 2026-12-31 - One figure on a zoomed-out world map

- **Decided by Tyler:** "The open word aspect should be "zoomed out" like the party travels together in an overworld like final fantasy I think" (B1, B2, B4, B5)
- **So:** the band walks freely as one figure, step by step, and other bands step along with it
- **Alternatives rejected:** roads between towns, and walking close up over a land made of many regions

## 2026-12-31 - Community art, and the full battle animations stay

- **Decided by Tyler:** "Yeah for sure on the community art. I think for now I wanna keep the animations" (B43)
- **Read by Claude:** this is a free fan game. Tyler hasn't said whether selling it ever matters
- **Alternatives rejected, for now:** fights shown only on the map with small figures
