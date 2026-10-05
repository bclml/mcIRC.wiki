# Updating

**Help > Check for updates** downloads the newest version from GitHub and installs it - **and your addons**: newer addons are updated together with mcIRC, or on their own when only they are newer (they run the new version at once, no restart). mcIRC also checks quietly once a day and says so in the Status window, for the app and for addons.

- Your **settings, installed addons, logs and node memory are never touched**.
- Files that get replaced are backed up to `backup/` first.
- If you edited `emergency_agent.py`, your copy is kept and the new one is saved beside it as `emergency_agent.py.new`.
- Installed addons are refreshed when the new version ships a newer package.

Restart mcIRC after an update.
