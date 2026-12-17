# Sounds

Hush can play a sound with each card. It's **off** by default.

## Choose a sound
In the tray menu, click **Sound** to cycle through the options, or set it in [[Customise window]] > Motion.

| Option | Plays |
|---|---|
| Off | Nothing |
| Soft | Windows' messaging notification sound |
| Chime | Windows' calendar notification sound |
| Mail | Windows' email notification sound |
| Pop | Windows' general notification sound |
| File… | Your own file: WAV, MP3, WMA or M4A |

The built-in options use the sound files that come with Windows in `C:\Windows\Media`, so they sound like native Windows.

## Mute sound for one app
Add `silent = true` to that app's rule. See [[Per-app rules]].

## No sound?
- Check Windows' volume and that the speaker you expect is the default output.
- If you picked **File…**, make sure the file still exists where it was. Paths containing a `"` character aren't supported.
- Hush doesn't play sounds while it's staying quiet for [[Do not disturb]].
- Windows may also play its own sound for the notification. To avoid two sounds, turn off sounds for that app in **Settings > System > Notifications**, or keep Hush's sound off.
