# AutoFlask for Path of Exile 2

Automatically drinks your **life** and **mana** flasks in Path of Exile 2 when they drop below a threshold you choose:

- life below the threshold → presses your life flask key (default `1`),
- mana below the threshold → presses your mana flask key (default `2`),
- a small in-game **AutoFlask** window to turn it on/off and set the percentages, keys and the delay between presses (default 2 s).

It does nothing in towns and hideouts, while chat is open, when your character is dead or when the game is not the active window.

AutoFlask is a plugin for the [GameHelper2](https://github.com/Gordin/GameHelper2) overlay.
This repository only holds **releases** of the plugin: the `AutoFlask.exe` launcher downloads updates from here by itself.

## Setup, step by step (first time)

1. **Get `AutoFlask.exe`** from the person who shared it with you and save it anywhere, e.g. on your Desktop.
   .NET is included, there is nothing else to install.
2. **Double-click `AutoFlask.exe`.**
   - If Windows shows “Windows protected your PC”, click **More info → Run anyway** (the program has no paid code-signing certificate).
   - If your antivirus blocks or deletes it, allow it (only if you trust the person who sent it).
3. **A window with short instructions appears** (in Polish, only on the first run). Click **OK**.
   The program unpacks itself into `%LOCALAPPDATA%\AutoFlaskPoE2` (a few seconds the first time).
4. **Start Path of Exile 2** if it is not running yet. The order does not matter: the overlay finds the game within a few seconds.
5. **Set the game to Windowed Fullscreen** (game options → Graphics → display mode). In exclusive fullscreen the overlay cannot be shown.
6. **Check your flask keys** in the game's input options. PoE2 uses `1` for the life flask and `2` for the mana flask by default,
   which is exactly what AutoFlask presses. If yours are different, change them in the AutoFlask window (see below).
7. **Log in to a character.** The **AutoFlask** window appears in the top-left corner. It starts switched **on**.
   Enter a map: when your life or mana drops below the threshold, the flask is drunk.

**Next time:** just double-click `AutoFlask.exe` again. Your settings are remembered and updates are installed automatically.

## The AutoFlask window

The window is in Polish. What everything means:

| In the window | Meaning |
|---|---|
| `WLACZONE` / `WYLACZONE` | **ON** / **OFF** switch for everything |
| `(czeka: …)` | why it is paused right now (see the table below) |
| checkbox next to `Zycie` / `Mana` | turn the life / mana flask on or off separately |
| `Zycie 78%` / `Mana 20%` | your current life / mana |
| `ponizej 50%` | “below”: the threshold. Drag the slider (5–95%) |
| `naciskaj 1` | “press”: the key to press. Click to choose another one (1–5, Q, W, E, R, T, numpad keys) |
| `Ostatnio: 2 (mana 20%), 0.5 s temu` | “last”: the last key pressed and how long ago |
| `Wiecej` | “more”: the delay between presses for each flask (`Odstep flaski zycia / many`, in ms) |

| `czeka:` message | Meaning |
|---|---|
| `miasto / kryjowka` | you are in a town or hideout |
| `otwarty czat` | chat is open |
| `gra nie jest na wierzchu` | the game is not the active window |
| `postac nie zyje` | your character is dead |
| `brak odczytu postaci` | the character could not be read yet (wait a moment) |

You can drag the window anywhere and collapse it with the small arrow in its title bar.
To hide it completely, press **F12**, find **AutoFlask** in the plugin list and untick `Pokazuj okienko Auto flask w grze` (“show the window in game”).

## Closing the program

Press **F12** to open the *Game Overlay Settings* window, click the **X** in its top-right corner and answer **Yes**
to “Do you want to quit the GameHelper overlay?”.

## Troubleshooting

| Problem | What to do |
|---|---|
| The AutoFlask window does not appear | Make sure the game is in **Windowed Fullscreen** and you are logged in to a character (not on the login or character select screen). Give it a few seconds after the game starts. |
| Still nothing | If the game runs as administrator, close the overlay (see above), then right-click `AutoFlask.exe` → **Run as administrator**. |
| Message “Auto flask już działa” | “AutoFlask is already running”: it is on, press **F12** to see the menu. |
| Flasks are not drunk | Look at the `czeka:` text in the window. Check that the key in the window matches your flask key in the game, the flask has charges and the switch says `WLACZONE`. |
| It drinks too often / too rarely | Change the threshold (`ponizej`) or the delay under `Wiecej`. |
| Message that a new version needs a new AutoFlask.exe | Ask the person who shared it with you for the new file. Until then the current version keeps working. |
| It stopped working after a PoE2 patch | GameHelper has to be updated for the new game version. Wait for a new `AutoFlask.exe`. |
| Antivirus deleted the file | Restore it from quarantine and add an exception, or ask for the file again. |

## Uninstalling

Close the program (see above), delete `AutoFlask.exe` and the folder `%LOCALAPPDATA%\AutoFlaskPoE2`
(paste that path into the File Explorer address bar to open it). Nothing else is installed.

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
