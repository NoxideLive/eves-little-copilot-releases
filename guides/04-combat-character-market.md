# Combat, character and market

Part 4 of 8 of the Eve's Little CoPilot usage guide.

[Index](README.md) · [Full guide](USAGE-GUIDE.md) · [← Previous](03-intel-navigation-wormholes.md) · [Next →](05-overlay-and-hotkeys.md)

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

![Combat → Sessions: 1 tabs, 2 Auto-tracked period and export, 3 activity, 4 best hours and targets, 5 manual sessions](images/21-combat-sessions.png)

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

![Market → Appraisals: 1 tabs, 2 filters and saved count, 3 saved appraisals](images/23-market-appraisals.png)

- **Hubs:** compares Jita, Amarr, Dodixie, Rens and Hek (change the list in Settings → Market).
- **Haul estimate:** Jita sell total against buy total, with an optional compressed ore/gas value.
- **Price alerts:** get a desktop notification and sound when an item goes below or above a price. Uses cached hub prices.
