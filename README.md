# Ogre Battle 64: Person of Lordly Caliber for 3DS

> **Stable, version 1.1.** Now with save states. Please report anything odd.

The N64 strategy RPG, running natively on your New 3DS or New 2DS XL at 30 frames per second.

![cover](images/cover.png)

## Support

Donations are very much appreciated, but never required: ☕ [ko-fi.com/mercuryuwu](https://ko-fi.com/mercuryuwu)

## Download

- [Download 1.1 (.zip, 12.4 MB)](https://github.com/MercuryUwU/ogre-battle-64-3ds/raw/main/downloads/OgreBattle64-3DS-1.1.zip): `.cia` for FBI and `.3dsx` for the Homebrew Launcher. Also on the [Releases page](../../releases/latest).
- [Download only the .cia (7.9 MB)](https://github.com/MercuryUwU/ogre-battle-64-3ds/raw/main/downloads/OgreBattle64_3DS.cia): a direct link, so it also works with FBI's *Remote Install* (scan a QR code of this link).

**No game is included.** You need your own copy of the game, dumped from your own cartridge. Please don't ask for ROMs or share them in issues.

## What's in the download

| File or folder | What it is |
|---|---|
| `OgreBattle64_3DS.cia` | The app to **install** with FBI. After installing, the game has its own icon on the HOME Menu. This is the easiest way. |
| `3ds/ogre64/OgreBattle64_3DS.3dsx` | The same app for the **Homebrew Launcher**. Only needed if you don't want to install the .cia. |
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
4. Copy `OgreBattle64_3DS.cia` anywhere on the SD card (for example `/cias/`).
5. Put the SD card back, open **FBI**, go to SD, find the .cia and choose *Install and delete CIA*.
6. Go back to the HOME Menu and start **Ogre Battle 64**.

**Option B: .3dsx**
1. Do steps 1 to 3 from Option A (the `3ds` folder and the ROM).
2. The `OgreBattle64_3DS.3dsx` is already in `/3ds/ogre64/` after copying the folder.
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
| Save states | Game page (first page), top rows: State slot (1-3), Save state, Load state (press RIGHT). Kept in `/3ds/ogre64/states/`. |
| Saving | Save in the game like on the N64. Saves are kept in `/3ds/ogre64/saves/`. |

## Requirements

- **New 3DS, New 3DS XL or New 2DS XL.** Old 3DS, 3DS XL and 2DS are **not tested** and will most likely be too slow.
- Custom firmware (Luma3DS) and FBI to install the .cia, or the Homebrew Launcher for the .3dsx.
- Your own ROM of the game: USA, Revision 1.
- Tested on a **New 2DS XL** and in the Azahar 3DS emulator. Other New 3DS models should work the same but haven't been tested.

## New in 1.1
- Save states are now written safely to the SD card, so they survive turning the console off (before, a state could disappear after a power-off).

## New in 1.0
- **Save states**: press SELECT, Game page, top rows: State slot (1-3), Save state, Load state. States are kept in `/3ds/ogre64/states/` and still work after you restart the game.
- New crest HOME Menu icon and banner.

## Fixed
- Vertical line through speech bubbles (0.3).
- Row of white dashes under speech bubbles (0.2).
- Sound freezing for a moment when a new scene loads (0.2).
- Black title screen and white band over the clouds in the intro (0.1).

## Report a bug

Open a [bug report](../../issues/new?template=bug_report.yml). Please add your 3DS model, the app version, what happened, and the log file `/3ds/ogre64/log.txt` or a photo of the screen.

## More 3DS ports

- [Beetle Adventure Racing! (N64)](https://github.com/MercuryUwU/beetle-adventure-racing-3ds)
- **Ogre Battle 64: Person of Lordly Caliber (N64)** ⬅ this repo
- [Quest 64 (N64)](https://github.com/MercuryUwU/quest-64-3ds)
- [Blast Corps (N64)](https://github.com/MercuryUwU/blast-corps-3ds)
- [Hybrid Heaven (N64)](https://github.com/MercuryUwU/hybrid-heaven-3ds)
- [Chase H.Q. II (Genesis)](https://github.com/MercuryUwU/chase-hq-2-3ds)
- [007 The World Is Not Enough (N64)](https://github.com/MercuryUwU/007-the-world-is-not-enough-3ds)
- [1080 Snowboarding (N64)](https://github.com/MercuryUwU/1080-snowboarding-3ds)
- [Super Robot Taisen 64 (N64)](https://github.com/MercuryUwU/super-robot-taisen-64-3ds)
- [Final Fantasy (NES)](https://github.com/MercuryUwU/final-fantasy-3ds)
- [Sonic The Hedgehog (Genesis)](https://github.com/MercuryUwU/sonic-the-hedgehog-3ds)
- [Sonic The Hedgehog 2 (Genesis)](https://github.com/MercuryUwU/sonic-the-hedgehog-2-3ds)
- [Digimon Rumble Arena (PS1)](https://github.com/MercuryUwU/digimon-rumble-arena-3ds)

## Credits and licenses

- 3DS port and testing: [MercuryUwU](https://github.com/MercuryUwU)
- [Ogre Battle 64 PC recompilation](https://github.com/lfarroco/ogre-battle-64-recomp) by lfarroco
- [N64Recomp](https://github.com/N64Recomp/N64Recomp) and N64ModernRuntime by Wiseguy and contributors
- [rt64-3ds](https://github.com/oneup03/rt64-3ds) by oneup03, based on [RT64](https://github.com/rt64/rt64)
- [devkitPro](https://github.com/devkitPro), libctru and citro3d
- Icon: original artwork made for this project (no game art used)

Ogre Battle 64: Person of Lordly Caliber is a trademark of its owners. This is a free fan project, not made, approved or supported by Nintendo or the game's publishers. No game files are included or shared.
