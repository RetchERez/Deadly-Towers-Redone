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
<img src="screenshots/v1.0/07_status_password.png" width="248"> <img src="screenshots/v1.0/08_zone_entrance.png" width="248"> <img src="screenshots/v1.0/09_zone_guide.png" width="248">
</p>

## Features

- Falling costs 5 HP and puts you back in the room instead of killing you
- Continuing after GAME OVER costs nothing, whether you press Start right away or wait for the title screen: you keep your maximum HP, Ludder, items and bells, and return with 100 HP
- You walk up to 60% faster
- Maximum HP starts at 150 (was 100); a new game still begins with 100 HP
- About 1 second of safety after a hit (was half a second), plus a short moment of safety when you enter a room
- Knockback is about half as far and pushes you away from what hit you
- Sword shots fly 50% faster
- The first two swords hit slightly harder
- Tough enemies have less health, some only a quarter, and the hardest hits do less damage
- Enemies move more steadily: they hold a direction instead of shaking back and forth
- The beasts waiting beside three outdoor doors no longer kill a new hero in one or two touches
- The status screen shows your current password
- The Red Necklace works: it heals you and raises defense for a while (it did nothing before)
- The Blue Scroll always takes you to the same place in a Parallel Zone instead of a random one
- Lost in a Parallel Zone? Press Select: the status screen shows which door to take next, and how many screens are left, for both the way out and the nearest shop (down is the gap in the floor in front of you)
- Parallel Zone entrances and secret floor passages, invisible in the original, are marked with a dark grate
- Hidden tower passages have a small arch you can see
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
| Original Music | 47D2545D | a9926297e3d1d854b3ec131d4f814aaf4825f0eccac18fd5570343d71d066580 |
| Revised Music | 13AE0C8E | e630d494db24b4437f13e3dc07d80d36a6242b66364cfa4212393a5956d1b4d5 |

## Testing and known limits

- Tested with scripts in FCEUmm, with key checks repeated in Mesen 2: continuing with every combination of bells, all 86 room entrances, all seven guardians and bells, the final bosses and credits, 2,560 Parallel Zone screens, the zone guide followed to the exit and a shop in all ten zones, passwords, falls, shops, items and music
- Not yet played by hand from start to finish in one sitting
- Not tested on a real NES or flash cart
- Passwords from the original game were not tested
- Ludder and items are not part of the password, as in the original: they are kept while the console stays on, but not after you turn it off
- Three of the shops have no music, as in the original game

Found a bug? Open an issue with the room, what happened and a screenshot or save state if you can.

Deadly Towers belongs to its owners. This is an unofficial fan patch; no ROM is distributed.
