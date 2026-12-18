# Intel, navigation and wormholes

Part 3 of 8 of the Eve's Little CoPilot usage guide.

[Index](README.md) · [Full guide](USAGE-GUIDE.md) · [← Previous](02-ctrl-k-menu.md) · [Next →](04-combat-character-market.md)

## 4. Intel

Open **Intel** from the left rail. Tabs: **Paste**, **Local**, **Reports**, **Editors**, **Kill Feed**, **Notes**.

### Paste

Paste anything copied from EVE into the **Paste…** box: a pilot, corp or alliance name (one per line for a list), a Local member list, a D-scan result, a fit, a killmail link or cargo rows. CoPilot works out what it is and shows the matching result. **Ctrl+Enter** runs it, and **Alt+↑ / Alt+↓** moves through earlier pastes.

![Intel → Paste after pasting the pilot name Chasie: 1 tabs, 2 Aperture notice, 3 the pasted name, 4 likely type and Run Pilot](images/19-intel-paste-result.png)

- **(1)** Intel tabs.
- **(2)** Aperture notice: **Enter your corp's Aperture address in Settings first.** **Open Settings** opens Settings → Aperture with the cursor in the **Aperture address** field.
- **(3)** The name that was pasted.
- **(4)** The **LIKELY TYPE** buttons (PILOT, PILOT LIST, FLEET) and **Run Pilot**, which runs the check.

### Local

Checks the last Local list, with an option to **Include zKillboard threat (slower)**. Hovering a pilot can show their usual ships, K/D and last kill. A **BAIT** badge appears when Local looks like a corp stacking lure.

### Reports

Intel reports read from chat logs (Corp, Alliance, Fleet and any extra intel channels you add). This needs log reading (see [Logs & Files](06-settings.md#logs--files)). **Channels only (hide Local)** hides Local checks, and **Intel channels…** opens the channel settings. Select a report to see the channel, speaker, systems, jumps away, ships and flags, and to route to the reported system.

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

![Navigation → Route: 1 tabs, 2 From, To, Prefer and Avoid, 3 note about safer routes, 4 Quick panel (next image)](images/20-navigation-route-quick-panel.png)

![Navigation → Route: 4 the Quick panel on the right](images/20b-navigation-quick-panel.png)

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

![Wormholes → Observations: 1 tabs, 2 filters, 3 tracked connections list](images/22-wormholes-observations.png)

![Wormholes → Observations: 4 the Add connection form](images/22b-wormholes-add-connection.png)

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
