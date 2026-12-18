# Settings

Part 6 of 8 of the Eve's Little CoPilot usage guide.

[Index](README.md) · [Full guide](USAGE-GUIDE.md) · [← Previous](05-overlay-and-hotkeys.md) · [Next →](07-updates-and-rollback.md)

## 12. Settings

Open **Settings** from the bottom of the left rail, or press **,** . Use **Search settings** to find a setting, and **Reset section** to restore a section's defaults.

| Section | What it controls |
|---|---|
| **General** | Follow the focused EVE window, what the Close button does (Quit or Minimise to tray), menu window click-through, character switch preview |
| **Modes** | Pilot modes: named sets of overlay, quick action and menu rules |
| **Profiles** | Per-character settings snapshots |
| **Quick actions** | Stored commands you run from the menu or a hotkey |
| **Characters** | Add, re-login or remove characters, and ESI permissions |
| **Intel** | Watched chats (Corp, Alliance, Fleet), extra and ignored intel channels, live zKillboard feed and radius, BAIT badge, wardec watch |
| **Navigation** | Default route type, avoid systems, tracked wormholes, Thera / Turnur, ESI travel tracking, gate check |
| **Sessions** | Auto-stop idle sessions, session rows in the Quick panel, break reminder |
| **Auto-tracking** | Automatic ratting, PI, mining, exploration, industry and trading sessions, ISK/h target, PI warnings |
| **Overlay** | See [The overlay](05-overlay-and-hotkeys.md#10-the-overlay) |
| **Alerts & Sound** | Desktop notifications, alert sound, spoken alerts, intel alert range, combat alerts, price alerts, skill queue warnings |
| **Clipboard** | Which copied text is detected |
| **Aperture** | Aperture address, probe scan upload, jump offers |
| **Logs & Files** | Turn on EVE log reading |
| **Market** | Trade hubs, compressed ore prices |
| **Hotkeys** | See [Hotkeys](05-overlay-and-hotkeys.md#11-hotkeys-and-keyboard-shortcuts) |
| **Data / SDE** | Game data (SDE) used for systems, items and routes, and automatic updates of it |
| **Logging** | CoPilot's own diagnostic log, for problem reports |
| **About & updates** | Version, update channel, check for updates, rollback |

### Modes

![Settings → Modes: 1 automatic mode switching and favourites, 2 built-in and custom modes with Use, Preview and Clone, 3 mode rules (next image)](images/26-settings-modes.png)

![Settings → Modes: 3 the rules of the selected mode](images/26b-settings-modes-rules.png)

- **(1)** Modes can switch automatically when a session starts or from your ship type. Set the favourite modes and their cycle order (**Ctrl+Alt+M** cycles them).
- **(2)** There are 22 built-in modes, including Travel / AFK-safe, Travel / Explorer, PvP / Roaming, Solo PvP, Fleet DPS, FC, Scout, Logi, Cyno, Hunter / Hotdrop, Ratting / PvE, Missions / PvE, Abyssal, Incursions, Faction Warfare, Wormhole daytrip, Wormhole resident, Exploration / Scanning, Mining / Farming, Hauling / Courier, Trading / Market and Industry. **Use for active character** activates one, **Preview changes** shows what would change, and **Clone** makes a custom copy.
- **(3)** The rules of the selected mode. Switching mode never writes to the game.

### Profiles

Save a snapshot of the current settings for a character. When that character logs in, its profile overrides the general settings. **Auto-switch mode per profile** applies the profile's mode.

### Quick actions

Give a stored command a label and an optional hotkey. It only runs when you trigger it.

### Characters

Add a character with **Add character** or **Log in with EVE**. Every login and re-login asks for all 25 required ESI scopes. If a permission is missing, the character is marked **re-sign**; use the **Re-login** button to approve it. Official ESI writes (set waypoint, open an in-game window, save a fit) still run only when you click or press a hotkey.

### Clipboard

![Settings → Clipboard: 1 Detect copied text, 2 Open the copied item with the menu, 3 Local pilot lists, 4 other kinds of copied text](images/17-settings-clipboard.png)

- **(1)** **Detect copied text:** while EVE is in front, copied text of a kind switched on below becomes the top row of the Ctrl+K menu. On macOS and Wayland, copies are picked up when you open the menu.
- **(2)** **Open the copied item with the menu:** when on, opening Ctrl+K right after a copy opens that item. When off, it waits as the top row.
- **(3)** **Local pilot lists** (on by default).
- **(4)** Other kinds, off by default: item lists, killmail links, system names, fittings, D-scan results and probe scanner results.

### Logs & Files

![Settings → Logs & Files: 1 files read per character, 2 log reading status, 3 CCP notice, 4 folder, consent and enable](images/16-settings-logs-files.png)

![Settings → Logs & Files: 2 the log folders found, shown in full](images/16b-settings-logs-folders.png)

Log reading is **off** until you turn it on.

- **(1)** How many recent log files per character are read at start-up.
- **(2)** Whether log reading is on, and which folders were found.
- **(3)** Notice: reading EVE chat and game logs is tolerated but not sanctioned by CCP. CoPilot only reads the files; it never reads game memory or sends input.
- **(4)** Optional folder, the **I understand** tick box, and **Enable log reading**.

Log reading powers intel reports from chat, combat alerts, and history from logs.

### Logging

Shows CoPilot's diagnostic log, with the log level and a button to open the folder. Include it if you're asked for it in a problem report.
