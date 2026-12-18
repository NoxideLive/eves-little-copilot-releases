# Getting started

Part 1 of 8 of the Eve's Little CoPilot usage guide.

[Index](README.md) · [Full guide](USAGE-GUIDE.md) · [Next →](02-ctrl-k-menu.md)

## 1. Getting started

### Install on Windows

1. Download the installer from the [releases page](https://github.com/NoxideLive/eves-little-copilot-releases/releases). The Stable installer is named like `EvesLittleCoPilot_0.3.0_x64-setup.exe`. The Nightly one is named like `EvesLittleCoPilot_0.3.1-nightly.2_x64-setup.exe`.
2. Run it. The installer isn't code-signed yet, so Windows may say **"Windows protected your PC"**. Click **More info**, then **Run anyway**.
3. Open **Eves Little CoPilot** from the Start menu.

### Install on Linux

Download the AppImage (for example `EvesLittleCoPilot_0.3.0_amd64.AppImage`), make it executable (`chmod +x`) and run it.

### Choose your update channel

The first time CoPilot starts, it asks which updates you want.

![Channel picker on first run: 1 Stable (recommended), 2 Nightly](images/01-first-run-channel-picker.png)

- **(1) Stable (recommended):** tested releases.
- **(2) Nightly:** early development builds, which may have rough edges.

You can change this later in **Settings → About & updates**. After you pick one, a message confirms your choice:

![Message confirming the Stable channel (1)](images/02-channel-chosen-toast.png)

### Sign in with EVE

Click **Log in with EVE** in the top-right corner of the window. This opens EVE's official login page in your browser. Sign in there and approve the permissions. Every login and re-login asks for all 25 required ESI permissions (scopes). CoPilot never sees your EVE password. Your login stays on your PC, and tokens are never written to ordinary files.

You can add more than one character and switch between them (see [Several characters](04-combat-character-market.md#several-characters)).

### EVE display mode

If you use the overlay, run EVE in **Windowed** or **Fixed Window (borderless)** mode. The overlay can't draw over exclusive fullscreen.

---

## 2. The main window

![Main window layout: 1 left rail, 2 character picker, 3 header buttons, 4 page tabs, 5 page content; 6 Keys and Settings is in the next image](images/03-main-window-layout.png)

![Bottom of the left rail: 6 Keys and Settings](images/03b-main-window-keys-settings.png)

- **(1) Left rail:** the main sections, grouped as **FLY** (Intel, Nav, W-space), **FIGHT** (Combat), **PILOT** (Character) and **TRADE** (Market).
- **(2) Character picker:** shows the character CoPilot is tracking. Click it to switch characters.
- **(3) Header buttons:** **Paste** (opens Intel → Paste), **Menu Ctrl+K** (opens the Ctrl+K menu), **Aperture** and **Log in with EVE**.
- **(4) Page tabs:** the tabs of the current section, for example Paste, Local, Reports, Editors, Kill Feed and Notes in Intel.
- **(5) Page content.**
- **(6) Keys and Settings:** **Keys** opens the keyboard shortcut list. **Settings** opens the settings pages.

The status bar at the bottom shows whether log reading is on or off, and **? shortcuts** opens the shortcut list.

### Keyboard shortcuts in the main window

Press **?** (when you're not typing in a field) to see this list.

![Main window keyboard shortcuts: 1 note, 2 section and menu keys, 3 list navigation](images/25-main-window-keyboard-shortcuts.png)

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
