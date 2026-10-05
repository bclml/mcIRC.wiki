# Addons

mcIRC itself is chat. Everything else is an **addon**. A new setup installs and switches on **[MeshCore tools](MeshCore-Tools)**; everything else you choose. Open **Tools > Addons**:

- **Browse online catalog** - addons reviewed and *tested* by the maintainers. Pick one, press Install.
- **Install from file / folder** - an addon you downloaded or are developing.
- **Update** - installs newer versions of your addons from the catalog.
- Switch them on and off in the same window. **Double-click an addon** (or Settings...) to open its settings in their own window, including **Use on these nodes** when you connect [more than one node](Multiple-Nodes) (default: the main node).

## In the catalog
- **MeshCore tools** - node clock, channels, backup & restore, firmware check / update, **Wi-Fi firmware builder**, path tools, packet monitor, radio health, coverage map. See [MeshCore Tools](MeshCore-Tools).
- **Weather bot** - answers `wx <place>` (city, postal code, ZIP, node name or lat,lon), `gwx`, `aqi`, `sun`, `moon`, `solar`, `rain`, `aurora`, `satpass` and more, in the channels you choose (default `#weather`).
- **Fun bot** - `dice`, `roll`, `magic8`, `joke`, `dadjoke`, `hacker`, `catfact`, `wc` (World Cup), each on for the channels you choose.
- **Bot help** - answers `bothelp` with the bot commands that work in that channel; optional daily reminder.
- **Channel list** - answers `channel list` with the channels you keep in its list.
- **Auto reply** - keyword rules: choose the words, the channels they are heard on, the reply text and the channels the reply goes to, with a per-person cooldown.
- **Slap** and **Dolphins** - the IRC classics (`/slap`, `/dolphins`), also in the right-click menu on any name in the chat. **Dolphins** also puts a picture behind the channel list (on with the addon): a pod of dolphins, or your own picture - see [Themes](Themes-Sounds-and-Mentions#channel-list-picture).
- **Modern look** - flat, modern window chrome in the colours of your skin or theme.
- **BC traffic bot** - DriveBC, BC Ferries, BC Transit, TransLink, weather, earthquake and tsunami alerts. **Broadcasting to the mesh is OFF by default**: switch it on in the addon's settings (*Broadcast alerts to the mesh*, with a switch per alert type). With it off, the addon still keeps the map's *DriveBC incidents* and *Earthquakes* layers up to date. Needs `pip install requests gtfs-realtime-bindings`. If several stations in range broadcast, leave it off or untick what you don't need so identical messages don't pile onto the mesh.

Bots are **off until you switch them on**, wait a few seconds before answering (so the answer doesn't collide with repeaters still repeating the question) and never transmit on their own otherwise.

An addon runs Python code with full access to your PC - install only addons you trust. The catalog lists only reviewed ones.

Want to make one? See [Writing an Addon](Writing-an-Addon).
