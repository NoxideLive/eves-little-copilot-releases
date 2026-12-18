# Overlay and hotkeys

Part 5 of 8 of the Eve's Little CoPilot usage guide.

[Index](README.md) · [Full guide](USAGE-GUIDE.md) · [← Previous](04-combat-character-market.md) · [Next →](06-settings.md)

## 10. The overlay

The overlay is a small always-on-top window over EVE with live stats, intel, alerts and timers. It never takes focus and never sends anything to the game. Turn it on in **Settings → Overlay**.

![Overlay as floating widgets: 1 Live stats, 2 Local intel, 3 Alerts, 4 Timers](images/14-overlay-floating-widgets.png)

- **(1) Live stats:** running sessions and ISK per hour.
- **(2) Local intel:** the pilot check of the last Local or fleet list you copied in EVE.
- **(3) Alerts:** recent notices, such as PI, industry jobs, market orders and session targets.
- **(4) Timers:** downtime countdown, running sessions and your own countdowns (defaults: wormhole static 16 h, PI extraction 2 days).

Other panels you can turn on: **Location**, **Fleet**, **Route** (next 5 jumps with security and kills), **Threat Fit**, **Chain & signatures**, **Signatures** (from Aperture) and **Nearby kills**.

![Settings → Overlay: 1 Show the overlay, 2 Click-through, 3 Hide when EVE isn't in front, 4 Layout and Placement, 5 Background opacity and text size, 6 Refresh and panel order](images/18-settings-overlay.png)

- **(1)** Turn the overlay on or off. **Ctrl+Shift+O** does the same.
- **(2)** **Click-through:** clicks pass through to EVE. **Ctrl+Alt+I** lets the overlay catch the mouse so you can move, resize or click it. Esc returns to click-through.
- **(3)** Optionally hide the overlay when EVE isn't in front.
- **(4)** **Layout:** Compact (one line per panel) or Expanded. **C** toggles it inside the overlay. **Placement:** Floating widgets (default), Docked panel (one column on the left) or Top bar (one line across the top). The top bar only shows information; it has no drop-down.
- **(5)** Background opacity and text size.
- **(6)** Refresh interval and the order of panels.

Each panel can have its own opacity, text size and "only show when it has something to show". Positions and sizes are remembered per monitor.

---

## 11. Hotkeys and keyboard shortcuts

Change hotkeys in **Settings → Hotkeys**. Click **Record** and press the keys, or **Clear** to unbind.

![Settings → Hotkeys: 1 open the menu from anywhere, 2 open the menu when EVE or CoPilot is in front, 3 scope letter hint, 4 Back and Forward](images/24-settings-hotkeys.png)

| Hotkey | Default | Works |
|---|---|---|
| **(1)** Open the menu | **Ctrl+Shift+K** | In every app |
| **(2)** Open the menu | **Ctrl+K** | Only while EVE or CoPilot is in front |
| History | **Ctrl+Shift+H** | EVE or CoPilot in front |
| **(4)** Back / Forward | **Alt+Left** / **Alt+Right** | EVE or CoPilot in front: set destination one step back or forward in your travel history |
| Menu window interact | **Ctrl+Shift+I** | EVE or CoPilot in front |
| Show/hide the overlay | **Ctrl+Shift+O** | EVE or CoPilot in front |
| Overlay click-through on/off | **Ctrl+Alt+I** | EVE or CoPilot in front |
| Apply safer route | **Alt+Shift+S** | EVE or CoPilot in front |
| Cycle favourite modes | **Ctrl+Alt+M** | EVE or CoPilot in front |
| Switch active pilot | **Alt+Shift+P** | In the menu |
| Menu scopes (Destination, Waypoint, Pilots, Corps, Items, Modes) | unbound | EVE or CoPilot in front |

**(3)** While Ctrl is still held after Ctrl+K, the menu can show a small line with the scope letters.

Only **Ctrl+Shift+K** works in every app. The other keys work while EVE or CoPilot is in front, so other apps keep their own shortcuts.
