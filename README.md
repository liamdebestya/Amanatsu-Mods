# Amanatsu Mods

Mods for the game Amanatsu Location: walk around the places yourself, spend time with the women there, play mini games, and get a lot more FPS. The HF Patch is needed.

**[Download version 1](../../releases/latest)** (take `Amanatsu.Mods.Version.1.zip`)

## Trailer



https://github.com/user-attachments/assets/f6fb9bc5-68f1-47ec-8887-66977879c02e

Music: Shoreline by Roa Music, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)

![Swimming in the sea](swim.jpg)

## What it has

**Walk (F5)**
- Walk through every place as your own character, in first or third person
- Swim in the sea, at the pool and at the cottage
- Sit on chairs, benches and loungers, and rest until the next time of day

**Life in the places**
- Women notice you. The closer you are to them, the more they do: glance, smile, wave, say hello, come over
- Look at someone and press E: sit, walk or swim together
- Find lost things and bring them back
- Three mini games: water gun duel, shell hunt, swimming race

**Performance**

Measured on an RTX 3060 laptop at the same picture quality:

| Place | Before | With the mod |
|---|---|---|
| Pool | 35 FPS | 76 FPS |
| Beach | 35 FPS | 68 FPS |
| Shopping Area | 43 FPS | 71 FPS |

It also makes loading faster and the picture in the distance cleaner.

**Mod Kit (F10)**
- Your own clothes, accessories, textures, bone sliders, dialogues and scripts, a bit like in Koikatsu
- Mods go into the folder `mods` as `.zipmod` or as a plain folder. Mods made for Koikatsu itself do not work
- With examples and a full guide

**MCP server (optional):** lets an AI app on your PC work with the running game.

Every part can be switched off: F1, Plugin settings.

## What you need

- Amanatsu Location (made and tested with 1.0.3)
- The HF Patch for Amanatsu Location (tested with v1.1). It is not in the download. Install it first and start the game once

## How to install

**With the installer**
1. Unpack the zip and close the game
2. Double-click `Install.exe`
3. Choose your game folder (the one with `AmanatsuLocation.exe`) and press Install
4. Start the game

Windows may warn you because the exe is not signed: "More info", then "Run anyway". If you don't want that, install by hand.

**By hand**
1. Unpack the zip and close the game
2. Copy everything from the folder `files` into your game folder and choose "Replace" if Windows asks
3. Start the game

Your saves and cards are not touched. `install.txt` says how to remove everything again.

## Keys

| Key | What it does |
|---|---|
| F5 | Start and stop walking |
| V | First or third person |
| E | Do something together, pick up |
| Tab | Free the mouse |
| R | Refill the water gun |
| F10 | Mod Kit |
| F1 | Settings |

## Source code

All of it is in the zip, in `files\modding`, together with a build script that needs only Windows and the game.

## Good to know

- Playing as a futa character is not fully tested yet
- If something breaks, open an issue, say what you did and add the file `BepInEx\LogOutput.log`
- This is a fan project and has nothing to do with the maker of the game
