## Is Fairtris an emulator?

No, **Fairtris** is not an emulator — it is a full-fledged game, created from scratch in **[Free Pascal](https://www.freepascal.org)** language (using the **[Lazarus IDE](https://www.lazarus-ide.org)**) and with **OpenGL** support via the **[SDL library](https://www.libsdl.org)**. Thanks to this combination, it is super-fast and ultra-light and also doesn't require searching the net and downloading **ROM** files.

&nbsp;

## Is it an official product of the Tetris® brand?

No, it's not an official product and probably never will be. **Fairtris** is a small tool for a narrow audience and a knowledge base for those who want to know more about **Tetris®** (not only the classic one). Sad but true.

&nbsp;

## Does it require installation?

Absolutely not. **Fairtris** doesn't require installation, as it doesn't store any information on the user's system (eg in the registry or in the `Program Files\` and `Users\` directory) and it doesn't require administrator privileges to run.

Game settings are stored in the `settings.ini` file, while personal records are saved in configuration files, located in the `scores\` subdirectory. So, all you need to do is extract the files from the archive and run.

&nbsp;

## Are there versions for platforms other than Windows?

**Fairtris** mainly targets 64-bit **Windows** systems, versions `Vista`, `7`, `8`, `8.1`, `10` and `11`. In the future, its clones for other platforms may appear — if someone decides to fork this repository and modify the game source code. Currently available releases:

* **[Fairtris for Windows](https://github.com/furious-programming/fairtris)** by **[furious programming](https://github.com/furious-programming)**
* **[Fairtris for Linux](https://github.com/chronoscz/fairtris)** by **[chronoscz](https://github.com/chronoscz)** (see also the **[snapcraft](https://snapcraft.io/fairtris)** release)
* **[Fairtris for ArchLinux](https://aur.archlinux.org/packages/fairtris-git/)** by **[loooph](https://github.com/loooph)**

&nbsp;

## Does Fairtris comply with Nintendo Tetris®?

The mechanics of controlling the pieces (for the most part), the gravity, scoring, coloring of the pieces, as well as the original random pieces generator have been reproduced with high care and accuracy. The difference from the original is the basic implementation of **wall kick**, **hard-drop** and **multi-spawn soft-drop**, as well as an enriched **[DAS](https://www.youtube.com/watch?v=JeccfAI_ujo)** and added spin buffering support (similar to buffering tucks). This is the default behavior, but if you want the game mechanics to follow the original, you can change the controls in the **[game settings](https://github.com/furious-programming/fairtris/wiki/game-options)** screen.

So if you choose the classic controls and RNG, **Fairtris** will perform almost identical to the original **[Tetris®](https://en.wikipedia.org/wiki/Tetris_(NES_video_game))** for the **[NES](https://en.wikipedia.org/wiki/Nintendo_Entertainment_System)** console. Additionally, you can also choose a classic theme so that the **Fairtris** not only works identically, but also looks like the original. This makes it possible to use it instead of emulators.

&nbsp;

## I have a cheap controller, a clone of the original. Will it be supported?

Yes, cheap controllers are supported, including Chinese shitty ones. If you have an original **[NES](https://en.wikipedia.org/wiki/Nintendo_Entertainment_System)** controller and a **7-pin** to **USB** adapter, you will most likely be able to play with it too. In theory, any device that **Windows** detects as a game controller can be used for playing.

Unfortunately, some controllers, despite proper detection and operation, e.g. in emulators, are incorrectly supported by **Fairtris**. An example is **gray retro-bit** (common in Poland), which is correctly detected, but the state of its axes is determined completely incorrectly. This is the result of poorly designed controller electronics incorrectly handling the axes. This behavior was discovered and confirmed using the **[Gamepad Tester](https://gamepad-tester.com/)** website.

&nbsp;

## Can I use it to play with others over the Internet?

Yes you can! For this purpose, the **[Classic](game-options)** theme has been implemented, which faithfully reproduces the appearance of the original game (but only the gameplay scene itself, because all **Fairtris** menus have different content, but this is not a problem). To compete with friends, you can use the **[NestrisChamps](https://nestrischamps.herokuapp.com)** and **[MaxoutClub](https://maxoutclub.com)** tools.

&nbsp;

## Do Fairtris records count in the Nintendo Tetris® global stats?

No, and never will. **Fairtris** is not an emulator and therefore is not considered a "different distribution" of the original version for Nintendo consoles. Despite the fact that the mechanics are faithfully reproduced and the classic **[RNG](https://github.com/furious-programming/Fairtris/wiki/rng-algorithms#classic)** and controls are available, it is now treated as a separate game.

&nbsp;

## Can I copy this project and develop my own Fairtris version?

Of course, this is why the sources of this project are publicly available and copylefted — you can do whatever you want according to the **[license terms](https://github.com/furious-programming/Fairtris/blob/master/LICENSE)**. If you want to clone this project and adapt it to another platform, go ahead.

However, if you want to heavily modify it and create something completely different, please don't use the **“Fairtris”** name for your game clone, but make up your own — this will make it easier for people to distinguish between these projects.