# Termux Widgets

Home-screen launcher widget for Termux on Android using **Termux:GUI**.

## Architecture

```
┌──────────────────────────────────────────┐
│  Termux:GUI Widget (home screen)         │
│  ┌──────────────┐                        │
│  │  🧸 Tasks   │  ← remote button       │
│  └──────────────┘                        │
└─────────────────┬────────────────────────┘
                  │ remote click
┌─────────────────▼────────────────────────┐
│  tasks-widget-daemon (tgui-bash script)  │
│  • Background activity (no popup)        │
│  • Remote layout with buttons            │
│  • Event loop dispatches clicks          │
└─────────────────┬────────────────────────┘
                  │
┌─────────────────▼────────────────────────┐
│  tasks-widget-daemon-loop (bash wrapper) │
│  • Auto-restart if Android kills daemon  │
└──────────────────────────────────────────┘
```

## Files

| Path | Purpose |
|------|---------|
| `scripts/tasks-widget-daemon` | The daemon — runs as a background activity, listens for widget clicks |
| `scripts/tasks-widget-daemon-loop` | Auto-restart wrapper — relaunches daemon if killed |
| `scripts/tasks-widget-boot` | Termux:Boot hook — auto-starts at boot |
| `tasks/` | Task scripts listed by the Tasks button (one per file) |

## Setup

**Requirements:**
- [Termux:GUI](https://f-droid.org/packages/com.termux.gui/) (F-Droid)
- `termux-gui-bash` and `termux-api` packages:
  ```bash
  pkg install termux-gui-bash termux-api
  ```
- Optional: [Termux:Boot](https://f-droid.org/packages/com.termux.boot/) for auto-start

**Install:**
```bash
mkdir -p ~/.shortcuts ~/.termux/boot
cp scripts/tasks-widget-daemon ~/.shortcuts/
cp scripts/tasks-widget-daemon-loop ~/.shortcuts/
cp scripts/tasks-widget-boot ~/.termux/boot/tasks-widget
chmod +x ~/.shortcuts/tasks-widget-daemon ~/.shortcuts/tasks-widget-daemon-loop ~/.termux/boot/tasks-widget

# Optional: install the example task scripts
cp -r tasks ~/.shortcuts/tasks
chmod +x ~/.shortcuts/tasks/*
```

**Place widget:**
1. Long-press home screen → Widgets → **Termux:GUI Widget**
2. Note the UUID shown in the toast/notification

**Start:**
```bash
# First run — enter UUID when prompted
~/.shortcuts/tasks-widget-daemon

# Or with auto-restart:
~/.shortcuts/tasks-widget-daemon-loop
```

## Adding task scripts

Drop any executable script in `~/.shortcuts/tasks/`. The widget's Tasks button lists them all via `termux-dialog radio`.

Example task scripts are in `tasks/` — they fire HTTP POSTs to trigger quick actions (baby tracking, IoT, etc.). Use them as a template for your own.

## Extending — adding custom buttons

Edit `tasks-widget-daemon` — two places:

1. **Widget Layout** — add a new remote button:
   ```bash
   btn_xxx="$(tg_remote_create_button "$rl")"
   tg_remote_text "$rl" "$btn_xxx" "🏷️ Label"
   ```

2. **Event Loop** — add an `elif` dispatch:
   ```bash
   elif [ "$id" = "$btn_xxx" ]; then
     result="$(termux-dialog confirm -t "Run?")"
     if echo "$result" | grep -q '"text":"yes"'; then
       bash ~/.shortcuts/xxx.sh &
     fi
   fi
   ```

## Troubleshooting

- **"tg_widget_layout fails"** — placed wrong widget type. Must be **Termux:GUI Widget**, not Termux:Widget.
- **Widget tap does nothing** — daemon was killed. Run `~/.shortcuts/tasks-widget-daemon-loop`.
- **Black overlay appears** — old daemon. Update to latest (uses background activity, no dialog popup).
- **Daemon dies quickly** — check `~/.config/tasks-widget/uuid` matches the widget's UUID. Delete and rerun.