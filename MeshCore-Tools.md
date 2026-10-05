# MeshCore Tools

The **MeshCore tools** addon is installed and switched on in a new setup (older setups: **Tools > Addons > Browse online catalog**). Its tools are in the **Addons** menu. Nothing goes out over the mesh unless you press a button that says so (discover / trace a path).

Most tools have a **Node:** list at the top: the main node, or any connected node from [Options > More nodes](Multiple-Nodes).

| Tool | What it does |
|---|---|
| **Node clock...** | Compares the node's clock with the PC's and sets it. Optionally set automatically when mcIRC connects and it is more than a minute off. |
| **Channels...** | The node's channels: add, rename, change key, remove, copy key. The same channel twice is shown in red. |
| **Backup and restore...** | Settings, channels (with keys) and contacts to a file in `backup/node`; optionally the private key (the node's identity - keep that file private). Restore all or part. |
| **Firmware...** | Installed version vs every MeshCore companion release (**newest preselected** in the Version list). Updates ESP32 boards on a USB bridge chip (Heltec V3, LilyGo T3-S3, ...) - application only, so settings, contacts and identity stay; a backup is made first. Needs `pip install esptool`. Other boards get the download link. |
| **Wi-Fi firmware...** | Builds and flashes MeshCore's Wi-Fi companion firmware - [see below](#wi-fi-firmware). |
| **Path tools...** | Show / discover / reset a contact's path, trace a route, repeater status and neighbours. |
| **Packet monitor...** | Live list of packets the main radio hears (type, route, SNR, RSSI - never content). |
| **Radio health...** | Graphs of battery, airtime, noise floor and errors (also saved to `logs/radio_health.csv`). |
| **Coverage...** | Repeaters heard directly, by signal strength, also as map layers. |

## Wi-Fi firmware
MeshCore publishes no ready-made Wi-Fi files: the Wi-Fi name and password are compiled into the firmware. This tool does it for you.

1. Install **PlatformIO** once: `pip install platformio` (or the VS Code PlatformIO extension).
2. Plug the board in by USB and open **Addons > MeshCore tools: Wi-Fi firmware...**
3. Choose the **firmware version** (newest preselected), the **board** (e.g. `Heltec_v3_companion_radio_wifi`, `heltec_v4_companion_radio_wifi`) and its **USB port**.
4. Type your **Wi-Fi name and password** - a **2.4 GHz** network (ESP32 boards can't use 5 GHz). A guest Wi-Fi is usually kept apart from your PC, so mcIRC could not reach the board there.
5. Optionally the **radio** (MHz / BW / SF / CR) and a **label** for mcIRC. **Erase the board first** is recommended when it runs other firmware (its settings are reset).
6. **Build and flash.** The first build downloads PlatformIO's ESP32 tools and takes 10-15 minutes; later builds are faster.

Afterwards the tool finds the board on your network by its hardware address (the firmware doesn't print its IP; joining the Wi-Fi can take a couple of minutes), sets the radio if you filled it in, and **Add to More nodes** adds it. Give it a fixed address in your router (a DHCP reservation) so it keeps it. MeshCore's Wi-Fi firmware listens on **TCP port 5000** and takes one connection at a time.

**Boards with the chip's own USB port (Heltec V4 and other ESP32-S3 boards):** the flasher can't switch them to flash mode by itself. **Hold PRG (BOOT), tap RST, let go of PRG** - the board shows up on a new USB port; choose it and press Build and flash again. If it doesn't restart after flashing, **tap RST**. The tool tells you when.

**Your password** is only written into the build's settings file for the build and put back right after; mcIRC never saves it. It does end up inside the firmware itself - that is how MeshCore's Wi-Fi firmware works.

Boards without a screen (e.g. a headless Heltec V4) work with the normal build: the firmware runs without a display when none answers.

## CLI rescue console
**Tools > CLI rescue console...** opens MeshCore's rescue console on a USB board (reset + hold the button): list and remove files, set the BLE pin, `rebuild`, `erase`, `reboot`. A node that lands in rescue mode by mistake is rebooted out of it automatically.
