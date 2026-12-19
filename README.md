# AutoFlask for Path of Exile 2

Automatically drinks your **life** and **mana** flasks in Path of Exile 2 when they drop below a threshold you choose:

- life below the threshold → presses your life flask key (default `1`),
- mana below the threshold → presses your mana flask key (default `2`),
- a small in-game **AutoFlask** window to turn it on/off and set the thresholds, keys and how often the same flask may be pressed again (default every 0.1 s).

The flask is pressed as soon as your life or mana drops below the threshold.
Tick **always** next to a flask to press it all the time instead (every `every` seconds), whatever your life / mana is.

It does nothing in towns and hideouts, while chat is open, when your character is dead or when the game is not the active window.

## Easiest: ready-made .exe (nothing to install)

**[⬇ Download AutoFlask.exe](https://github.com/Krzaku6/poe2-autoflask/releases/latest/download/AutoFlask.exe)** (about 45 MB, from the [latest release](https://github.com/Krzaku6/poe2-autoflask/releases/latest)), double-click it and follow the steps below.
Everything it needs is inside the file: there is nothing else to install.

## Setup, step by step (first time)

1. **Download `AutoFlask.exe`** (link above) and save it anywhere, e.g. on your Desktop.
   If your browser warns that the file “is not commonly downloaded”, choose **Keep**.
2. **Double-click `AutoFlask.exe`.**
   - If Windows shows “Windows protected your PC”, click **More info → Run anyway** (the program has no paid code-signing certificate).
   - If your antivirus blocks or deletes it, restore it and add an exception.
3. **A window with short instructions appears** (only on the first run). Read it and click **OK**.
   The program unpacks itself into `%LOCALAPPDATA%\AutoFlaskPoE2` (a few seconds the first time).
4. **Start Path of Exile 2** if it is not running yet. The order does not matter: the program finds the game within a few seconds.
5. **Set the game to Windowed Fullscreen** (game options → Graphics → display mode). In exclusive fullscreen the AutoFlask window cannot be shown.
6. **Check your flask keys** in the game's input options. PoE2 uses `1` for the life flask and `2` for the mana flask by default,
   which is exactly what AutoFlask presses. If yours are different, change them in the AutoFlask window (see below).
7. **Log in to a character.** The **AutoFlask** window appears in the top-left corner. It starts switched **ON**.
   Go into a map: when your life or mana drops below the threshold, the flask is drunk.

**Next time:** just double-click `AutoFlask.exe` again. Your settings are remembered and updates are installed automatically.

## The AutoFlask window

| In the window | What it does |
|---|---|
| `ON` / `OFF` | switches everything on or off |
| `(paused: …)` | why it is not drinking right now: `town / hideout`, `chat open`, `game not active`, `character is dead` or `reading character` (wait a moment) |
| checkbox next to `Life` / `Mana` | turns the life / mana flask on or off separately |
| `Life 78%` / `Mana 20%` | your current life / mana |
| `below 50%` | the threshold: drag the slider (5–95%) |
| `press 1` | the key to press: click it to choose another one (1–5, Q, W, E, R, T or numpad keys) |
| `every 0.1 s` | the shortest time before the same flask is pressed again while it stays below the threshold (0.1–10 s, default 0.1 s). Drag it, or Ctrl+click to type a value |
| `Last: 2 (mana 20%), 0.5 s ago` | the last key pressed and how long ago |
| `always` | presses this flask all the time, every `every` seconds, without looking at your life / mana (the `below` slider is greyed out) |
| `Help` | a short reminder of how it works |

You can drag the window anywhere and collapse it with the small arrow in its title bar.
To hide it completely, press **F12**, find **AutoFlask** in the plugin list and untick **Show the AutoFlask window in game**.

## Closing the program

Press **F12** to open the *Game Overlay Settings* window, click the **X** in its top-right corner and answer **Yes**
to “Do you want to quit the GameHelper overlay?”.

## Troubleshooting

| Problem | What to do |
|---|---|
| The AutoFlask window does not appear | Make sure the game is in **Windowed Fullscreen** and you are logged in to a character (not on the login or character select screen). Give it a few seconds after the game starts. |
| Still nothing | If the game runs as administrator, close the program (see above), then right-click `AutoFlask.exe` → **Run as administrator**. |
| Message “AutoFlask is already running” | It is already on: press **F12** to see the menu. |
| Flasks are not drunk | Look at the `(paused: …)` text in the window. Check that the switch says `ON`, the key in the window matches your flask key in the game and the flask has charges. |
| It drinks too often / too rarely | Change the threshold (`below`) or the time between presses (`every`). If it uses up your flask charges too fast, set `every` higher, e.g. 1–2 s. |
| Message that a new version needs a new AutoFlask.exe | Download the new `AutoFlask.exe` (link above) and run it. Until then the current version keeps working. |
| It stopped working after a PoE2 patch | The program has to be updated for the new game version. Wait for a new `AutoFlask.exe` in the releases. |
| Antivirus deleted the file | Restore it from quarantine and add an exception, or download it again. |

## Uninstalling

Close the program (see above), delete `AutoFlask.exe` and the folder `%LOCALAPPDATA%\AutoFlaskPoE2`
(paste that path into the File Explorer address bar to open it). Nothing else is installed.

## Updates

Every time `AutoFlask.exe` starts, it checks the latest release here. If there is a newer version of the plugin, it downloads `AutoFlask.dll`,
verifies its SHA-256 checksum and replaces the old one, so you don't need to download a new `AutoFlask.exe` for that.
Your settings (thresholds, keys) are kept. Without internet it simply starts with the version it already has.
Each check is logged in `%LOCALAPPDATA%\AutoFlaskPoE2\update.log`.

A plugin built for a newer version of the program is never installed into an older one: the program keeps the current version and asks you to download a new `AutoFlask.exe`.

| Release file | Meaning |
|---|---|
| `AutoFlask.exe` | the program: download and run this one |
| `AutoFlask.dll` | the plugin, downloaded by the program for updates |
| `autoflask.txt` | internal version, SHA-256 checksum and the GameHelper build the plugin was compiled for |

You never need to download `AutoFlask.dll` or `autoflask.txt` yourself.

## Risk

AutoFlask reads the game's memory and sends key presses to the game. This is against GGG's Terms of Use and can get your account **banned**.
Use it at your own risk, preferably not on your main account.

## Credits

AutoFlask is a plugin for [GameHelper2](https://github.com/Gordin/GameHelper2) by Gordin and contributors, the overlay that reads the game and draws the window.
`AutoFlask.exe` includes GameHelper2, so there is nothing else to install.

## License

AutoFlask is free for personal, non-commercial use. Selling it, re-uploading it or publishing modified versions is not allowed.
See [LICENSE](LICENSE) for the details. GameHelper2 is not covered by this license.
