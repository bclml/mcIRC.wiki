# MeshCore Tools

The **MeshCore tools** addon is installed and switched on in a new setup (older setups: **Tools > Addons > Browse online catalog**). Its tools are in the **Addons** menu. Nothing goes out over the mesh unless you press a button that says so (discover / trace a path).

Most tools have a **Node:** list at the top: the main node, or any connected node from [Options > More nodes](Multiple-Nodes).

| Tool | What it does |
|---|---|
| **Node clock...** | Compares the node's clock with the PC's and sets it. Optionally set automatically when mcIRC connects and it is more than a minute off. |
| **Channels...** | The node's channels: add, rename, change key, remove, copy key. The same channel twice is shown in red. |
| **Backup and restore...** | Settings, channels (with keys) and contacts to a file in `backup/node`; optionally the private key (the node's identity - keep that file private). Restore all or part. |
| **Firmware...** | Installed version vs every MeshCore companion release (**newest preselected** in the Version list). Updates ESP32 boards on a USB bridge chip (Heltec V3, LilyGo T3-S3, ...) - application only, so settings, contacts and identity stay; a backup is made first. Needs `pip install esptool`. Other boards get the download link. |
| **Firmware builder...** | Builds and flashes a companion with any mix of USB, Bluetooth and Wi-Fi, or a repeater, room server or sensor - [see below](#firmware-builder). |
| **Path tools...** | Show / discover / reset a contact's path, trace a route, repeater status and neighbours. |
| **Packet monitor...** | Live list of packets the main radio hears (type, route, SNR, RSSI - never content). |
| **Radio health...** | Graphs of battery, airtime, noise floor and errors (also saved to `logs/radio_health.csv`). |
| **Coverage...** | Repeaters heard directly, by signal strength, also as map layers. |

## Firmware builder
Builds MeshCore from source with PlatformIO and flashes it - for the setups MeshCore publishes no ready-made files for (Wi-Fi, or more than one connection).

1. Install **PlatformIO** once: `pip install platformio` (or the VS Code PlatformIO extension).
2. Plug the board in by USB and open **Addons > MeshCore tools > Firmware builder...**
3. Choose the **firmware version** (newest preselected) and the **board** (e.g. `Heltec_v3`, `heltec_v4`).
4. Choose the **type**: **Companion** (for chatting - mcIRC, the phone apps), **Repeater**, **Room server** or **Sensor** - whatever the board has a build for.
5. For a companion, tick its **connections**: **USB**, **Bluetooth** and/or **Wi-Fi** - one, two or all three. All ticked connections stay waiting; the node talks over **one at a time**, whichever connects first. A board without Wi-Fi only offers USB and Bluetooth.
6. With Wi-Fi ticked, type your **Wi-Fi name and password** - a **2.4 GHz** network (ESP32 boards can't use 5 GHz). A guest Wi-Fi is usually kept apart from your PC, so mcIRC could not reach the board there.
7. Choose the **USB port**, optionally the **radio** (MHz / BW / SF / CR) and a **label** for mcIRC. **Erase the board first** is recommended when it runs other firmware (its settings are reset).
8. **Build and flash.** The first build downloads PlatformIO's tools and takes 10-15 minutes; later builds are faster.

Afterwards a Wi-Fi companion is found on your network by its hardware address (the firmware doesn't print its IP; joining the Wi-Fi can take a couple of minutes), a USB one on its new port; the radio is set if you filled it in, and **Add to More nodes** adds it. Give a Wi-Fi node a fixed address in your router (a DHCP reservation) so it keeps it. MeshCore's Wi-Fi firmware listens on **TCP port 5000** and takes one connection at a time.

**Repeater, room server, sensor:** after flashing, set the name, admin password and radio over USB - open config.meshcore.dev in Chrome or Edge with the board plugged in, or use MeshCore's command line (`set name ...`, `set password ...`, `set radio ...`, `reboot`). The tool reminds you.

**Boards with the chip's own USB port (Heltec V4 and other ESP32-S3 boards):** the flasher can't switch them to flash mode by itself. **Hold PRG (BOOT), tap RST, let go of PRG** - the board shows up on a new USB port; choose it and press Build and flash again. If it doesn't restart after flashing, **tap RST**. The tool tells you when.

**Your password** is only written into the build's settings file for the build and put back right after; mcIRC never saves it. It does end up inside the firmware itself - that is how MeshCore's Wi-Fi firmware works.

Boards without a screen (e.g. a headless Heltec V4) work with the normal build: the firmware runs without a display when none answers.

## CLI rescue console
**Tools > CLI rescue console...** opens MeshCore's rescue console on a USB board (reset + hold the button): list and remove files, set the BLE pin, `rebuild`, `erase`, `reboot`. A node that lands in rescue mode by mistake is rebooted out of it automatically.
