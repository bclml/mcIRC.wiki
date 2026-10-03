# Map and Node Memory

A node only holds about **350 contacts**. mcIRC reads the radio's contact list every few minutes into `nodes.db`, so the map and node list show more than the radio can, and forgets nodes not seen for **N days** (default 10, optionally also removing them from the radio). Set it in **Options > Node memory**.

## Map (View > Map...)
- Toggle repeaters / companions / room servers / sensors
- Show nodes remembered but no longer on the radio
- "Seen within N days" filter, show names, show your own node
- Extra layers added by addons (for example incidents, earthquakes)
- Real OpenStreetMap tiles need `pip install tkintermapview`; otherwise a plain plot is shown
- "Show on map" in a node's right-click menu centres the map on it
