# Ogre Battle 64: Person of Lordly Caliber for 3DS

> **BETA, version 0.2.** You can play through the story, but there are still bugs (see Known issues). Please report anything odd.

The N64 strategy RPG, running natively on your New 3DS or New 2DS XL at 30 frames per second.

<p><img src="images/cover.png" alt="Box cover" height="260"> <img src="images/icon-spin.gif" alt="App icon" height="260"></p>

## Support

Donations are very much appreciated, but never required: ☕ [ko-fi.com/mercuryuwu](https://ko-fi.com/mercuryuwu)

## Download

- [Download v0.2 (.zip, 12 MB)](downloads/OgreBattle64-3DS-v0.2.zip)

**No game is included.** You need your own copy of the game, dumped from your own cartridge. Please don't ask for ROMs or share them in issues.

## What's in the download

| File or folder | What it is |
|---|---|
| `OgreBattle64.cia` | The app to **install** with FBI. After installing, the game has its own icon on the HOME Menu. This is the easiest way. |
| `3ds/ogre64/OgreBattle64.3dsx` | The same app for the **Homebrew Launcher**. Only needed if you don't want to install the .cia. |
| `3ds/ogre64/` | The game's own folder on the SD card. **Put your ROM here** (keep its original name). Saves and the log file go here too. |
| `README.txt` | Short install notes. |
| `saves/ (made by the app)` | Your saved games, in `/3ds/ogre64/saves/`. |
| `log.txt (made by the app)` | A log file in `/3ds/ogre64/`. Attach it when you report a bug. |

You only need one of the two app files: the `.cia` (HOME Menu) or the `.3dsx` (Homebrew Launcher).

## Install

Your 3DS needs custom firmware (Luma3DS). Guide: https://3ds.hacks.guide/

**Option A: .cia (recommended)**
1. Unzip the download on your computer.
2. Copy the `3ds` folder to the **root** of your SD card (say yes to merge it).
3. Copy your Ogre Battle 64 ROM into `/3ds/ogre64/` on the SD card.
4. Copy `OgreBattle64.cia` anywhere on the SD card (for example `/cias/`).
5. Put the SD card back, open **FBI**, go to SD, find the .cia and choose *Install and delete CIA*.
6. Go back to the HOME Menu and start **Ogre Battle 64**.

**Option B: .3dsx**
1. Do steps 1 to 3 from Option A (the `3ds` folder and the ROM).
2. The `OgreBattle64.3dsx` is already in `/3ds/ogre64/` after copying the folder.
3. Open the **Homebrew Launcher** and start **Ogre Battle 64**.

## Controls

| 3DS button | Does |
|---|---|
| Circle Pad | Analog stick |
| D-Pad | D-Pad (also moves in menus) |
| A | A (confirm) |
| B | B (cancel) |
| L | Z |
| R | R |
| START | Start |
| X / Y / ZL / ZR | C-Up / C-Left / C-Down / C-Right |
| SELECT | Settings menu (bottom screen) |

### Settings

| Option | What it does |
|---|---|
| SELECT | Opens the settings menu on the bottom screen. |
| Saving | Save in the game like on the N64. Saves are kept in `/3ds/ogre64/saves/`. |

## Requirements

- **New 3DS, New 3DS XL or New 2DS XL.** Old 3DS, 3DS XL and 2DS are **not tested** and will most likely be too slow.
- Custom firmware (Luma3DS) and FBI to install the .cia, or the Homebrew Launcher for the .3dsx.
- Your own ROM of the game: USA, Revision 1.
- Tested on a **New 2DS XL** and in the Azahar 3DS emulator. Other New 3DS models should work the same but haven't been tested.

## Known issues

- **Fixed in 0.2:** the row of white dashes under speech bubbles is gone, and new scenes no longer make the sound freeze for a moment.
- Sound can still dip for a moment on some scene loads.
- When the world map scrolls, bits of the map can show outside the edges of the picture.
- Old 3DS models are not tested.
- This is a beta: other small graphics or sound bugs can happen. Please report them!

## Report a bug

Open a [bug report](../../issues/new?template=bug_report.yml). Please add your 3DS model, the app version, what happened, and the log file `/3ds/ogre64/log.txt` or a photo of the screen.

## Project progress

Ogre Battle 64 is **game 2 of 51** in the plan to bring classic games to the 3DS. PC games come after this list. The order can change, and more games may be added depending on what people ask for. Unreleased games are plans, not promises.

1. Beetle Adventure Racing (Early beta)
2. Ogre Battle 64: Person of Lordly Caliber  ⬅ **this repo** (Beta)
3. Hybrid Heaven
4. Quest 64
5. Super Robot Taisen 64 (English patch)
6. Fire Emblem: The Sacred Stones (GBA)
7. 007: The World Is Not Enough
8. 1080° Snowboarding
9. 40 Winks
10. AeroGauge
11. Automobili Lamborghini
12. BattleTanx: Global Assault
13. Blast Corps
14. Body Harvest
15. Bomberman 64: The Second Attack!
16. Bomberman Hero
17. Chameleon Twist
18. ClayFighter: Sculptor's Cut
19. ClayFighter 63⅓
20. Dr. Mario 64
21. Extreme-G
22. GT 64: Championship Edition
23. Glover
24. Harvest Moon 64
25. International Superstar Soccer 2000
26. Jet Force Gemini
27. Killer Instinct Gold
28. Mario Golf
29. Mario Party 2
30. Mario Tennis
31. Mission: Impossible
32. Mortal Kombat Trilogy
33. Road Rash 64
34. Robotron 64
35. Rocket: Robot on Wheels
36. Rush 2: Extreme Racing USA
37. Sin and Punishment (English patch)
38. Snowboard Kids
39. Snowboard Kids 2
40. Space Station Silicon Valley
41. Star Fox 64
42. Star Wars: Shadows of the Empire
43. StarCraft 64
44. Tetrisphere
45. WWF No Mercy
46. Klonoa: Empire of Dreams (GBA)
47. Metroid Fusion (GBA)
48. Sonic Advance 1, 2 and 3 (GBA)
49. Streets of Rage 2 (Genesis)
50. Driver 2 (PS1)
51. Wipeout (PS1)

## Credits and licenses

- 3DS port and testing: [MercuryUwU](https://github.com/MercuryUwU)
- [Ogre Battle 64 PC recompilation](https://github.com/lfarroco/ogre-battle-64-recomp) by lfarroco
- [N64Recomp](https://github.com/N64Recomp/N64Recomp) and N64ModernRuntime by Wiseguy and contributors
- [rt64-3ds](https://github.com/oneup03/rt64-3ds) by oneup03, based on [RT64](https://github.com/rt64/rt64)
- [devkitPro](https://github.com/devkitPro), libctru and citro3d
- Icon: original artwork made for this project (no game art used)

**Source code:** coming soon. It will be published here once the author of the PC recompilation this port is built on has given the OK.

Ogre Battle 64: Person of Lordly Caliber is a trademark of its owners. This is a free fan project, not made, approved or supported by Nintendo or the game's publishers. No game files are included or shared.
