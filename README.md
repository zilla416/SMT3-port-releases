# SMT3 Vita port: Public builds

Builds of the PS Vita port of Shin Megami Tensei III: Nocturne (USA). The latest build is on the [Releases](../../releases) page.

This repo holds the app (the VPK) and a small script, nothing from the game: no disc image, no saves, no movies. You make those yourself from your own disc, and they stay on your Vita in `ux0:data/smt3`.

## Setting up the game's data folder

The game runs from your own disc image of **Shin Megami Tensei III: Nocturne (USA)** (a plain `.iso`). Besides the image it reads one folder made from the same disc: `movies` (the game's movies, converted to a format the Vita can play). The script `tools/player_data.py` makes it.

You need, on a PC:
- Python 3.8 or newer (python.org);
- ffmpeg, a full build (it needs the libx264 and aac encoders). On Windows: `winget install Gyan.FFmpeg`. The script also finds ffmpeg on your PATH, or name it with `--ffmpeg <path>`.

Then, from this repo's folder:

```
python tools/player_data.py --iso "D:\Games\Shin Megami Tensei - Nocturne (USA).iso"
```

It writes a folder `smt3_vita_data` next to the image, with `movies` inside. Every movie is converted, so it takes a while.

On the Vita (with VitaShell over FTP or USB), `ux0:data/smt3` should then hold:

```
ux0:data/smt3/disc.iso      your disc image, renamed to disc.iso
ux0:data/smt3/movies/       from smt3_vita_data
```

The game makes its other folders (the memory card and so on) by itself the first time it runs.

## Installing and updating

1. Download the newest `smt3_*.vpk` from Releases.
2. Install it with VitaShell, also over a build you have. Your `ux0:data/smt3` folder (your disc image, saves and the rest) is not touched.
   From rp56 on the game's banner has two buttons: the title starts the game, UPDATE looks for the newest version and installs it (Wi-Fi is needed). The first version it can fetch is the one after rp56. If the Vita has a build older than rp56, delete the game's bubble once before you install, so that the new banner shows.
3. The game needs `libshacccg.suprx` extracted once on your Vita (the shader compiler vitaGL uses). If you play other vitaGL ports, you have it already. Guide: https://samilops2.gitbook.io/vita-troubleshooting-guide/shader-compiler/extract-libshacccg.suprx
   If `disc.iso` is missing, damaged or of another game, the start screen says so and names the place it belongs.
   If the start screen says "The game cannot look inside ur0: on this Vita", turn on Settings > HENkaku Settings > Enable Unsafe Homebrew and start the game again.

## The settings menu

In the game, hold L + R and press Select. L and R switch tabs, Up and Down choose, X changes a setting, O closes. The line at the bottom says what a setting does. Your choices are kept in `ux0:data/smt3/port.cfg`. Without that file Widescreen is ON, Upscaling is 2x, Modern camera is ON and the FPS counter is OFF.

- GAMEPLAY: Random encounters, Music, Soft reset, Skip title intro.
- SCREEN: FPS counter, Widescreen, Upscaling, Screenshot 4x, 2D layout, Motion blur, TV filter, Filter strength.
- QOL: Modern camera, Skip save spin, Early compendium.
- CHEATS: Max money. It goes off when the game is closed; the money stays.
- DEBUG: test switches (for example Battle soon and Invincible party). They are all OFF at every start. Boss fight starts one of 95 boss fights by name; the names are spoilers.

The build's name stands at the top right of the menu, and in the second line of `ux0:data/smt3/log.txt`.

## Saving

The game's memory card is a folder in `ux0:data/smt3/cards`. Save at the game's own save points, as on the PS2.

## Support development for the SMT Vita ports: https://ko-fi.com/zilla416  ❤️

## Reporting a problem

- In https://discord.gg/TGetAmNaHE #feedback say what happened and where in the game, and which build (its name is at the top right of the settings menu, for example `rp56`).
- Right after it happens, copy `ux0:data/smt3/log.txt` from the Vita and send it. The log is written while the game runs and is replaced at the next start.
- For speed: a photo with the on-screen counter (both lines) helps.
