# Privacy and security

## What Hush reads
With your permission (Windows asks the first time), Hush reads the notifications Windows receives — app name, title and text — through Windows' official notification access. You can switch this off any time in **Settings > Privacy & security > Notifications**.

## What Hush stores
- Notification text is **only shown on screen**. It's never written to disk, unless you create the optional `debug-reply` file to troubleshoot Reply (see [Troubleshooting](Troubleshooting#reply-doesnt-send)).
- Your settings and the names of apps that have notified you are saved in `%APPDATA%\Hush`.
- `hush.log` records errors only. It never contains notification text.

## What Hush sends
**Nothing.** There's no network code, no analytics, no tracking and no ads.

## What it changes on your PC
- No admin rights needed.
- The only system change is the optional **Start with Windows** entry in your own (current user) startup list.
- While the tray menu is open, it watches mouse clicks (not keys) to know when to close. This stops when the menu closes.

## Hardening
- System DLLs load only from Windows' own System32 folder.
- Cards only ever open the app that sent them, and app IDs are checked before use.
- Reply uses Windows' accessibility interface and only presses the "+N notifications", "Expand" and "Send" buttons in Notification Center.
- Settings are written atomically, so a crash can't leave a half-saved file.

## Verify it yourself
The full source is public, and the release `hush.exe` is built by GitHub Actions from it. You can also [[build it yourself|Building from source]].

Full policy: [PRIVACY.md](https://github.com/MxthThunder/Hush/blob/main/PRIVACY.md). Questions: [open an issue](https://github.com/MxthThunder/Hush/issues).
