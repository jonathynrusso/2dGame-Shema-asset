# Schemas
Each file in `../data/` follows the layouts described here.

## towers.json
- `upgrades`: Bloons-style rules. 3 paths, 5 levels each; one path may reach level 5, a second path up to level 2, the third is locked. Upgrade cost = tower cost x `costMultipliers[level]`, rounded to the nearest $5.
- `towers[]`: `id`, `name`, `cost`, `range` (points, or `"global"`), `fireIntervalSec`, `damage`, `damageType` (bullet, explosive, frost, fire, electric, trap), `upgradePaths` (the three path names), plus optional `blastRadius`, `chainCount`, `chainRange`, `wireDurability`, `maxWiresPerTower`, `slowFactor`, `slowDurationSec`, `notes`.
- `ability` (Ice, Grenadier, Tesla only): `name`, `cost`, `cooldownSec`, `effect`. One-tap insta-ability, used on the selected tower during a wave.

## zombies.json
- `zombies[]`: `id`, `name`, `health`, `reward` (money on kill), `speedFactor` (1.0 = normal), `scale` (drawn size), and `damageMultipliers` per damage type (1.0 = normal, below 1 resists, above 1 is weak).

## waves.json
- 40 waves. Every 10th wave is a boss wave with one Mega Boss; other waves follow the formulas for count, spawn speed and zombie mix.

## maps.json
- `maps[]`: `name`, `difficulty` (Beginner, Intermediate, Hard), `lanes` (number of roads), `blurb`. Road coordinates are defined in the game code (`Map/MapDefinition.swift`).

## economy.json
- `startingMoney`, `baseStartingHealth`.

## global-upgrades.json
- Permanent upgrades bought with scrap (5 per wave survived, +100 for a win). `costs` is the price of level 1 to 5, the same for every upgrade. `upgrades[]` lists the four upgrades and what each level adds.

## remote-balance-example.json
- The shape of the `balance_json` Remote Config parameter (see the back end repo, `docs/remote-config.md`). Values override the numbers in towers.json and zombies.json; anything left out keeps its built-in default.

## player-profile.md
- The player data the game stores (cloud save, global upgrades, guest profile).
