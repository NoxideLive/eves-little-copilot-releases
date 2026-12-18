# The Ctrl+K menu

Part 2 of 8 of the Eve's Little CoPilot usage guide.

[Index](README.md) · [Full guide](USAGE-GUIDE.md) · [← Previous](01-getting-started.md) · [Next →](03-intel-navigation-wormholes.md)

## 3. The Ctrl+K menu

The Ctrl+K menu is the quickest way to use CoPilot. From it you can set a destination, look up systems, pilots, corps and items, check intel from a pasted list, switch modes and start sessions.

**Open it** with **Ctrl+K** while EVE or CoPilot is the active window, or with **Ctrl+Shift+K** from any app. You can also click **Menu Ctrl+K** in the header.

### When the search box is empty

![Empty Ctrl+K menu: 1 search box, 2 History from EVE chat logs offer, 3 pinned and recent entries, 4 Show 40 more, 5 footer with key hints](images/04-ctrlk-empty.png)

- **(1) Search box.** Type a system, pilot, corp, item or command. The placeholder shows shorthand examples such as `d jita`, `p name` and `m pvp`.
- **(2) History from EVE chat logs.** An offer to fill your travel history from EVE logs. Reading EVE logs is tolerated but not sanctioned by CCP, so it stays off until you turn it on.
- **(3) Pinned and recent entries**, with a shortcut number on the right. Press **1–9** to open one.
- **(4) Show more** commands.
- **(5) Footer** with the main keys. **? keys** opens the full key list.

Nothing opens while you type. Use **↑** and **↓** to highlight a row, then press **Enter**.

### Key list

Press **?** with an empty search box to see every key.

![Ctrl+K key list: 1 Enter, Shift+Enter, Alt+Enter and Ctrl+Enter, 2 Tab row actions and Alt+letter scopes](images/05-ctrlk-key-legend.png)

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

![Shorthand d jita: 1 the scope chip, 2 Jita as the solar system to set as destination, 3 stations and other matches, 4 footer showing the destination keys](images/06-ctrlk-shorthand-destination.png)

- **(1)** The chip shows the active scope (**SET DESTINATION**).
- **(2)** The best match is highlighted. Press **Enter** to set it as your destination.
- **(3)** Other matches, such as stations in Jita.
- **(4)** The footer shows what Enter, Shift+Enter and Alt+Enter do here.

### Row actions

Highlight a row and press **Tab** to see its actions.

![Row actions for jita: 1 action list, 2 Pasted entry from the clipboard](images/07-ctrlk-row-actions.png)

- **(1)** Actions: **D** Set destination, **W** Add waypoint, **O** Open details, **C** Copy name, **P** Pin / unpin (slot 1–9), **M** Open in main window. Press the letter to run it.
- **(2)** If you pasted something with Ctrl+V, it appears here as a **Pasted:** entry.

### Details: systems

Press **Enter** on a system to open its details.

- A normal (k-space) system shows a small map of its gate neighbours. Click a neighbour to open it.
- A wormhole system shows its class and statics instead of a map.

![Wormhole system details for J113456: 1 class, 2 wormhole type and destination, 3 effects, 4 statics and connections, 5 activity in the last hour](images/09-ctrlk-wormhole-system-detail.png)

- **(1)** Wormhole class (here C4).
- **(2)** The wormhole type and where it leads.
- **(3)** System effects.
- **(4)** Statics and known connections, with their classes.
- **(5)** Ship kills, pod kills and jumps in the last hour.

Inside details, letter keys run the actions shown. For a system: **D** set destination, **W** add waypoint, **Z** zKillboard, **L** Dotlan. **C** copies the name, **M** opens it in the main window and **O** opens it in a separate window.

### Details: pilots and corps

![Pilot details for chasie: 1 letter-action hint, 2 zKillboard and EVE Who links, 3 intel figures, 4 footer](images/08-ctrlk-pilot-detail.png)

- **(1)** "Letters run the actions". Backspace or Esc goes back.
- **(2)** Links to **zKillboard** and **EVE Who** (corps and alliances also link to Dotlan). They open in your browser.
- **(3)** Intel figures: kills, losses, danger, gang size, security status and last seen, plus recent kills and losses and your notes.
- **(4)** The footer with the keys for this view.

For a pilot: **T** opens **Threat & fit** (the ships they usually fly and the fit they're likely using), **Z** opens zKillboard, **E** opens EVE Who and **N** opens your notes in the main window.

### Paste into the menu

Copy something in EVE, open the menu and press **Ctrl+V**. CoPilot recognises Local pilot lists, D-scan results, fits, killmail links and cargo or inventory rows, and shows the result as the top entry.

![Ctrl+V in the menu: 1 the Pasted: Local, 3 pilots entry at the top, 2 footer](images/10-ctrlk-pasted-local-list.png)

- **(1)** The pasted Local list is the top entry. Press **Enter** to check it, or **Ctrl+Enter** to open it in the main window.
- **(2)** Footer keys.

![Intel from the pasted Local list: 1 pilot count and summary, 2 each pilot with standing, corp and tags](images/11-ctrlk-local-list-intel.png)

### Modes and sessions from the menu

Type `m` and a space (or press Alt+M) to list pilot modes, then pick one.

![Modes scope: 1 the MODES chip, 2 the list of modes](images/13-ctrlk-modes-scope.png)

Type `t` to see sessions, or `start roam` / `stop` to start or stop one.

### Copied text and the menu

Settings → Clipboard can detect what you copy **while EVE is in front** and offer it at the top of the menu. Only **Local pilot lists** are detected by default. See [Clipboard](06-settings.md#clipboard) and the [known issue](08-feedback-and-known-issues.md#known-issues) about copied pilot names.
