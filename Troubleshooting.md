# Troubleshooting

First stop for any problem: **`%APPDATA%\Hush\hush.log`**. Hush writes errors there (never notification text).

## No cards appear
Work through these in order:
1. Click the tray icon > **Test**. If the test card shows, Hush itself works.
2. Is the on/off switch in the tray menu header on?
3. Does the tray menu say **Do not disturb is on**? See [[Do not disturb]].
4. Is notification access allowed? **Settings > Privacy & security > Notifications > Allow apps to access your notifications**.
5. Are notifications on for that app in **Settings > System > Notifications**? Hush only sees what Windows receives.
6. Is the app muted in Customise > Apps, or listed in `ignore_apps`?

## I still see Windows' own banners
- Check **Hide Windows banners** is on in the tray menu.
- On Windows in a language other than English, the banner window has a translated title. Add it to `windows_banner_titles` in the [[Settings file]] (Windows' own Spy++ or a tool like WinSpy can show the title), then Reload settings.

## Two popups for every notification
An old Hush or notipop is still running. Running the latest `hush.exe` closes both and takes over. If it keeps happening, check Task Manager > Startup apps for an old entry.

<a name="reply-doesnt-send"></a>
## Reply doesn't send
- If Notification Center opened with your text filled in, Hush couldn't send it directly. Press Enter there.
- Make sure that app's notification in Notification Center has its own reply box. If it doesn't, Reply can't work for it.
- If it never works after a Windows update, collect a diagnostic file: create an empty file named `debug-reply` (no extension) in `%APPDATA%\Hush`, try a reply, then look at `reply-dump.txt`. **It contains notification text**, so check it before sharing, and delete both files afterwards. Open an issue with what you found.

## No sound
See [Sounds](Sounds#no-sound).

## SmartScreen blocks it
Click **More info > Run anyway**. See [Installation](Installation#smartscreen-warning).

## Settings went back to default
`hush.toml` probably has a typo. The error is in `hush.log`. Fix the line, or delete `hush.toml` to start fresh.

## Quit doesn't seem to work
Quit is instant. If a card is still on screen, another copy may be running; check Task Manager for `hush.exe`.

## Still stuck?
[Open an issue](https://github.com/MxthThunder/Hush/issues) with your Windows version, Hush version (tray menu or file properties) and the relevant part of `hush.log`.
