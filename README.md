# 007: The World Is Not Enough – 7 Bots Hack

A hack for **The World Is Not Enough** (Nintendo 64) that enables **up to 7 bots** in multiplayer matches, and a lot of new features.

<!-- Screenshots: 2x2 grid -->
| | |
|---|---|
| ![Menu](images/screenshot1.png) | ![Team Menu](images/screenshot2.png) |
| ![Gameplay](images/screenshot3.png) | ![Gameplay](images/screenshot4.png) |


## About

A few years ago, I found leftover code in the game suggesting that more than 3 bots may have been planned for multiplayer. This patch is the result of that investigation.

Original discussions:
- [GameFAQs](https://gamefaqs.gamespot.com/boards/914163-007-the-world-is-not-enough/80497023)
- [Shooters Forever](https://www.shootersforever.com/forums_message_boards/viewtopic.php?t=8244)


> **Disclaimer:** This hack is solely intended to improve the **multiplayer** experience. Single player mode has **not been tested** and may not work correctly.


## Usage

Apply `twine_7bots.bps` to the original ROM:

```
007 - The World Is Not Enough (USA).z64
MD5: 9d58996a8aa91263b5cd45c385f45fe4
```

Tested with:
- [Hack64 Patcher](https://hack64.net/tools/patcher.php)
- [RomPatcher by Marc Robledo](https://www.marcrobledo.com/RomPatcher.js/)


## Features

- **1 human + 7 bots** (8 participants) in a single match.
- **All maps, chars, modes and weapons unlocked**: no cheat device required.
- **No more boot and intro screens**: It starts instantly!
- **Neutral skins** and **mixed character types** allowed; two slots may pick the same character.
- **Randomized spawn**: each participant is placed with a small random offset (up to ±0.5 units in X/Z) around the spawn point, so the 8 players don't stack on top of each other.
- **Default AI bot roster**: Default bots are Gabor, Bullion, Lachaise, Renard, King Guard, Cigar Girl and Mercenary.
- A new **Advanced Options** screen with the following categories:  **Bots**, **Guards**, **Player & Ammo**, **Enhancements** and **Debug**:
  - **Bots**
    - **Bot Difficult**: How the bots move, its accuracy and behavior. Options are: Default, Walkers Easy, Easy, Walkers Hard, Hard, Very Hard.
    - **Bot Preferences**: [Normal, Snipers, Pistols, Explosives, Grenades] What kind of weapons the bot will use. The "Grenades" option allows a bot to use Frag and Stick Grenades!
    - **Bot Damage Mult**: 0.5x to 10x; scales explosion damage (the usual cause of instant bot deaths). Use this to make explosive matches.
    - **Bot Speed**: 0.5x, 0.75x, 1x, 1.25x, 1.5x, 2x, 3x, 5x. Above 2x bots steer faster and clamp their step near waypoints so they no longer circle them.
    - **Bot Range**: Default or Sniper; extends bot engagement range with a per-weapon range table, bots will shoot from a long distance! Default is the original behavior.

    ![Bot Range](images/gif4.gif)

    - **Bot Health**: 0.1x to 50x (1x default).
    - **Invis. Bots**: OFF / ON; hides bot bodies while they remain active and hittable. Use this to make matches harder, combined with a no radar option.
  - **Guards**  
    Guards is a new feature from this version, and its experimental. They are npcs from Single Player that spawns in the original spawnpoints of the map, and wander patrolling the area. They are weak and slow, but in a huge number can make some matches impossible to win. In a Capture the Flag scenario, they only spawn in the opposite side of the map, so its harder to pass all of them to take their flag!

    ![Guards](images/gif5.gif)    

    - **Guards**: OFF / ON (default ON); spawns **Bank Security Guard** NPCs that patrol multiplayer maps, fight hostile players and bots, and can be targeted by bots. Each guard has a pink 8×8 radar blip.
    - **Weapon**: Choose what weapon they will use, from 16 weapons (default Wolfram P2K).
    - **Spawn Time**: 1x to 10x (1x slowest, 10x fastest).
    - **Speed**: 1x, 2x, 4x.
    - **Max**: 10, 25, 50, 100, 200 guards (default 50).
  - **Player & Ammo**
    - **Player Health**: 0.1x to 50x (1x default). The health bar take its size from this value, so with more than 1x the bar overflows the drawn area (bug).
    - **Ammo Mult**: 1x, 2x, 4x, 5x, 8x; scales magazine capacity, burst size and rounds per shot (capped at 120 rounds). Above 1x, the burst field (`+0x24`) matches the clip capacity.
    - **Fire rate**: 1x, 2x, 4x, 5x, 10x, 20x, 30x; scales the delay between shots (minimum 1 frame).
    - **Player Speed**: 0.5x, 0.75x, 1x, 2x, 4x, 5x (human only).
    - **Player Jump**: 1x, 2x, 3x, 4x, 5x, 10x, 20x, 50x, 100x.
    - **Invis. Player**: OFF / ON; hides the player from bot and guard targeting/vision. Use to test things.
    - **Aim Range**: OFF / ON; extends Auto Aim to long distances. Use as a handicap.
  - **Enhancements**
    - **Enhanced Radar**: OFF / ON; a slightly larger radar with smaller, better dots. See the difference below:

    | | |
    |---|---|
    | ![Menu](images/screenshot_radardefault.png) | ![Team Menu](images/screenshot_radarenhanced.png) |

    - **Preset**: Adds mist/fog and changes global and local lights and colors. Options are: Default, Blue Fog, Toxic, Sepia, Morning Mist, Red Mist, Blackout, Forest Sunset.

    | | | |
    |---|---|---|
    | ![Blue Fog](images/gif1.gif) | ![Forest Sunset](images/gif2.gif) | ![Toxic](images/gif3.gif)

    - **New spawnpoints**: OFF / ON (default ON); an experimental feature that adds 4 new spawn points in Istanbul (5→9 normal, 8→12 CTF/CTB) and Merchant (11→15 normal, 8→12 CTF/CTB). 
  - **Debug**
    - **Show position**: OFF / ON; displays player 1 x/y/z position and angle overlay.
    - **Bot Info**: OFF / ON; displays each bot's HP/armor, current weapon and current/reserve ammo.

## Bug Fixes

- Removed the engine's **6-participant limit** (the asset list was colliding with the game-mode byte).
- Fixed the **asset-list terminator**: entering a team mode (e.g. Capture the Flag) from boot no longer hangs.
- Participants **4 to 7 are now drawn and can be hit** (they used to be invisible and bullets passed through them).
- Fixed the **bot HUD leaking into the human's view**.
- Fixed a **freeze caused by a floating-point exception** (the objective position was being overwritten by the controller read).
- Fixed the **hang on maps with fewer spawn points than participants**.
- Fixed the **Character Setup screen hang**.
- Fixed the **participant body being marked for deletion**.
- Fixed **friendly fire** handling with 8 players.
- Fixed the **score going to -1** when you are killed in Arena.
- Fixed the **CTF flags not appearing on the posts**.
- Fixed the **4th row of the character list** showing the wrong label.
- Fixed **option value text truncation** ("Slo" / "Low ") after changing an option.
- Fixed **kill/death attribution** when several players damage the same target.
- Fixed the **radar/preset state block** overlapping the live damage table, which could corrupt damage multipliers and trigger the rare random freeze.
- Fixed the **Ammo Multiplier 2x** value and clamped ammo at 120 rounds.
- Fixed the **Normalized explosion damage**: a direct explosion no longer one-shots a bot with boosted health.
- Fixed the **Character Setup giving irrelevant information** by removing the line.
- Fixed the **Maximum Score option turning black** after entering/leaving the Advanced Options menu.
- Fixed the **pause-menu scoreboard in team modes** cutting off the last participant; all 8 players and both team labels now fit.
- Fixed a **crash/black screen caused by the leftover front-end preview view (view 4)** being reused by participant 4.
- Fixed a **crash in the guard radar blips** when invalid/stale actor pointers were present.
- Fixed a **crash from invalid/recycled guard pointers** in the guard target selection (`GUARD_VALID` + `GUARD_PRUNE`).
- Fixed **bots circling waypoints at Bot Speed above 2x** by keeping the retail arrival threshold and clamping the step near waypoints.
- **Bot death vignette** texture loops are skipped (respawn timer 4.0 in multiplayer, bots respawn faster).


## Known Issues

- **Black loading screen**: cosmetic, accepted as a side effect of the fix for the bot HUD.
- **Scoreboard positions on respawn** may still be incorrect (the pause-menu scoreboard layout was fixed).
- Health bar overflows draw area when Player Health is more than 1x.
- **Single player** has not been tested.


## Roadmap

- [x] Make a character's spawn "random" within an area near the Spawn Point
- [x] Bot Health multiplier (0.1x–50x)
- [x] Enhanced Radar (OFF/ON, larger radar with better dots)
- [x] Fix bug in menu entry (Maximum Score turning black)
- [x] Visual presets / "Night" mode (Blue Fog, Toxic, Sepia, Morning Mist, Red Mist, Blackout, Forest Sunset)
- [x] Fix the rare random freeze
- [x] Fix the pause-menu scoreboard layout (team modes)
- [x] Bot Speed Multiplier (Bot Speed)
- [x] Player Speed Multiplier
- [x] Long-range aiming (Bot Range for bots and Aim Range for Auto Aim)
- [x] Advanced Menu pages: Bots / Guards / Player & Ammo / Enhancements / Debug
- [x] ~~New option: Automatic Weapons (make all weapons automatic)~~ Superseeded by FireRate + Ammo Mult Options
- [ ] Fix missing event messages like Capture the flag warnings
