# Troubleshooting

**Stuck on "Connecting..." / "could not open port" / "Access is denied"**
Another program has the COM port - close other MeshCore apps, the console bot (`Run_Agent.bat`) and any second copy of mcIRC. Pressing Connect while it is connecting cancels the attempt. Re-run *Scan for devices* if the port number changed.

**"No response from meshcore node"**
The node is busy or the wrong firmware is on it. It must be **Companion** firmware (not Repeater/Room server). mcIRC retries automatically.

**A sender shows as a hex code like `@3ddcdf84`**
mcIRC only knows the key until it learns the name. It looks in its node memory and asks your radio; it renames the window by itself when found.

**Repeater command: "no reply within 8 seconds"**
Out of range, wrong or missing admin password (use `/login`), or the command has no reply.

**"Unknown contact" / "Unknown destination"**
Your radio forgot the repeater (350-contact limit). Update to 1.1.2 or newer - mcIRC re-adds it automatically.

**Strange boxes or a crash with emoji in replies**
Update to 1.1.2+ (UTF-8) and 1.1.3+ (colour codes stripped).

**Sound Test button is silent**
Your Windows sound scheme may be "No Sounds" - update to 1.1.4+ (beeps instead). The channel-message event is set to *None* by default. *Custom file* needs a .wav path.

**The map is a plain plot**
`pip install tkintermapview` for the street map.

**Still stuck?** Open a [Bug report](https://github.com/bclml/mcIRC/issues/new?template=bug_report.yml) with your version (Help > About) and the relevant Status window lines - remove anything private first.
