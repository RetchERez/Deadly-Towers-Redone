# Deadly Towers: Redone (NES)

A fairness and quality patch for Deadly Towers (USA) by RetchERezzed. It keeps the original rooms, art, enemies and seven-tower quest, and takes out the cheap deaths.

Comes in two versions with the same gameplay:

- **Original Music:** every original song, nothing replaced
- **Revised Music:** seven new songs for Towers 2 to 7 and Rubas; Tower 1 and the guardians keep their original music

**Status:** v1.0 released. Download the zip for the version you want from the [Releases page](https://github.com/RetchERez/Deadly-Towers-Redone/releases). No ROM is included.

<p><img src="screenshots/v1.0/gameplay.gif" width="496"></p>

<p>
<img src="screenshots/v1.0/01_title.png" width="248"> <img src="screenshots/v1.0/02_tower.png" width="248"> <img src="screenshots/v1.0/03_tower_blue.png" width="248">
<img src="screenshots/v1.0/04_tower_purple.png" width="248"> <img src="screenshots/v1.0/05_visible_passage.png" width="248"> <img src="screenshots/v1.0/06_tower_orange.png" width="248">
<img src="screenshots/v1.0/07_status_password.png" width="248">
</p>

## Features

- Falling costs 5 HP and puts you back in the room instead of killing you
- Press Start on the GAME OVER screen to continue right away for 25% of your maximum HP, never below 100; waiting for the title screen and continuing there costs nothing, as in the original
- Maximum HP starts at 150 (was 100); a new game still begins with 100 HP
- About 1 second of safety after a hit (was half a second), plus a short moment of safety when you enter a room
- Knockback is about half as far and pushes you away from what hit you
- Sword shots fly 50% faster
- The first two swords hit slightly harder
- Tough enemies have less health, some only a quarter, and the hardest hits do less damage
- The status screen shows your current password
- The Red Necklace works: it heals you and raises defense for a while (it did nothing before)
- The Blue Scroll always takes you to the same place in a Parallel Zone instead of a random one
- Hidden passages have a small arch you can see
- Music keeps playing through a door when the next room uses the same song
- Fixed the broken wing on flying enemies, a bug in the original game

## New songs (Revised Music only)

| Area | Song |
|---|---|
| Tower 2 | Weight of Iron |
| Tower 3 | Windward Flight |
| Tower 4 | The Incantation |
| Tower 5 | The Clockwork |
| Tower 6 | Roots Beneath |
| Tower 7 | The Seventh Seal |
| Rubas | The False Crown |

## Patching

Use a BPS patcher (Floating IPS or ROM Patcher JS) on your own clean copy of Deadly Towers (USA). Each zip has two patches; pick the one that matches your ROM. Both give the same game.

| Your ROM | CRC32 | Patch |
|---|---|---|
| iNES header | 25225C70 | the `.bps` without a suffix |
| NES 2.0 header (No-Intro) | B2E583AC | the `.bps` ending in `_NES2.0_header` |

| Patched ROM | CRC32 | SHA-256 |
|---|---|---|
| Original Music | A8A29B14 | 62c8786632b240230f10dab2f8807840016b91e23855bdc5bcd9fe4fedb87b94 |
| Revised Music | FCDEC3C7 | 503f6b2d724b4e3ef7d5c04f2419f6f03421b4e38b00228e5c42b226d582c98e |

## Testing and known limits

- Tested with scripts in FCEUmm, with key checks repeated in Mesen 2: all 86 room entrances, all seven guardians and bells, the final bosses and credits, 2,560 Parallel Zone screens, passwords, falls, shops, items and music
- Not yet played by hand from start to finish in one sitting
- Not tested on a real NES or flash cart
- Passwords from the original game were not tested
- Three of the shops have no music, as in the original game

Found a bug? Open an issue with the room, what happened and a screenshot or save state if you can.

Deadly Towers belongs to its owners. This is an unofficial fan patch; no ROM is distributed.
