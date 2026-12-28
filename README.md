# Powerslide for the Xbox 360

An unofficial Xbox 360 port of [Powerslide Remake](https://github.com/dm999/powerslideremake) by dm999, an open source remake of *Powerslide* (Ratbag, 1998). For consoles that run unsigned programs (**RGH or JTAG**). It does not run on an unmodified console.

- All 12 tracks, computer opponents with the original's AI and physics
- Single race, championship, time trial with a ghost
- Online races, up to 12 cars, consoles and PCs together
- 720p or 1080p, antialiasing, real car shadows

## You need to own the PC game

**No game files are included, here or in the download.** Buy Powerslide for PC and copy three files from it:

- [GOG](https://www.gog.com/game/powerslide)
- [Steam](https://store.steampowered.com/app/675970/Powerslide)

| File to copy | About |
|---|---|
| `data.pf` | 160 MB |
| `gameshell.pf` | 100 MB |
| `store.pf` | 0.2 MB |

Nothing else from the game is needed.

## Installing

1. Download **[Powerslide-Xbox360-test3.zip](https://github.com/davkdavk/powerslide-x360/raw/main/download/Powerslide-Xbox360-test3.zip)** and unzip it. It makes a folder `Powerslide`.
2. Install the PC game and open its folder. GOG: usually `C:\GOG Games\Powerslide`. Steam: right click the game, **Manage**, **Browse local files**.
3. Copy the three files into the `Powerslide` folder, beside `default.xex`:

   ```
   Powerslide\default.xex
   Powerslide\powerslide-1080.xex
   Powerslide\data.pf
   Powerslide\gameshell.pf
   Powerslide\store.pf
   ```
4. Copy the whole folder to the console's hard disk or a USB drive.
5. Start `default.xex` for 720p, or `powerslide-1080.xex` for 1080p (set the console to 1080p in its own settings first).

## Controls

| | |
|---|---|
| Left stick, D-pad | Steer |
| Right trigger, A | Accelerate |
| Left trigger, X | Brake, reverse |
| RB / LB | Gear up / down, with manual gears |
| Start | Pause |

In menus A picks and B goes back.

## Online races

These need [the server](server) running on a small Linux machine, at home or on the internet. The game finds one on the home network by itself. For any other, type its address in SERVER.

## If something goes wrong

Open an issue with `default.log` or `powerslide-1080.log` from the `Powerslide` folder. If car shadows look wrong or the game is slow, set CAR SHADOWS to Simple in the race menu.

## Source

[`x360`](x360) holds what is made for this console and how to build it, with [xsdk](https://github.com/xenosworks/xsdk). No Microsoft SDK is used. The game itself is in `orig_src` and `wii_stubs`, shared with the [Wii version](https://github.com/davkdavk/powerslide-wii).

## Credits and licences

- Powerslide Remake: Dmitry Polubotko (dm999), MIT licence, see `LICENSE`
- Xbox 360 port: davkdavk, with Claude
- Fonts: Anton and Barlow Condensed, SIL Open Font License, see `licenses/`

Powerslide belongs to its owners. This project is not connected with or endorsed by them.
