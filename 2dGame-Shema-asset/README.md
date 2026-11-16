# Zombie TD - Schema and Assets
Game data and asset notes for the Zombie Tower Defense iOS game.

## Contents
- `data/`: JSON for towers, zombies, waves, maps and economy (values taken from the game code).
- `schemas/`: what each data file contains, and the planned player profile.
- `assets/`: see below.

## Assets
The game has no image or audio files. Zombies, towers, maps and effects are drawn in code with SpriteKit, and all sound and music is generated in code (a small synthesizer). The only bundled assets are the app icon and accent color in the Xcode asset catalog. The `assets/` folder holds the app icon files and any art or sound added later.

## Related repos
- Front end: https://github.com/adamycoding/zombietowerdf
- Back end: https://github.com/jonathynrusso/2dTowerDefense-Backend
