# Getting Started

## What you need
- Windows 10 or 11 and Python 3
- A LoRa node running **MeshCore Companion firmware** (USB, Bluetooth or WiFi/TCP). Repeater and Room-server firmware cannot chat - flash the Companion build.
- `pip install meshcore-cli pyserial` (optional: `pip install tkintermapview` for the street map)

## Install
1. Download the latest release from https://github.com/bclml/mcIRC/releases (or clone the repo) into its own folder.
2. `pip install meshcore-cli pyserial tkintermapview`
3. Double-click **`Run_GUI.bat`**.

## Try it without a radio
```
python mcIRC.py --demo
```
Demo mode uses made-up nodes and messages and never transmits.

## Connect your node
1. **Options > Connect > Scan for devices...**, pick your node, OK.
2. **File > Connect**.

Only **one program can use the radio at a time**: close other MeshCore apps and the console bot (`Run_Agent.bat`) first. mcIRC itself only runs one copy.

Next: [Chatting](Chatting).
