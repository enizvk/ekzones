<div align="center">

<img src="resources/icon.png" width="96" alt="">

# ekzones

**Hold Shift, drag a window, drop it into a zone.**

macOS · free

<br>

[Download the latest version](https://github.com/enizvk/ekzones/releases/latest) · [Watch the demo](https://youtu.be/uzQjZPqXcBc)

<br>

<img src="resources/zones.png" width="880" alt="Snapping windows into zones">

</div>

## Features

**Zones**
- Draw your own layout for each monitor in the visual editor
- Presets such as halves, thirds, quarters, 60/40 and main plus side stack
- A different layout on every Space, per display, kept across reboots
- Turn zones on or off for each display

**Snapping**
- Shift-drag to snap, or pick another modifier
- Hold <kbd>Option</kbd> to fill several zones at once
- Press 1 to 9 while dragging to pick a zone by number
- Drag a window out of its zone to get its old size back

**Keyboard**
- Global shortcuts for any zone or preset
- Move the focused window to the next or previous zone, or swap it with its neighbour

**Control**
- Send an app's first window into a zone when it launches
- Auto-arrange open windows with a preset
- Export and import your setup as a `.ekzones` file
- Light, dark or system theme, start at login, optional menu bar icon
- Signed updates through [Sparkle](https://sparkle-project.org)

<div align="center">
<img src="resources/screen1.png" width="48%" alt="Presets editor and menu bar menu">
<img src="resources/screen2.png" width="48%" alt="Built-in presets in the menu bar menu">
</div>

## Privacy

- No account, ads or paid tiers.
- Accessibility access is used to move and resize windows and to see your Shift-drag. ekzones does not read your screen.
- The only keys it watches are 1 to 9, while you drag a window.

See [SECURITY.md](SECURITY.md) to report a problem.

## Install

1. Download the `.dmg` from [Releases](https://github.com/enizvk/ekzones/releases/latest).
2. Drag **ekzones** to **Applications**.
3. The app is not notarized by Apple, so clear the quarantine flag once:

   ```bash
   xattr -dr com.apple.quarantine /Applications/ekzones.app
   ```

4. Open ekzones and enable it under **System Settings**, **Privacy & Security**, **Accessibility**.

- **macOS 14 or later.** Apple Silicon or Intel.
- Your layouts live in `~/Library/Application Support/ekzones/`. Updates keep them.

## Feedback

Bug reports and ideas are welcome. This repository holds the releases and the update feed, not the source code.

Planned: remembering which apps sit in which zones, better auto-arrange and support for new macOS versions.

## Support

If ekzones is useful to you, you can [sponsor its development](https://github.com/sponsors/enizvk).

## License

[Apache-2.0](LICENSE). Free to download and use.

Copyright (c) 2026 Eniz Karadzha.
