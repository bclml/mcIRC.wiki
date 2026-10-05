# Connecting Your Radio

mcIRC drives your node through `meshcore-cli`. Open **Options > Connect**:

| Connection | Use when |
|---|---|
| **USB** | Node plugged into the PC. *Scan for devices* lists the COM ports and picks the likely one. |
| **Bluetooth** | Companion BLE firmware. *Scan* lists nearby devices. |
| **WiFi / TCP** | Node on your network running MeshCore's **Wi-Fi companion firmware** - enter its address (port 5000). The [Wi-Fi firmware tool](MeshCore-Tools#wi-fi-firmware) builds and flashes that firmware for you. |

mcIRC remembers the last port you used. **File > Connect** starts, **File > Disconnect** stops; pressing Connect again while it is trying cancels the attempt.

More radios at the same time (other frequencies, Wi-Fi, Bluetooth): **Options > More nodes** - see [Multiple Nodes](Multiple-Nodes).

## Supported boards
Any board running MeshCore **Companion** firmware: Heltec V3/V4/T114, LilyGo T-Beam/T-Deck/T-Echo, RAK WisBlock, Seeed Xiao/Wio Tracker, Station G2, and others. Tested on a Heltec V3 and a Heltec V4.

## Your node's settings
**Options > Node: ...** pages (or **Tools > This node's settings...**) cover name, position, frequency / bandwidth / SF / CR, TX power, telemetry, advert policy, path hash mode and more, plus battery/airtime status, send advert, clock sync and reboot. The **Node:** list at the top of these pages picks which of your nodes they read and change.

If the radio doesn't answer, see [Troubleshooting](Troubleshooting).
