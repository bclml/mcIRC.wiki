# Connecting Your Radio

mcIRC drives your node through `meshcore-cli`. Open **Options > Connect**:

| Connection | Use when |
|---|---|
| **USB** | Node plugged into the PC. *Scan for devices* lists the COM ports and picks the likely one. |
| **Bluetooth** | Companion BLE firmware. **Pair the node in Windows first** (Settings > Bluetooth & devices > Add device) with its PIN - see below. *Scan* lists nearby devices. |
| **WiFi / TCP** | Node on your network running MeshCore's **Wi-Fi companion firmware** - enter its address (port 5000). The [Firmware builder](MeshCore-Tools#firmware-builder) builds and flashes that firmware for you. |

mcIRC remembers the last port you used. **File > Connect** starts, **File > Disconnect** stops; pressing Connect again while it is trying cancels the attempt.

More radios at the same time (other frequencies, Wi-Fi, Bluetooth): **Options > More nodes** - see [Multiple Nodes](Multiple-Nodes).

## Staying connected (fast over every connection)
Between polls mcIRC keeps one connection to your node open (**Options > Node memory > Listen between polls**, on by default): messages arrive the moment the node has them, and the messages mcIRC sends - yours and the bots' - go out through that same connection in a fraction of a second. Over **Bluetooth**, where every new connection takes several seconds, everything else mcIRC and the addons ask the node (clock, statistics, contacts) goes through it too, so a bot answers about as fast as over USB or Wi-Fi: after its own wait (5 seconds by default, see [Addons](Addons)). If Windows refuses a Bluetooth connection now and then, mcIRC simply tries again.

## The Bluetooth PIN
MeshCore asks for a PIN before it accepts a Bluetooth connection. A node with a screen and no PIN set makes up a **new random PIN at every start** and shows it on its screen; a node without a screen uses **123456**. If Windows says *That PIN didn't work*, wake the node's screen (press its button) and use the number shown, or set a fixed PIN of your own from the node's settings, restart the node, remove it in Windows and pair again.

## Supported boards
Any board running MeshCore **Companion** firmware: Heltec V3/V4/T114, LilyGo T-Beam/T-Deck/T-Echo, RAK WisBlock, Seeed Xiao/Wio Tracker, Station G2, and others. Tested on a Heltec V3 and a Heltec V4.

## Your node's settings
**Options > Node: ...** pages (or **Tools > This node's settings...**) cover name, position, frequency / bandwidth / SF / CR, TX power, telemetry, advert policy, path hash mode and more, plus battery/airtime status, send advert, clock sync and reboot. The **Node:** list at the top of these pages picks which of your nodes they read and change.

If the radio doesn't answer, see [Troubleshooting](Troubleshooting).
