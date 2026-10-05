# Addons

mcIRC itself is chat. Everything else is an **addon**. A new setup installs and switches on **[MeshCore tools](MeshCore-Tools)**; everything else you choose. Open **Tools > Addons**:

- **Browse online catalog** - addons reviewed and *tested* by the maintainers. Pick one, press Install.
- **Install from file / folder** - an addon you downloaded or are developing.
- **Update** - installs newer versions of your addons from the catalog. **Help > Check for updates** does this too, together with mcIRC itself.
- Switch them on and off in the same window. **Double-click an addon** (or Settings...) to open its settings in their own window, including **Use on these nodes** when you connect [more than one node](Multiple-Nodes) (default: the main node).

## In the catalog
- **MeshCore tools** - node clock, channels, backup & restore, firmware check / update, **Wi-Fi firmware builder**, path tools, packet monitor, radio health, coverage map. See [MeshCore Tools](MeshCore-Tools).
- **Weather bot** - answers `wx <place>` (city, postal code, ZIP, node name or lat,lon), `gwx`, `aqi`, `sun`, `moon`, `solar`, `rain`, `aurora`, `satpass` and more, in the channels you choose (default `#weather`).
- **Fun bot** - `dice`, `roll`, `magic8`, `joke`, `dadjoke`, `hacker`, `catfact`, `wc` (World Cup), each on for the channels you choose.
- **Bot help** - answers `bothelp` with the bot commands that work in that channel; optional daily reminder.
- **Channel list** - answers `channel list` with the channels you keep in its list. People can add one with `channel list add #name` (checked names, at most 30; you see who added what in Status and can switch it off in its settings).
- **Auto reply** - keyword rules: choose the words, the channels they are heard on, the reply text and the channels the reply goes to, with a per-person cooldown.
- **Dolphins** - **fun actions** in the right-click menu on any name (**Fun**): slap with a large trout, a pod of dolphins, water balloon, anvil, penguins, a fresh battery and more - [your own list](Addons#fun-actions); `/dolphins`, `/slap`, `/fun`. Also a picture behind the channel list (on with the addon): a pod of dolphins, or your own picture - see [Themes](Themes-Sounds-and-Mentions#channel-list-picture). It replaces the retired **Slap** addon.
- **Modern look** - flat, modern window chrome in the colours of your skin or theme.
- **BC traffic bot** - DriveBC, BC Ferries, BC Transit, TransLink, weather, earthquake and tsunami alerts. **Broadcasting to the mesh is OFF by default**: switch it on in the addon's settings (*Broadcast alerts to the mesh*, with a switch per alert type). With it off, the addon still keeps the map's *DriveBC incidents* and *Earthquakes* layers up to date. Needs `pip install requests gtfs-realtime-bindings`. If several stations in range broadcast, leave it off or untick what you don't need so identical messages don't pile onto the mesh.

Bots are **off until you switch them on**, wait a few seconds before answering (so the answer doesn't collide with repeaters still repeating the question) and never transmit on their own otherwise.

## Fun actions
Right-click a name in the chat > **Fun** sends one line about that person to the window in front, for example
`slaps @[Bob] around a bit with a large trout 🐟` or `sends a pod of dolphins to rescue @[Bob] from a boring conversation 🐬`.
Out of the box: the trout slap, a pod of dolphins, dolphins that swim circles / rescue / do backflips / splash / carry them off to a
tropical island, a clue-by-four, a water balloon, an anvil, wild penguins, fixing their antenna and a fresh battery.

Change the list by double-clicking **Dolphins** in **Tools > Addons**: **Add**, **Edit**, **Remove**, **Up** / **Down**, or
**Defaults** to start over. In a message, `{nick}` is where the person's name goes; a counter checks it fits one mesh message.
From the input line: `/fun` lists them, `/fun <number or name> <nick>` sends one, `/slap <nick>` and `/dolphins [nick]` still work.
One per 10 seconds - the mesh is a small shared channel. Nothing is ever sent unless you click or type it.

The **Slap** addon is retired: its trout is one of the fun actions. If you still have it, it keeps working and mcIRC tells you once
that you can remove it.

An addon runs Python code with full access to your PC - install only addons you trust. The catalog lists only reviewed ones.

Want to make one? See [Writing an Addon](Writing-an-Addon).
