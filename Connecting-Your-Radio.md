# Connecting Your Radio

mcIRC drives your node through `meshcore-cli`. Open **Options > Connect**:

| Connection | Use when |
|---|---|
| **USB** | Node plugged into the PC. *Scan for devices* lists the COM ports and picks the likely one. |
| **Bluetooth** | Companion BLE firmware. *Scan* lists nearby devices. |
| **WiFi / TCP** | Node on your network - enter its address. |

mcIRC remembers the last port you used. **File > Connect** starts, **File > Disconnect** stops; pressing Connect again while it is trying cancels the attempt.

## Supported boards
Any board running MeshCore **Companion** firmware: Heltec V3/V4/T114, LilyGo T-Beam/T-Deck/T-Echo, RAK WisBlock, Seeed Xiao/Wio Tracker, Station G2, and others. Tested on a Heltec V3.

## Your node's settings
**Options > Node: ...** pages (or **Tools > This node's settings...**) cover name, position, frequency / bandwidth / SF / CR, TX power, telemetry, advert policy, path hash mode and more, plus battery/airtime status, send advert, clock sync and reboot.

If the radio doesn't answer, see [Troubleshooting](Troubleshooting).
