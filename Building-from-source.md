# Building from source

## Requirements
- [Rust](https://rustup.rs) (stable)
- On Windows: the MSVC toolchain (Visual Studio Build Tools with "Desktop development with C++")

## Build
```
git clone https://github.com/MxthThunder/Hush.git
cd Hush
cargo build --release
```
The app is at `target\release\hush.exe`. The C runtime is linked statically (see `.cargo/config.toml`), so the exe runs on a fresh PC without extra installs.

### Cross-compiling from Linux
```
rustup target add x86_64-pc-windows-gnu
sudo apt install mingw-w64
cargo build --release --target x86_64-pc-windows-gnu
```

## Screenshots for docs
```
hush.exe --shots <folder>
```
renders the tray menu, settings tabs and skins to images.

## How it's built
| Part | Uses |
|---|---|
| Reading notifications | `UserNotificationListener` (WinRT) |
| Drawing cards, menu and settings | Direct2D and DirectWrite |
| Hiding Windows' banners | A WinEvent hook that moves them off-screen |
| Reply | UI Automation on Notification Center |
| Do not disturb | Windows' focus state, notification settings and `SHQueryUserNotificationState` |
| Sounds | `PlaySound` for WAV, MCI for MP3/WMA/M4A |

All Windows APIs come from Microsoft's [`windows`](https://crates.io/crates/windows) crate.

## Source layout
| File | What's in it |
|---|---|
| `src/main.rs` | App, cards, timers, sounds |
| `src/listener.rs` | Notification listener |
| `src/render.rs` | Card drawing |
| `src/menu.rs` | Tray menu |
| `src/settings.rs`, `src/ui.rs` | Customise window and its controls |
| `src/skins.rs` | Built-in skins and skin files |
| `src/config.rs` | `hush.toml`, data folder, rules |
| `src/banner.rs` | Hiding Windows' banners |
| `src/reply.rs` | Replying through Notification Center |
| `src/quiet.rs` | Do not disturb detection |
| `src/packaged.rs` | Microsoft Store (packaged) mode |

## Releases
Every push is built by GitHub Actions. Publishing a release with a `vX.Y.Z` tag builds `hush.exe` and attaches it automatically a couple of minutes later.

Pull requests and issues are welcome.
