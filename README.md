# ARK Breeding Calculator (Shro's fork)

A fork of [Crumplecorn's ARK Breeding Calculator](https://github.com/Crumplecorn/ARK-Breeding-Calculator) with more creatures. It works out hatching, maturation and food needs for raising babies in ARK: Survival Evolved (ASE) and ARK: Survival Ascended (ASA).

The calculator is Crumplecorn's work, with contributions from the people in the [original project's history](https://github.com/Crumplecorn/ARK-Breeding-Calculator/commits/master). This fork is unofficial, so please don't report its problems to the original project.

- Original website: http://crumplecorn.com/content/breeding-calculator
- Original source: https://github.com/Crumplecorn/ARK-Breeding-Calculator

## Changes in this fork

Forked from upstream commit [`63368ed`](https://github.com/Crumplecorn/ARK-Breeding-Calculator/commit/63368ed) (5 October 2026). All code changes are in `controller.js`.

### 19 new creatures

Birth and maturation times are at 1x rates.

| Creature | From | Birth | Maturation | Weight | Diet used |
|---|---|---|---|---|---|
| Boaratos | Astraeos | Gestation 7h 56m | 3d 10h 18m | 500 | Omnivore |
| Cerberax | Fantastic Tames | Gestation 9h 55m | 4d 19h 44m | 666 | Carnivore |
| Concavenator | ASA | Egg 5h 00m | 1d 22h 18m | 325 | Carnivore |
| Enigmasaur | Fantastic Tames | Egg 1h 07m | 1d 22h 18m | 300 | Chitin |
| Gargantar | Dragontopia | Egg 5h 00m | 3d 20h 36m | 950 | Omnivore |
| Grand Tortugar | Astraeos | Egg 3h 30m | 3d 5h 30m | 2250 | Omnivore |
| Griffin | Ragnarok (breedable in ASA only) | Egg 2h 56m | 3d 20h 36m | 280 | Carnivore |
| Khoron | Dragontopia | Egg 5h 00m | 3d 20h 36m | 400 | Carnivore |
| Lumina | Dragontopia | Egg 5h 00m | 3d 20h 36m | 350 | Carnivore |
| Maeguana | Astraeos | Egg 1h 26m | 1d 22h 18m | 400 | Omnivore |
| Nanuqo | Dragontopia | Egg 5h 00m | 3d 20h 36m | 575 | Carnivore |
| Phoenix | Scorched Earth (breedable in ASA only) | Egg 33s | 2d 6h 28m | 324 | Sulfur |
| Pyraxus | Dragontopia | Egg 5h 00m | 3d 20h 36m | 515 | Carnivore |
| Qilin | Dragontopia | Egg 5h 00m | 3d 20h 36m | 400 | Herbivore |
| Silvanor | Dragontopia | Egg 5h 00m | 3d 20h 36m | 575 | Herbivore |
| Umbra | Dragontopia | Egg 5h 00m | 3d 20h 36m | 350 | Carnivore |
| Vitryon | Dragontopia | Egg 5h 00m | 3d 20h 36m | 450 | Carnivore |
| Xeranox | Dragontopia | Egg 5h 00m | 3d 20h 36m | 550 | Carnivore |
| Zuffin | Dragontopia | Egg 5h 00m | 1d 1h 02m | 200 | Carnivore |

### Food fix

- **Desmodus and Bloodstalker:** raw meat now gives 10 food instead of 15. It has its own food entry, so scavengers that share the old value, such as Araneo, are unchanged.

## Where the numbers come from

- **Stats:** the ARK Dev Kit export from [arkutils/Obelisk](https://github.com/arkutils/Obelisk), version 103.5.1. [ARK Smart Breeding](https://github.com/cadon/ARKStatsExtractor) uses the same data.
- **Breedability and diets:** the [ARK Official Community Wiki](https://ark.wiki.gg).
- **Raw meat value for Desmodus and Bloodstalker:** the wiki, confirmed by Shro from playing.

### Not fully confirmed

- **Diets** of the new creatures come from their adult diets on the wiki. What the babies accept has not been tested for each one.
- **Phoenix and Griffin** food rates are the ASE values, because the ASA export lists none for them.
- **Phoenix** egg time (33 seconds) is what the export says, and has not been checked in game.
- **Blood pack cooldown** is not simulated. Several babies sharing one trough or Maewing may need raw meat as well.

### Not included

- **Aquatica creatures:** no published food consumption rates were found.
- **Achatina:** breeding was enabled in ASE patch 338.23 and rolled back in 338.24.
- **Aberrant, X-, R- and Tek variants:** use the normal version of the creature.

## Running it locally

The page expects to be served from `/breeding/`, so opening `index.html` directly loses its styling. Clone this repository into a folder named `breeding`, then start a web server from the folder that contains it:

```
git clone https://github.com/TheShro/ARK-Breeding-Calculator.git breeding
python -m http.server 8000
```

Then open http://localhost:8000/breeding/index.html

## Licence

MIT. The original copyright notice (Copyright (c) 2016 Crumplecorn) and licence are kept unchanged in [LICENSE.txt](LICENSE.txt), and this fork's changes are released under the same licence.

ARK is a trademark of its respective owner. This project is not affiliated with or endorsed by Studio Wildcard or Snail Games.
