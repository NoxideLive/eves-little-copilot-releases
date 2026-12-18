# Updates, Stable, Nightly and rollback

Part 7 of 8 of the Eve's Little CoPilot usage guide.

[Index](README.md) · [Full guide](USAGE-GUIDE.md) · [← Previous](06-settings.md) · [Next →](08-feedback-and-known-issues.md)

## 13. Updates, Stable, Nightly and rollback

![Settings → About & updates on Nightly 0.3.1-nightly.2: 1 installed version, 2 update channel, 3 status, 4 Check for updates and Roll back to Stable (v0.3.0)](images/15-settings-about-updates.png)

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

![First-close prompt: 1 Cancel, 2 Minimise to tray, 3 Quit](images/27-first-close-prompt.png)

- **(1) Cancel** (or Esc, or the dialog's X) keeps the window open and asks again the next time you close it.
- **(2) Minimise to tray** saves that choice and hides the window to the tray.
- **(3) Quit** saves that choice and closes CoPilot.

Stable 0.3.0 doesn't have this prompt.
