# Settings file

Everything Hush remembers is in **`%APPDATA%\Hush\hush.toml`**. You normally don't need to touch it; [[Customise window]] changes it for you. To edit it by hand, use Customise > About > open the file, save your changes, then press **Reload settings**.

Colours are `"#rrggbb"` or `"#rrggbbaa"` (aa = opacity). If the file has a mistake, Hush starts with the defaults and logs the error in `hush.log`, so it's worth keeping a copy before big edits.

## Top level
| Key | Default | Meaning |
|---|---|---|
| `skin` | `"Pastel"` | Name of the current skin |
| `rules` | `[]` | Per-app rules. See [[Per-app rules]] |
| `known_apps` | `[]` | Apps seen so far (listed in Customise > Apps) |

## `[appearance]`
| Key | Default | Meaning |
|---|---|---|
| `layout` | `"card"` | `card`, `pill`, `minimal` or `bubble` |
| `width` | `340.0` | Card width |
| `corner_radius` | `14.0` | Corner roundness |
| `font` | `"Segoe UI Variable Text"` | Any installed font |
| `title_size` / `body_size` | `13.5` / `12.5` | Text sizes |
| `body_lines` | `2` | Message lines before you hover |
| `show_avatar` | `true` | App badge |
| `app_icons` | `true` | Real app icons |
| `show_progress` | `true` | Time bar |
| `show_time` | `true` | Clock on the card |
| `shadow` | `true` | Drop shadow |
| `background`, `border`, `text`, `muted` | pastel | Colours |
| `accents` | 5 pastels | Colours handed out to apps |

## `[effects]`
| Key | Default | Meaning |
|---|---|---|
| `animation` | `"slide"` | `slide`, `pop`, `fade`, `bounce` or `drop` |
| `speed` | `1.0` | Animation speed |
| `sound` | `"off"` | `off`, `soft`, `chime`, `mail`, `pop` or `custom` |
| `sound_file` | `""` | Your own sound file (for `custom`) |

## `[behavior]`
| Key | Default | Meaning |
|---|---|---|
| `position` | `"bottom-right"` | `top-left`, `top-center`, `top-right`, `middle-left`, `center`, `middle-right`, `bottom-left`, `bottom-center`, `bottom-right` |
| `margin` | `14.0` | Gap from the screen edge |
| `gap` | `8.0` | Gap between cards |
| `duration_secs` | `5.0` | Seconds a card stays (0 = until closed) |
| `max_visible` | `4` | Cards at once |
| `open_app_on_click` | `true` | Left-click opens the app |
| `remove_from_windows_on_dismiss` | `false` | Closing a card also clears it from Notification Center |
| `poll_ms` | `400` | How often Hush checks for new notifications |
| `ignore_apps` | `[]` | Apps to hide completely |
| `hide_windows_banners` | `true` | Push Windows' banners off-screen |
| `windows_banner_titles` | `["New notification"]` | Window titles of Windows' banners. On a non-English Windows you may need to add yours. See [[Troubleshooting]] |
| `follow_do_not_disturb` | `true` | Stay quiet with Windows. See [[Do not disturb]] |

## `[[rules]]`
| Key | Meaning |
|---|---|
| `app` | App name, as shown in Customise > Apps |
| `mute` | Don't show its cards |
| `accent` | Fixed colour |
| `duration_secs` | Its own timing (0 = until closed) |
| `silent` | No Hush sound for it |
