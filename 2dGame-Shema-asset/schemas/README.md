# Schemas
Each file in `../data/` follows the layouts described here.

## towers.json
- `upgrades`: Bloons-style rules. 3 paths, 5 levels each; one path may reach level 5, a second path up to level 2, the third is locked. Upgrade cost = tower cost x `costMultipliers[level]`, rounded to the nearest $5.
- `towers[]`: `id`, `name`, `cost`, `range` (points, or `"global"`), `fireIntervalSec`, `damage`, `damageType` (bullet, explosive, frost, fire, electric, trap), plus optional `blastRadius`, `chainCount`, `chainRange`, `wireDurability`, `slowFactor`, `slowDurationSec`.

## zombies.json
- `zombies[]`: `id`, `name`, `health`, `reward` (money on kill), `speedFactor` (1.0 = normal), `scale` (drawn size), and `damageMultipliers` per damage type (1.0 = normal, below 1 resists, above 1 is weak).

## waves.json
- 40 waves. Every 10th wave is a boss wave with one Mega Boss; other waves follow the formulas for count, spawn speed and zombie mix.

## maps.json
- `maps[]`: `name`, `difficulty` (Beginner, Intermediate, Hard), `lanes` (number of roads), `blurb`. Road coordinates are defined in the game code (`Map/MapDefinition.swift`).

## economy.json
- `startingMoney`, `baseStartingHealth`.

## player-profile.md (planned)
See `player-profile.md` for the account and progress fields to store once cloud saves are added.
