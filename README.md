# Completionist Guides (Alliance)

A community addon for [Polestar](https://github.com/fitzforge/polestar), the leveling guide addon for
WoW: Forever, by catagris. It is not one of Polestar's own addons and it needs Polestar installed.

The aim: when every guide in the pack is finished, an Alliance character has done every quest
the reference data knows how to guide, in every zone, dungeons and raids included. It is not a fast
leveling route: it is every quest, in an order that keeps walking back to a minimum. 4,201 of the
4,412 quests the data lists for the Alliance are handed in by a guide.

The guides are generated: a custom route planner decides which quests go in which guide and in what
order, and Polestar's own drafter writes each guide. If a step sends you to the wrong spot or a route
feels awkward, please report it.

## What is in it

155 guides, 109 of them on one line that leads from guide to guide.

| Guides | What they are |
|---|---|
| The first four | The starting zones: Elwynn Forest and Stormwind, Dun Morogh and Ironforge, Teldrassil and Darnassus, Zephras Isle. Start in your own; the others follow. Each ends in its capital. |
| The numbered guides after them | One guide per zone visit, ordered by level and by travel time: among the guides of about the same level, the next is the one Polestar's travel planner reaches soonest (flights, boats and ships counted). A zone whose quests span many levels is visited more than once. "Odd jobs" guides collect the few quests of zones too small for a guide of their own. |
| `dungeon-*` | One per dungeon: the pick-ups, the run, the hand-ins. They stand on the line behind the zone guides that lead to them, and each begins by naming the guide the route goes on with, for when you have no group yet. The way in is an "Enter" step at the entrance. A dungeon that takes more than one trip is split into numbered parts. A dungeon in a Horde city, or with fewer than three Alliance quests, stands off the line. |
| `raid-*`, `attune-*`, `class-*` | Raids, attunements and keys, and each class's quests from level 10 on. Off the line: pick them from the guide list. |
| `event-*`, `pvp-battlegrounds`, `craftsmans-writs` | Seasonal events, battleground quests and Craftsman's Writs. Every step optional; off the line. |
| `unplaced-quests` | A checklist of the quests the reference data names but cannot lead to. |

How the route works:

- A guide stops once in each capital, at its start. Hand-ins that wait for the guide's own work are
  made at the next guide's stop.
- A quest given in one zone and handed in in another is carried: taken where it is given, handed in
  when the route gets to the other zone, at most three guides later. The guide that hands it in has a
  "loose ends" step at its end in case you skipped it on the way.
- The first quests of a dungeon are offered as optional pick-ups where the route passes their giver.
- Group and elite work is behind a choice (do it with a group, or skip it) and comes after the solo
  work of the same hub.
- Tips, where an NPC stands and what to use or click come from Polestar's own guide fixes (players' reports
  and recordings), where they are about the quest and not about Polestar's route.
- The guides are written to be played in order. Starting in the middle works, but hand-ins of quests
  you never took stay hidden.

## Installing

Current releases install only through the [Polestar Client](https://polestar.guide/client), a desktop
app for Windows, macOS and Linux:

1. Install the Polestar Client and let it find the game.
2. Install Polestar from the client, if you do not have it. This pack needs Polestar 0.4.1 or newer.
3. On the client's Community page, search for "Completionist Guides (Alliance)" and install it.
4. Restart the game. The guides appear in the guide menu (`/polestar guides`) under **Community guides**.

Do not unzip a download from GitHub into `Interface/AddOns`: it does not work. That zip holds the guide
source, not a built addon. polestar.guide takes the source, then builds and tests the addon that the
client installs.

The guides are generated with the tools and data of Polestar 0.5.1 and QuestieDB 1.1.16. Polestar loads the
guides for an Alliance character, and a guide's steps when you open it.

## Problems

This pack is made and supported by its author, not by the Polestar team. Report a wrong step, a wrong
place or a bad route at https://github.com/catagris/polestar-completionist-alliance/issues, with the guide's name and the step.

## Building the addon

The guides in `guides/` are generated, so changes are made in the planner, not here. To build the addon
from them, with a Polestar clone:

```sh
forge guide lint        # check the guides
forge release pack      # writes dist/<addon>-<version>.zip
```

## Licence

GPL-3.0 (`LICENSE`). The built addon carries `LICENSE-DATA.txt`, which names the sources of the
reference data in it.
