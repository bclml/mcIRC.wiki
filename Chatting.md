# Chatting

- **Window tree (left)** holds only **Status** and your **Channels**. Unread channels turn red.
- **Switchbar (top)** has a small square button for every private window - people, repeaters (blue) and room servers (purple). A button turns **red** when it has unread messages. Drag the grip to dock the bar at the top, bottom or either side, or let it float.
- **Nick list (right)** shows who has spoken in the channel. Double-click a name to open a private window.
- **Input line** - type text and Enter to send. A counter shows the message length limit; keep messages short, the mesh is a small shared radio channel.
- **Status window** shows connection events and command output.

## Right-click menus
- **Channels** (tree): mark as read, open log, clear, close...
- **Switchbar buttons**: node info, show on map, log in / status / reboot (repeaters), mark as read, open log, close. Middle-click a button to close it.
- **Names** in the nick list: private message, node info, copy name.
- **Names in the chat text** (who wrote a line, or an `@[mention]`): private message, reply (`@[name]`), node info, copy name, and **Fun** - the [fun actions](Addons#fun-actions) of the Dolphins addon (slap with a large trout, a pod of dolphins, ...).

A closed channel comes back automatically when someone speaks in it, or from **View > Channels list**.

## Logs
Every window is logged to its own text file in `logs/` (`#drivebc.txt`, `@Alice.txt`, ...), with session start/close lines like mIRC. After a restart the windows come back with their latest history (**Options > Display** sets how many lines).
