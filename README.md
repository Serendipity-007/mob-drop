# Mob Drop

A small browser-based top-down action game built with plain HTML, CSS, and JavaScript.

Rescue villagers, fight off monsters, collect weapons, and survive through 10 levels.

## How to Run

### Option 1: Open directly
In most browsers, you can run the game by opening `index.html` directly.

### Option 2: Use a local server
If your browser is strict about local file behavior, serve the folder with any simple static file server and open the site in a browser.

## Objective

Your goal is to rescue all 5 villagers in each level.

To advance:
- survive enemy attacks
- manage health and ammo
- rescue all villagers on the map

There are 10 levels total.

## Controls

### Desktop
- `WASD` or Arrow Keys — move
- Mouse — aim
- Left Click — shoot
- `E` — rescue a villager while in range
- `1`–`5` — switch weapons

### Mobile / Touch
- Tap and drag — move
- Tap an enemy — shoot
- Tap and hold a villager — rescue
- Tap the weapon button — switch weapons

## Gameplay Notes

- You must stay close to a villager to rescue them.
- Rescue takes time and can be interrupted.
- Taking damage can break rescue progress.
- Weapons unlock as you progress.
- Ammo and weapon rewards can appear in chests.
- Enemies get stronger across later levels.

## Weapons

The project currently includes these weapons:
- Pistol
- Shotgun
- Rifle
- Grenade Launcher
- Minigun

## Enemies

The project includes multiple enemy types, including:
- Zombie
- Spider
- Skeleton
- Creeper
- Dinosaur

## Project Structure

Top-level files:
- `index.html` — main page and script loading
- `style.css` — page and canvas styling
- `js/` — game source files

Important JavaScript files:
- `js/game.js` — main loop and game-state flow
- `js/input.js` — keyboard, mouse, and touch input
- `js/player.js` — player movement, health, ammo, and shooting
- `js/enemy.js` — enemy classes and behaviors
- `js/villager.js` — villager rescue logic
- `js/chest.js` — chest interactions and rewards
- `js/weapon.js` — weapon definitions and projectiles
- `js/map.js` — level configuration and obstacle generation
- `js/renderer.js` — drawing helpers
- `js/ui.js` — HUD, title screen, overlays, and credits
- `js/sounds.js` — audio helpers
- `js/collision.js` — collision helpers

## Technical Notes

- This project uses no framework or build step.
- Scripts are loaded directly in `index.html`.
- The game runs on an HTML canvas.
- Input and entity state are managed in plain JavaScript.

## Credits

According to the in-game title and credits screens:
- Created by Jonathan Moore & Mama Moore

## License

No license file was present in the repository at the time this README was created.
