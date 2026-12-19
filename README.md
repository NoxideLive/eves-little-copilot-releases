# Eve's Little CoPilot – Usage Guide

For Stable **0.3.0** and Nightly **0.3.1-nightly.2**.

Eve's Little CoPilot (CoPilot) is a desktop helper for EVE Online. It plans routes, watches intel, tracks your sessions and tells you when something needs your attention. It **never presses keys, clicks or types in the game for you**. Anything that changes your in-game route only happens when you choose it.

The screenshots in this guide come from a test run with sample names. Orange boxes and numbered markers point at the parts the text describes.

**Links**
- Downloads and release notes: [Eve's Little CoPilot releases](https://github.com/NoxideLive/eves-little-copilot-releases/releases)
- [General feedback](https://docs.google.com/forms/d/e/1FAIpQLSdvMDQ_2QXd_pz2Ti0e5wjxvdUiKVD2ZYhuQjKmiQ2TINcbwA/viewform)
- [Report a problem](https://docs.google.com/forms/d/e/1FAIpQLSe0bhITE0PupBo0fGh8CDob5jcQYV01xjzD5OqtXIUGuqsGag/viewform)

## Topic guides

Prefer smaller pages? Each section is also available as its own guide:

1. [Getting started](guides/01-getting-started.md): Install on Windows or Linux, choose Stable or Nightly, sign in with EVE, and find your way around the main window.
2. [The Ctrl+K menu](guides/02-ctrl-k-menu.md): Opening the menu, keys, shorthand, row actions, details, pasting, modes and sessions.
3. [Intel, navigation and wormholes](guides/03-intel-navigation-wormholes.md): Intel tabs, routes and the map, wormholes and Aperture.
4. [Combat, character and market](guides/04-combat-character-market.md): Combat tools, sessions and auto-tracking, character pages, several characters and market tools.
5. [Overlay and hotkeys](guides/05-overlay-and-hotkeys.md): The overlay, its settings, and the hotkeys.
6. [Settings](guides/06-settings.md): Every settings section.
7. [Updates, Stable, Nightly and rollback](guides/07-updates-and-rollback.md): Update channels, signed updates, switching channels, rollback, and closing CoPilot.
8. [Feedback and known issues](guides/08-feedback-and-known-issues.md): Feedback forms, known issues and known gaps.

## Contents

1. [Getting started](#1-getting-started)
2. [The main window](#2-the-main-window)
3. [The Ctrl+K menu](#3-the-ctrlk-menu)
4. [Intel](#4-intel)
5. [Navigation](#5-navigation)
6. [Wormholes (W-space)](#6-wormholes-w-space)
7. [Combat](#7-combat)
8. [Character](#8-character)
9. [Market](#9-market)
10. [The overlay](#10-the-overlay)
11. [Hotkeys and keyboard shortcuts](#11-hotkeys-and-keyboard-shortcuts)
12. [Settings](#12-settings)
13. [Updates, Stable, Nightly and rollback](#13-updates-stable-nightly-and-rollback)
14. [Closing CoPilot and the tray](#14-closing-copilot-and-the-tray)
15. [Feedback and known issues](#15-feedback-and-known-issues)

---

## 1. Getting started

### Install on Windows

1. Download the installer from the [releases page](https://github.com/NoxideLive/eves-little-copilot-releases/releases). The Stable installer is named like `EvesLittleCoPilot_0.3.0_x64-setup.exe`. The Nightly one is named like `EvesLittleCoPilot_0.3.1-nightly.2_x64-setup.exe`.
2. Run it. The installer isn't code-signed yet, so Windows may say **"Windows protected your PC"**. Click **More info**, then **Run anyway**.
3. Open **Eves Little CoPilot** from the Start menu.

### Install on Linux

Download the AppImage (for example `EvesLittleCoPilot_0.3.0_amd64.AppImage`), make it executable (`chmod +x`) and run it.

### Choose your update channel

The first time CoPilot starts, it asks which updates you want.

![Channel picker on first run: 1 Stable (recommended), 2 Nightly](guides/images/01-first-run-channel-picker.png)

- **(1) Stable (recommended):** tested releases.
- **(2) Nightly:** early development builds, which may have rough edges.

You can change this later in **Settings → About & updates**. After you pick one, a message confirms your choice:

![Message confirming the Stable channel (1)](guides/images/02-channel-chosen-toast.png)

### Sign in with EVE

Click **Log in with EVE** in the top-right corner of the window. This opens EVE's official login page in your browser. Sign in there and approve the permissions. Every login and re-login asks for all 25 required ESI permissions (scopes). CoPilot never sees your EVE password. Your login stays on your PC, and tokens are never written to ordinary files.

You can add more than one character and switch between them (see [Several characters](#several-characters)).

### EVE display mode

If you use the overlay, run EVE in **Windowed** or **Fixed Window (borderless)** mode. The overlay can't draw over exclusive fullscreen.

---

## 2. The main window

![Main window layout: 1 left rail, 2 character picker, 3 header buttons, 4 page tabs, 5 page content; 6 Keys and Settings is in the next image](guides/images/03-main-window-layout.png)

![Bottom of the left rail: 6 Keys and Settings](guides/images/03b-main-window-keys-settings.png)

- **(1) Left rail:** the main sections, grouped as **FLY** (Intel, Nav, W-space), **FIGHT** (Combat), **PILOT** (Character) and **TRADE** (Market).
- **(2) Character picker:** shows the character CoPilot is tracking. Click it to switch characters.
- **(3) Header buttons:** **Paste** (opens Intel → Paste), **Menu Ctrl+K** (opens the Ctrl+K menu), **Aperture** and **Log in with EVE**.
- **(4) Page tabs:** the tabs of the current section, for example Paste, Local, Reports, Editors, Kill Feed and Notes in Intel.
- **(5) Page content.**
- **(6) Keys and Settings:** **Keys** opens the keyboard shortcut list. **Settings** opens the settings pages.

The status bar at the bottom shows whether log reading is on or off, and **? shortcuts** opens the shortcut list.

### Keyboard shortcuts in the main window

Press **?** (when you're not typing in a field) to see this list.

![Main window keyboard shortcuts: 1 note, 2 section and menu keys, 3 list navigation](guides/images/25-main-window-keyboard-shortcuts.png)

| Keys | Does |
|---|---|
| **1 – 6** | Intel, Navigation, Wormholes, Combat, Character, Market |
| **[** / **]** | Previous / next tab |
| **/** | Focus the filter (or the paste box) |
| **Esc** | Clear the focused filter, close dialogs |
| **Ctrl+K** | Open the menu (**Ctrl+Shift+K** from any app). Keep Ctrl held and press a letter (D W S P C K I H M T F G) to open a section of the menu |
| **V** | Paste the clipboard into this page's paste box (otherwise Intel → Paste) |
| **↑ ↓ Enter** | Move through the page's list, Enter opens the detail |
| **,** | Settings |
| **?** | This list |

---

## 3. The Ctrl+K menu

The Ctrl+K menu is the quickest way to use CoPilot. From it you can set a destination, look up systems, pilots, corps and items, check intel from a pasted list, switch modes and start sessions.

**Open it** with **Ctrl+K** while EVE or CoPilot is the active window, or with **Ctrl+Shift+K** from any app. You can also click **Menu Ctrl+K** in the header.

### When the search box is empty

![Empty Ctrl+K menu: 1 search box, 2 History from EVE chat logs offer, 3 pinned and recent entries, 4 Show 40 more, 5 footer with key hints](guides/images/04-ctrlk-empty.png)

- **(1) Search box.** Type a system, pilot, corp, item or command. The placeholder shows shorthand examples such as `d jita`, `p name` and `m pvp`.
- **(2) History from EVE chat logs.** An offer to fill your travel history from EVE logs. Reading EVE logs is tolerated but not sanctioned by CCP, so it stays off until you turn it on.
- **(3) Pinned and recent entries**, with a shortcut number on the right. Press **1–9** to open one.
- **(4) Show more** commands.
- **(5) Footer** with the main keys. **? keys** opens the full key list.

Nothing opens while you type. Use **↑** and **↓** to highlight a row, then press **Enter**.

### Key list

Press **?** with an empty search box to see every key.

![Ctrl+K key list: 1 Enter, Shift+Enter, Alt+Enter and Ctrl+Enter, 2 Tab row actions and Alt+letter scopes](guides/images/05-ctrlk-key-legend.png)

| Keys | Does |
|---|---|
| Type | Search (best match first). Nothing opens until Enter |
| **↑ ↓** | Move the highlight |
| **Ctrl+↑ ↓** | Scroll the results or detail without moving the highlight |
| **PgUp PgDn** | Move a page |
| **Home End** | First / last row (when the search is empty, or with Ctrl) |
| **Enter** | Open the highlighted row |
| **Shift+Enter** | Set destination to the highlighted row |
| **Alt+Enter** | Add the highlighted row as a waypoint |
| **Ctrl+Enter** | Open the highlighted row in the main window |
| **Ctrl+E** | Search EVE (ESI) for the typed name |
| **Tab** | Actions for the highlighted row. Then press a letter to run one, or **P** to pin it |
| **Alt+letter** | Scope: D destination · W waypoint · S system · P pilot · C corp · K zKill · I item · H history · M modes · T sessions · F fleet · G commands. Press the same again to go back to All |
| Letter + space | The same scopes typed: `d jita`, `p chase`, `m pvp`. Words work too: `dest`, `wp`, `mode`, `start`, `stop` |
| **Ctrl+K, Ctrl+letter** | Keep Ctrl held after Ctrl+K, then press Ctrl+D / W / S / P / C / K / I / H / M / T / F / G to open straight into that scope. If you let go of Ctrl first, the letter just types |
| **1–9** | Open a pinned or recent slot (empty search). Add Shift to set it as the destination, or Alt to add it as a waypoint |
| **Alt+N** | Add the next gate on your route as a waypoint |
| **Alt+Shift+P** | Switch the active pilot |
| **Backspace** | On an empty search: remove the scope, then go back a level |
| **Alt+←**, or **←** at the start of the text | Back a level |
| **Esc** | Back one level (actions, detail, scope, typed shorthand). At the top it closes the menu |
| **Ctrl+V** | Paste. CoPilot recognises what you pasted and shows it as the top entry; Enter runs it |
| **?** | This list (empty search) |

### Shorthand

Type a letter, a space and a name to search only one kind of thing:

| Type | Does |
|---|---|
| `d jita` | Set destination to Jita |
| `w jita` | Add Jita as a waypoint |
| `s jita` | Look up a system, constellation or region |
| `p chase` | Look up a pilot |
| `c goons` | Look up a corporation or alliance, by name or ticker |
| `k jita` | Search zKillboard kills |
| `i tritanium` | Look up an item and its price |
| `h` | Your jump history |
| `m pvp` | Switch pilot mode |
| `t` | Start or stop a session (`start roam`, `stop`) |
| `f` | Find a fleet member |
| `g` | Run a command or open a page |

Words work instead of letters, for example `dest jita`, `wp jita`, `pilot chase`, `zkill jita` and `price tritanium`. `+jita` adds Jita as a waypoint, and the older colon forms such as `p:chase` or `d:jita` still work. `>` works like `g`.

![Shorthand d jita: 1 the scope chip, 2 Jita as the solar system to set as destination, 3 stations and other matches, 4 footer showing the destination keys](guides/images/06-ctrlk-shorthand-destination.png)

- **(1)** The chip shows the active scope (**SET DESTINATION**).
- **(2)** The best match is highlighted. Press **Enter** to set it as your destination.
- **(3)** Other matches, such as stations in Jita.
- **(4)** The footer shows what Enter, Shift+Enter and Alt+Enter do here.

### Row actions

Highlight a row and press **Tab** to see its actions.

![Row actions for jita: 1 action list, 2 Pasted entry from the clipboard](guides/images/07-ctrlk-row-actions.png)

- **(1)** Actions: **D** Set destination, **W** Add waypoint, **O** Open details, **C** Copy name, **P** Pin / unpin (slot 1–9), **M** Open in main window. Press the letter to run it.
- **(2)** If you pasted something with Ctrl+V, it appears here as a **Pasted:** entry.

### Details: systems

Press **Enter** on a system to open its details.

- A normal (k-space) system shows a small map of its gate neighbours. Click a neighbour to open it.
- A wormhole system shows its class and statics instead of a map.

![Wormhole system details for J113456: 1 class, 2 wormhole type and destination, 3 effects, 4 statics and connections, 5 activity in the last hour](guides/images/09-ctrlk-wormhole-system-detail.png)

- **(1)** Wormhole class (here C4).
- **(2)** The wormhole type and where it leads.
- **(3)** System effects.
- **(4)** Statics and known connections, with their classes.
- **(5)** Ship kills, pod kills and jumps in the last hour.

Inside details, letter keys run the actions shown. For a system: **D** set destination, **W** add waypoint, **Z** zKillboard, **L** Dotlan. **C** copies the name, **M** opens it in the main window and **O** opens it in a separate window.

### Details: pilots and corps

![Pilot details for chasie: 1 letter-action hint, 2 zKillboard and EVE Who links, 3 intel figures, 4 footer](guides/images/08-ctrlk-pilot-detail.png)

- **(1)** "Letters run the actions". Backspace or Esc goes back.
- **(2)** Links to **zKillboard** and **EVE Who** (corps and alliances also link to Dotlan). They open in your browser.
- **(3)** Intel figures: kills, losses, danger, gang size, security status and last seen, plus recent kills and losses and your notes.
- **(4)** The footer with the keys for this view.

For a pilot: **T** opens **Threat & fit** (the ships they usually fly and the fit they're likely using), **Z** opens zKillboard, **E** opens EVE Who and **N** opens your notes in the main window.

### Paste into the menu

Copy something in EVE, open the menu and press **Ctrl+V**. CoPilot recognises Local pilot lists, D-scan results, fits, killmail links and cargo or inventory rows, and shows the result as the top entry.

![Ctrl+V in the menu: 1 the Pasted: Local, 3 pilots entry at the top, 2 footer](guides/images/10-ctrlk-pasted-local-list.png)

- **(1)** The pasted Local list is the top entry. Press **Enter** to check it, or **Ctrl+Enter** to open it in the main window.
- **(2)** Footer keys.

![Intel from the pasted Local list: 1 pilot count and summary, 2 each pilot with standing, corp and tags](guides/images/11-ctrlk-local-list-intel.png)

### Modes and sessions from the menu

Type `m` and a space (or press Alt+M) to list pilot modes, then pick one.

![Modes scope: 1 the MODES chip, 2 the list of modes](guides/images/13-ctrlk-modes-scope.png)

Type `t` to see sessions, or `start roam` / `stop` to start or stop one.

### Copied text and the menu

Settings → Clipboard can detect what you copy **while EVE is in front** and offer it at the top of the menu. Only **Local pilot lists** are detected by default. See [Clipboard](#clipboard) and the [known issue](#known-issues) about copied pilot names.

---

## 4. Intel

Open **Intel** from the left rail. Tabs: **Paste**, **Local**, **Reports**, **Editors**, **Kill Feed**, **Notes**.

### Paste

Paste anything copied from EVE into the **Paste…** box: a pilot, corp or alliance name (one per line for a list), a Local member list, a D-scan result, a fit, a killmail link or cargo rows. CoPilot works out what it is and shows the matching result. **Ctrl+Enter** runs it, and **Alt+↑ / Alt+↓** moves through earlier pastes.

![Intel → Paste after pasting the pilot name Chasie: 1 tabs, 2 Aperture notice, 3 the pasted name, 4 likely type and Run Pilot](guides/images/19-intel-paste-result.png)

- **(1)** Intel tabs.
- **(2)** Aperture notice: **Enter your corp's Aperture address in Settings first.** **Open Settings** opens Settings → Aperture with the cursor in the **Aperture address** field.
- **(3)** The name that was pasted.
- **(4)** The **LIKELY TYPE** buttons (PILOT, PILOT LIST, FLEET) and **Run Pilot**, which runs the check.

### Local

Checks the last Local list, with an option to **Include zKillboard threat (slower)**. Hovering a pilot can show their usual ships, K/D and last kill. A **BAIT** badge appears when Local looks like a corp stacking lure.

### Reports

Intel reports read from chat logs (Corp, Alliance, Fleet and any extra intel channels you add). This needs log reading (see [Logs & Files](#logs--files)). **Channels only (hide Local)** hides Local checks, and **Intel channels…** opens the channel settings. Select a report to see the channel, speaker, systems, jumps away, ships and flags, and to route to the reported system.

### Editors

Applies intel follow-up lines such as *clr*, *+3*, *moved to* and *still there* to the state of each system.

### Kill Feed

Recent kills within 5 jumps (change the range in Settings → Intel), from the live zKillboard feed.

### Notes

Your own notes and tags on pilots and corps, for example *red*, *blue*, *cyno* or *hunter*.

---

## 5. Navigation

Tabs: **Route**, **Map**, **Bookmarks**, **History**, **Sov & FW**.

### Route

![Navigation → Route: 1 tabs, 2 From, To, Prefer and Avoid, 3 note about safer routes, 4 Quick panel (next image)](guides/images/20-navigation-route-quick-panel.png)

![Navigation → Route: 4 the Quick panel on the right](guides/images/20b-navigation-quick-panel.png)

- **(1)** Navigation tabs.
- **(2)** **From** (current system by default), **To**, **Prefer** (Shorter, Safer or Less secure) and **Avoid** (systems to skip). Click **Plan**, then **Set destination** or **Add waypoint**.
- **(3)** Safer routes are worked out on your PC from the game data and may differ from the route EVE shows. Routes also highlight gate kills and dictor/HIC risk.
- **(4)** The **Quick** panel: Paste & detect, mode switching, starting and stopping sessions, and history back/forward.

Routes can use wormholes you track, or Thera / Turnur shortcuts, if you turn those on in Settings → Navigation. When danger along your route changes, CoPilot suggests a safer route but never applies it by itself. **Alt+Shift+S** applies the last suggested safer route.

### Map

A region map and a universe view with overlays for kills, jumps, intel, camps, smartbombs, sovereignty, faction warfare, incursions, Thera, your fleet and your route. Presets: **Roam**, **Haul** and **Rat**. It can follow your active character and draw your recent jumps as a fading trail. Hover a system to see its security, kills in the last hour and which of your characters are there.

### Bookmarks

Saved places such as home, staging and market stations. Select one to plan a route to it.

### History

Your jumps, docks and undocks, from ESI location tracking and game logs. **Back** and **Forward** step through it. **Ctrl+Shift+H** opens the menu on your history.

### Sov & FW

Sovereignty and faction warfare information for systems.

---

## 6. Wormholes (W-space)

Tabs: **Lookup**, **Observations**, **Probe memory**, **Activity**.

### Lookup

Type a wormhole code (for example H296 or K162) or a J-system and click **Look up**. You see the destination class, mass limits and lifetime, or the system's class, effect and statics. You can record a system's statics and effect from your own scans, because ESI doesn't publish them.

### Observations

![Wormholes → Observations: 1 tabs, 2 filters, 3 tracked connections list](guides/images/22-wormholes-observations.png)

![Wormholes → Observations: 4 the Add connection form](guides/images/22b-wormholes-add-connection.png)

- **(1)** Wormhole tabs.
- **(2)** Paste a probe scan, and filter by From system or life state.
- **(3)** Tracked connections. Select one to **Log jump**, **Mark EOL** or **Close** it. **Closed** shows closed connections.
- **(4)** Add a connection by hand: type, signature, from and to, and tick **End of life** if it applies.

CoPilot warns you when a wormhole is close to collapsing or to its mass limit, and when a wormhole polarization timer ends.

### Probe memory

Stores scanner output per system so D-scan locate can use it as a hint.

### Activity

Signatures logged from your probe scans, filtered by system or group.

### Aperture

If your corp runs **Aperture** (a wormhole mapping tool), enter its address in the **Aperture address** field in **Settings → Aperture** (`https://host[:port]`). There is no public default. On Intel → Paste, **Open Settings** in the Aperture card takes you straight to that field. Once the address is saved, the card shows **Not logged in** and a **Login via Aperture** button. Then you can:
- see cached Aperture signatures in the Ctrl+K menu and on the overlay;
- optionally upload probe scans to the active map 5 seconds after you copy them (you can cancel during the wait);
- get offers to add a connection or a system after a jump. Nothing is written unless you click **Add**, and offers expire after 2 minutes;
- optionally show **Set destination** on Aperture systems.

---

## 7. Combat

Tabs: **Live**, **D-scan**, **Fleet**, **Killmail**, **Threat Fit**, **Insurance**, **Kills & Losses**, **Sessions**.

- **Live:** start or stop a play session or a roam, and reset counters. Combat alerts (scrams, neuts, heavy damage) need log reading.
- **D-scan:** paste D-scan results to see ships and threats, and use D-scan locate (range triangulation) with an optional probe hint.
- **Fleet:** fleet members, their systems and jumps to the FC, stragglers, **Copy fleet ping**, **Route to FC** and doctrine checks. If you're fleet boss, you can turn on live fleet positions from ESI (read-only).
- **Killmail:** paste a killmail link to see the kill.
- **Threat Fit:** enter a ship and optionally a pilot to see the likely fit from recent zKillboard losses (cached for 1 hour).
- **Insurance:** insurance and alliance SRP estimate for a loss. This is an estimate, not a claim.
- **Kills & Losses:** your own recent kills and losses (needs EVE login with the killmail permission).
- **Sessions:** see below.

### Sessions and auto-tracking

![Combat → Sessions: 1 tabs, 2 Auto-tracked period and export, 3 activity, 4 best hours and targets, 5 manual sessions](guides/images/21-combat-sessions.png)

- **(1)** Combat tabs.
- **(2)** Auto-tracked activity for **1d**, **7d**, **30d** or **All**, with **Refresh now** and **Export CSV**.
- **(3)** Current activity. With auto-tracking on, CoPilot works out ratting, PI, mining, exploration, industry and trading sessions from read-only ESI data.
- **(4)** Best hours and targets.
- **(5)** Manual sessions (play, roam, fleet, ratting, wormhole). Play sessions are timers. Others stop after a quiet period (30 minutes by default).

Auto-tracking settings are in **Settings → Auto-tracking**, including which characters are tracked, the ISK/h target and where live stats are shown.

---

## 8. Character

Tabs: **Overview**, **Skills**, **Clones & Implants**, **Wallet**, **Assets**. You need to log in with EVE to see these.

- **Overview:** server status, and buttons to open your fitting, skill queue and inventory.
- **Skills:** your skill queue (next 5 shown on the overview). CoPilot warns when a queue is empty or ends soon.
- **Clones & Implants:** active implants and jump clones.
- **Wallet:** wallet journal.
- **Assets:** your assets, and **Find** to search for an item or ship across all your logged-in characters.

### Several characters

Add more characters in **Settings → Characters**. With **Follow the focused EVE window** on, the active character switches to whichever EVE client is in front (it only reads window titles). **Alt+Shift+P** switches the active pilot.

---

## 9. Market

Tabs: **Price Check**, **Fit Appraisal**, **Appraisals**, **Hubs**, **Haul estimate**, **Price alerts**.

- **Price Check:** look up an item at a trade hub.
- **Fit Appraisal:** paste a ship name or an EFT fit to appraise it. **Save to game** is offered where available.
- **Appraisals:** saved price checks and appraisals.

![Market → Appraisals: 1 tabs, 2 filters and saved count, 3 saved appraisals](guides/images/23-market-appraisals.png)

- **Hubs:** compares Jita, Amarr, Dodixie, Rens and Hek (change the list in Settings → Market).
- **Haul estimate:** Jita sell total against buy total, with an optional compressed ore/gas value.
- **Price alerts:** get a desktop notification and sound when an item goes below or above a price. Uses cached hub prices.

---

## 10. The overlay

The overlay is a small always-on-top window over EVE with live stats, intel, alerts and timers. It never takes focus and never sends anything to the game. Turn it on in **Settings → Overlay**.

![Overlay as floating widgets: 1 Live stats, 2 Local intel, 3 Alerts, 4 Timers](guides/images/14-overlay-floating-widgets.png)

- **(1) Live stats:** running sessions and ISK per hour.
- **(2) Local intel:** the pilot check of the last Local or fleet list you copied in EVE.
- **(3) Alerts:** recent notices, such as PI, industry jobs, market orders and session targets.
- **(4) Timers:** downtime countdown, running sessions and your own countdowns (defaults: wormhole static 16 h, PI extraction 2 days).

Other panels you can turn on: **Location**, **Fleet**, **Route** (next 5 jumps with security and kills), **Threat Fit**, **Chain & signatures**, **Signatures** (from Aperture) and **Nearby kills**.

![Settings → Overlay: 1 Show the overlay, 2 Click-through, 3 Hide when EVE isn't in front, 4 Layout and Placement, 5 Background opacity and text size, 6 Refresh and panel order](guides/images/18-settings-overlay.png)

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

![Settings → Hotkeys: 1 open the menu from anywhere, 2 open the menu when EVE or CoPilot is in front, 3 scope letter hint, 4 Back and Forward](guides/images/24-settings-hotkeys.png)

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

---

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
| **Overlay** | See [The overlay](#10-the-overlay) |
| **Alerts & Sound** | Desktop notifications, alert sound, spoken alerts, intel alert range, combat alerts, price alerts, skill queue warnings |
| **Clipboard** | Which copied text is detected |
| **Aperture** | Aperture address, probe scan upload, jump offers |
| **Logs & Files** | Turn on EVE log reading |
| **Market** | Trade hubs, compressed ore prices |
| **Hotkeys** | See [Hotkeys](#11-hotkeys-and-keyboard-shortcuts) |
| **Data / SDE** | Game data (SDE) used for systems, items and routes, and automatic updates of it |
| **Logging** | CoPilot's own diagnostic log, for problem reports |
| **About & updates** | Version, update channel, check for updates, rollback |

### Modes

![Settings → Modes: 1 automatic mode switching and favourites, 2 built-in and custom modes with Use, Preview and Clone, 3 mode rules (next image)](guides/images/26-settings-modes.png)

![Settings → Modes: 3 the rules of the selected mode](guides/images/26b-settings-modes-rules.png)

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

![Settings → Clipboard: 1 Detect copied text, 2 Open the copied item with the menu, 3 Local pilot lists, 4 other kinds of copied text](guides/images/17-settings-clipboard.png)

- **(1)** **Detect copied text:** while EVE is in front, copied text of a kind switched on below becomes the top row of the Ctrl+K menu. On macOS and Wayland, copies are picked up when you open the menu.
- **(2)** **Open the copied item with the menu:** when on, opening Ctrl+K right after a copy opens that item. When off, it waits as the top row.
- **(3)** **Local pilot lists** (on by default).
- **(4)** Other kinds, off by default: item lists, killmail links, system names, fittings, D-scan results and probe scanner results.

### Logs & Files

![Settings → Logs & Files: 1 files read per character, 2 log reading status, 3 CCP notice, 4 folder, consent and enable](guides/images/16-settings-logs-files.png)

![Settings → Logs & Files: 2 the log folders found, shown in full](guides/images/16b-settings-logs-folders.png)

Log reading is **off** until you turn it on.

- **(1)** How many recent log files per character are read at start-up.
- **(2)** Whether log reading is on, and which folders were found.
- **(3)** Notice: reading EVE chat and game logs is tolerated but not sanctioned by CCP. CoPilot only reads the files; it never reads game memory or sends input.
- **(4)** Optional folder, the **I understand** tick box, and **Enable log reading**.

Log reading powers intel reports from chat, combat alerts, and history from logs.

### Logging

Shows CoPilot's diagnostic log, with the log level and a button to open the folder. Include it if you're asked for it in a problem report.

---

## 13. Updates, Stable, Nightly and rollback

![Settings → About & updates on Nightly 0.3.1-nightly.2: 1 installed version, 2 update channel, 3 status, 4 Check for updates and Roll back to Stable (v0.3.0)](guides/images/15-settings-about-updates.png)

- **(1) Installed version.**
- **(2) Update channel:** **Stable** or **Nightly**.
- **(3) Status**, for example *Up to date* or *Update available*. **Last checked** shows when CoPilot last looked.
- **(4) Check for updates.** CoPilot also checks on start-up and every few hours.

**How updates work**
- Updates are signed. CoPilot asks before it downloads anything and never updates silently. Click **Update now** to install.
- **Nightly** gets the latest development builds (for example 0.3.1-nightly.2).
- If you switch from Nightly **back to Stable**, you keep your current version until a newer Stable release is out.
- **Roll back to Stable (vX.Y.Z)** appears in Settings → About & updates only while you're on a Nightly build and the current Stable release is older than it. For example, on Nightly 0.3.1-nightly.2 it offers Stable 0.3.0. It installs that Stable release after you click it.
- Once the next Stable is out (for example 0.3.1), the app no longer offers a roll back to the older Stable.
- You can always downgrade by hand: download the older Stable installer from the [releases page](https://github.com/NoxideLive/eves-little-copilot-releases/releases) and install it over your current version. This works on Stable too, which never offers a downgrade inside the app.

---

## 14. Closing CoPilot and the tray

In **Settings → General → Close button**, choose what the window's close button does:
- **Quit** closes CoPilot.
- **Minimise to tray** keeps it running in the notification area, with a **Quit** item in the tray menu.

**Nightly 0.3.1-nightly.2:** the first time you close the main window, before a choice has been saved, CoPilot asks **Close Eve's Little CoPilot?** (**Saved for next time. Change it later in Settings → General.**):

![First-close prompt: 1 Cancel, 2 Minimise to tray, 3 Quit](guides/images/27-first-close-prompt.png)

- **(1) Cancel** (or Esc, or the dialog's X) keeps the window open and asks again the next time you close it.
- **(2) Minimise to tray** saves that choice and hides the window to the tray.
- **(3) Quit** saves that choice and closes CoPilot.

Stable 0.3.0 doesn't have this prompt.

---

## 15. Feedback and known issues

### Feedback

- General feedback: [General feedback form](https://docs.google.com/forms/d/e/1FAIpQLSdvMDQ_2QXd_pz2Ti0e5wjxvdUiKVD2ZYhuQjKmiQ2TINcbwA/viewform)
- Something broken: [Report a problem form](https://docs.google.com/forms/d/e/1FAIpQLSe0bhITE0PupBo0fGh8CDob5jcQYV01xjzD5OqtXIUGuqsGag/viewform)

Please include what you did, what you expected and what happened, a screenshot if you can, your CoPilot version and channel, and your Windows version and screen setup. Please don't send passwords or login codes.

### Known issues

- **A copied pilot name doesn't appear at the top of Ctrl+K.** If you copy a single pilot name in EVE and open the Ctrl+K menu, the pilot isn't offered at the top, so the planned "copy, Ctrl+K, Enter, Z" route to zKillboard doesn't work yet. Workaround: open the menu and type the pilot's name (or `p` and the name), or press **Ctrl+V** in the menu to paste it. Copied **Local pilot lists** are detected and can appear as the top entry.

![Known issue: Chasie was copied before Ctrl+K was opened. 1 the search box is empty, 2 the list has no "Copied: Pilot Chasie" entry at the top](guides/images/12-ctrlk-copied-pilot-known-issue.png)

### Known gaps (not bugs)

- Wormhole chains only show the systems you've actually jumped through.
- The top-bar overlay has no drop-down.
- Signatures don't show their distance yet.
