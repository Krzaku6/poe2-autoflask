# AutoFlask for Path of Exile 2

Automatically drinks your **life** and **mana** flasks in Path of Exile 2 when they drop below a threshold you choose:

- life below the threshold → presses your life flask key (default `1`),
- mana below the threshold → presses your mana flask key (default `2`),
- a small in-game **AutoFlask** window to turn it on/off and set the percentages, keys and the delay between presses (default 2 s).

It does nothing in towns and hideouts, while chat is open, when your character is dead or when the game is not the active window.

AutoFlask is a plugin for the [GameHelper2](https://github.com/Gordin/GameHelper2) overlay.
This repository only holds **releases** of the plugin: the `AutoFlask.exe` launcher downloads updates from here by itself.

## Easiest: ready-made .exe (nothing to install)

1. Get `AutoFlask.exe` from the person who shared it with you and double-click it. .NET is included, nothing else to install.
2. If Windows shows “Windows protected your PC”, click **More info → Run anyway** (the program has no paid code-signing certificate).
3. Run the game in **Windowed Fullscreen** (borderless), not exclusive fullscreen, so the overlay can be shown.
4. In the game, put your life flask on `1` and your mana flask on `2`, or change the keys in the AutoFlask window.

On the first run the program unpacks itself into `%LOCALAPPDATA%\AutoFlaskPoE2` and shows short instructions.
Menu: **F12**. Quit: **F12 → Quit → Yes**.

## Updates

Every time `AutoFlask.exe` starts, it checks the latest release here. If there is a newer plugin, it downloads `AutoFlask.dll`,
verifies its SHA-256 checksum and replaces the old one. Your settings (thresholds, keys) are kept.
Without internet it simply starts with the version it already has. Each check is logged in `%LOCALAPPDATA%\AutoFlaskPoE2\aktualizacja.log`.

A release built for a newer GameHelper is never installed into an older one: the launcher keeps the current version and asks you to get a new `AutoFlask.exe`.

| Release file | Meaning |
|---|---|
| `AutoFlask.dll` | the plugin |
| `autoflask.txt` | internal version, SHA-256 checksum and the GameHelper build the plugin was compiled for |

You never need to download these files yourself.

## Risk

AutoFlask reads the game's memory and sends key presses to the game. This is against GGG's Terms of Use and can get your account **banned**.
Use it at your own risk, preferably not on your main account.

Note: the in-game window and the launcher messages are in Polish.
