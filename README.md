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
│  • Acquires `termux-wake-lock` to        │
│    prevent CPU deep sleep                │
│  • Holds ongoing notification so Android │
│    deprioritizes it for OOM killing      │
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

  > **Critical stability fix:** the loop script acquires a `termux-wake-lock` on
  > start. Without this, Android kills the daemon when the screen turns off.
  > Also exclude Termux from battery optimization (Settings → Apps → Termux →
  > Battery → Unrestricted).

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
     code="$(echo "$result" | grep -o '"code":[[:space:]]*[0-9]*' | grep -o '[0-9][0-9]*')"
     if [ "$code" = "0" ]; then
       bash ~/.shortcuts/xxx.sh &
     fi
   fi
   ```

### ⚠️ Parsing `termux-dialog` output

`termux-dialog` prints **pretty-printed JSON with spaces** after colons:
```
{
  "code": -1,
  "text": "Diaper Pee",
  "index": 1
}
```

**Three gotchas that WILL break your event loop:**

1. **Regex must allow spaces after colons.** `grep -o '"index":[0-9]*'` won't match `"index": 1`. Always use `'"index":[[:space:]]*[0-9]*'`.

2. **`radio`, `sheet`, `spinner` always return `code: -1` even on selection.** Never gate on `code: 0` for these — only `confirm` distinguishes yes from cancel.

3. **`grep -o '[0-9]*'` matches zero-length strings.** Use `[0-9][0-9]*` (or `[0-9]+` with `grep -P`) to require at least one digit.

**Correct pattern for radio/sheet/spinner:**
```bash
result="$(termux-dialog radio -t "Select" -v "a,b,c" 2>/dev/null)"
idx="$(echo "$result" | grep -o '"index":[[:space:]]*[0-9]*' | grep -o '[0-9][0-9]*')"
if [ -n "$idx" ] && [ "$idx" -ge 0 ] 2>/dev/null; then
  # run selected item
fi
```

**Correct pattern for confirm:**
```bash
result="$(termux-dialog confirm -t "Proceed?" 2>/dev/null)"
code="$(echo "$result" | grep -o '"code":[[:space:]]*[0-9]*' | grep -o '[0-9][0-9]*')"
if [ "$code" = "0" ]; then
  # user confirmed
fi
```

## Troubleshooting

- **"tg_widget_layout fails"** — placed wrong widget type. Must be **Termux:GUI Widget**, not Termux:Widget.
- **Widget tap does nothing** — daemon was killed. Run `~/.shortcuts/tasks-widget-daemon-loop`.
- **Widget keeps dying after screen-off** — missing `termux-wake-lock`. The loop script now acquires it, but make sure you're running the updated version. Also exclude Termux from battery optimization.
- **Black overlay appears** — old daemon. Update to latest (uses background activity, no dialog popup).
- **Daemon dies quickly** — check `~/.config/tasks-widget/uuid` matches the widget's UUID. Delete and rerun.
- **Dialog opens but task doesn't run** — `termux-dialog` JSON parsing bug. The regex `'"index":[0-9]*'` fails on pretty-printed JSON (has spaces after colons). Also `radio` always returns `code: -1` — don't gate on `code: 0`. See the **Parsing** section above.