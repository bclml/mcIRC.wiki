# Themes, Sounds and Mentions

## @mentions
`@nickname` and `@[nick name]` are highlighted in messages. When it is **your node's name** the highlight is stronger. Old lines replayed from the logs get the same highlighting. Use `@[Name With Spaces]` when replying to someone whose name has spaces.

## Highlight words
**Options > Display > Highlight words**: comma-separated words that are underlined and highlighted whenever they appear.

## Themes
**Options > Display > Colour theme**: Classic mIRC, Night, Terminal, Ocean, Paper. Applied live.

<img src="https://raw.githubusercontent.com/bclml/mcIRC/master/docs/images/options-display.png" width="420" alt="Options > Display"> <img src="https://raw.githubusercontent.com/bclml/mcIRC/master/docs/images/theme-night.png" width="480" alt="The Night theme">

## Emoji
Emoji in messages - the forecast pictures, 🚨 alerts, faces - are shown as small pictures in the chat windows (mcIRC 2026.10.15-3), in Windows' emoji and symbol fonts at the chat's text size. They are **black and white**: Python's window toolkit (Tk 8.6) can't draw colour emoji; phones on the mesh still see them in colour. On an older Tk (before 8.6.10) they are left out, as before. What is sent and logged never changes.

<img src="images/emoji.png" width="760" alt="Emoji in a channel window">

## Channel list picture
The **Dolphins** addon puts a picture behind the channel list, with each channel name in a box so it stays readable. It is on as soon as the addon is on and shows a pod of dolphins drawn by mcIRC. To change it, double-click **Dolphins** in **Tools > Addons**:

- **Picture**: empty for the dolphins, or **Browse...** for your own (PNG, JPG, GIF or BMP)
- **Fit**: cover (fill and crop), stretch, or tile
- **Fade**: softens a busy picture towards the list's colour
- untick **Show a picture behind the channel list** to switch it off

It follows your colour theme and skin. It needs **Pillow** (a free picture library, normally installed with mcIRC); if it is missing, mcIRC says so in the Status window, offers once to download and install it, and the addon's settings have an **Install Pillow** button.

## Sounds
**Options > Sounds**: pick a sound for private messages, @mentions, highlight words and channel messages, with a Test button for each. Sounds only play when you are **not** looking at that window, with a short pause between sounds so a busy mesh doesn't beep non-stop. You can use a custom `.wav` file.

If your Windows sound scheme is "No Sounds", the Windows system sounds are silent - mcIRC plays a distinct beep instead.

<img src="https://raw.githubusercontent.com/bclml/mcIRC/master/docs/images/options-sounds.png" width="480" alt="options-sounds">

## Language

mcIRC comes with **language packs** for **French, Spanish, German and Portuguese** (mcIRC 2026.11.11-2). **Options > Display** has two choices:

- **Language of mcIRC's windows** - menus, buttons, settings, message boxes. New windows change at once; restart mcIRC for the main window.
- **Language bots answer in (over the mesh)** - the bots' fixed words (*Day / Night*, *light rain*, *wind*, *not reachable right now* ...). What comes from the internet - jokes, place names, alert texts - stays as it is, and what you type yourself is never translated. **English keeps a channel readable for everyone**, so think about who listens before changing it.

Both are English by default. Text a pack doesn't have yet stays English. The packs are `lang/<code>.json` (plain text, no code) and were translated with care but by machine help: corrections are welcome as a GitHub issue or pull request - and so are new languages (copy `lang/fr.json`, rename it to your language code, translate the right-hand sides).

