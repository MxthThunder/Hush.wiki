# Installation

Hush is one file. There's no installer and nothing else to download.

## Install

1. Download **[hush.exe](https://github.com/MxthThunder/Hush/releases/latest/download/hush.exe)**.
2. Put it in a folder where it can stay, for example `C:\Users\<you>\Hush\`.
3. Run it. When Windows asks whether Hush can read your notifications, click **Allow**.
4. Look for the Hush icon in the tray. If you can't see it, click the **^** arrow next to the clock.
5. Click the tray icon, then **Test**. A card should slide in at the bottom-right.
6. In the tray menu, turn on **Start with Windows** so Hush runs every time you sign in.

### Missed the permission prompt?
Open **Settings > Privacy & security > Notifications** and turn on **Allow apps to access your notifications**. Then restart Hush.

### SmartScreen warning
The first time you run it, Windows may say it "protected your PC". This appears because Hush isn't code-signed yet, not because something is wrong. Click **More info > Run anyway**. The exe on the Releases page is built by GitHub Actions straight from the public source code.

## What gets created

On first run Hush makes its data folder at **`%APPDATA%\Hush`**. Paste that into File Explorer's address bar to open it.

| File | What it is |
|---|---|
| `hush.toml` | Your settings. See [[Settings file]]. |
| `skins\` | Your own skins. Comes with one example, "Lavender pill". See [[Skins]]. |
| `hush.log` | Error log. Only written if something goes wrong. |

Because settings live there and not beside the exe, you can move or replace `hush.exe` without losing anything.

## Updating

Download the new `hush.exe` and run it. It closes the running copy by itself and takes over. Your settings and skins stay as they are.

Only one Hush runs at a time. Starting a second copy replaces the first.

### Coming from notipop?
Hush used to be called **notipop**. Running Hush closes notipop and moves its "start with Windows" entry over, so you don't get two popups per notification.

## Uninstall

1. Tray menu: turn off **Start with Windows**.
2. Tray menu: **Quit**.
3. Delete `hush.exe` and the `%APPDATA%\Hush` folder.

Hush makes no other changes to your PC.
