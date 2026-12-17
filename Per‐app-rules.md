# Per-app rules

You can treat each app differently. Open [[Customise window]] > **Apps**. Every app that has sent you a notification is listed there.

| Option | What it does |
|---|---|
| Colour | Gives the app a fixed accent colour instead of an automatic one |
| Stay | How long its cards stay, or until closed |
| Mute | Hides its cards completely. Its notifications still go to Notification Center |

## In the settings file
Rules are saved in `hush.toml` as `[[rules]]` entries. Leave out anything you don't want to change:

```toml
[[rules]]
app = "WhatsApp"
accent = "#bfe3f8"
duration_secs = 0.0   # 0 = stays until you close it

[[rules]]
app = "Microsoft Store"
mute = true

[[rules]]
app = "Outlook"
silent = true         # no Hush sound for this app
```

`silent` is only available in the file for now.

## Hiding apps without a rule
Add app names to `ignore_apps` under `[behavior]` to hide them:

```toml
[behavior]
ignore_apps = ["Windows Security", "OneDrive"]
```

See [[Settings file]] for every option.
