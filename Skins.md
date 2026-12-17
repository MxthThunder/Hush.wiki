# Skins

A skin is a small `.toml` file that sets how cards look. Hush comes with 9 built in, and you can add your own.

## Built-in skins
Pastel (default), Bubblegum, Sky pill, Minimal, Midnight, Glass, Neon, Mint, Mono.

The Glass skin is see-through, but it can't blur what's behind it.

## Make your own
1. Open [[Customise window]] and set things up the way you like in Look and Colours.
2. Go to **Skins** and press **Save current look**.
3. Give it a name. It's saved in `%APPDATA%\Hush\skins`.

## Share a skin
Send someone the `.toml` file. They drop it into their own `%APPDATA%\Hush\skins` folder and it shows up in the Skins tab and the tray menu's skin dots.

## Skin file format
Here's the example skin Hush creates on first run, **Lavender pill**:

```toml
# Hush skin. Put this file in %APPDATA%\Hush\skins to use it.
name = "Lavender pill"

[appearance]
layout = "pill"            # card, pill, minimal or bubble
width = 380.0
corner_radius = 24.0
font = "Segoe UI Variable Text"
title_size = 13.0
body_size = 12.0
body_lines = 1             # message lines before you hover
show_avatar = true         # app badge
app_icons = true           # real app icons
show_progress = true       # time bar
show_time = true
shadow = true
background = "#f3dff2f5"   # #rrggbb or #rrggbbaa (aa = opacity)
border = "#d1c3eb"
text = "#2a2233"
muted = "#6b5a74"          # secondary text
accents = ["#f7b9d3", "#d1c3eb", "#bfe3f8", "#dab9d6", "#fdd0df"]
```

Anything you leave out uses Hush's default. Only the look is stored in a skin; position, timing and per-app rules stay in your own settings.
