<div align="center">

<img src="resources/icon.png" width="96" alt="">

# ekZones

**Hold Shift, drag a window, drop it into a zone.**

macOS · free

**[Website](https://soft.eniz.eu/ekzones/)** · [Download](https://github.com/enizvk/ekzones/releases/latest) · [Video](https://youtu.be/uzQjZPqXcBc)

<img src="resources/zones.png" width="880" alt="Snapping windows into zones">

</div>

- Draw your own zones for each display and Space, or start from a preset
- Shift-drag to snap, or use keyboard shortcuts
- Send apps to their zone when they launch
- No account or ads. Accessibility access moves windows. The only keys watched are 1 to 9, while you drag.

See all features and demos on the [website](https://soft.eniz.eu/ekzones/).

## Install

Needs macOS 14 or later, Apple Silicon or Intel.

ekZones is not notarized by Apple, so macOS blocks it the first time. It could not check the app.

1. Download the `.dmg` from [Releases](https://github.com/enizvk/ekzones/releases/latest) and open it.
2. Double-click **Install ekzones.command**.
   - macOS says it was not opened. Click **Done**.
   - Open **System Settings > Privacy & Security**, scroll to **Security** and click **Open Anyway**. The button stays for about an hour.
   - Click **Open Anyway** again if asked, then enter your Mac password.
3. The installer copies ekZones to Applications and starts it.
4. Allow **Accessibility** in **System Settings > Privacy & Security**. Moving other apps' windows needs it.

On macOS 14, right-click **Install ekzones.command** and choose **Open** instead.

If it is still blocked, drag **ekzones** to **Applications**, run this once in Terminal, then open it:

```bash
xattr -dr com.apple.quarantine /Applications/ekzones.app
```

[Step-by-step help](https://soft.eniz.eu/install/#ekzones-mac)

## Feedback and license

Bug reports and ideas are welcome. This repository holds the releases and the update feed, not the source code. See [SECURITY.md](SECURITY.md) to report a security problem.

ekZones is free, but not open source. See the [license](LICENSE) and the [third-party notices](THIRD_PARTY_NOTICES.md).
