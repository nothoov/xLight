<p align="center"><img src="assets/xlight-logo.png" width="112" alt="xLight bulb with a cyan X filament"></p>

# xLight

Use the edges of your monitor as a soft light for video calls, recording, and streaming. Brighten the side facing your webcam, dim the bottom edge, or switch lighting automatically when you bring your calling or streaming app to the front.

**[Download xLight 0.5 for Windows](https://github.com/nothoov/xLight/releases/download/v0.5/xLight.exe)** · [Release notes](https://github.com/nothoov/xLight/releases/tag/v0.5) · [Changelog](CHANGELOG.md)

Run the portable executable on 64-bit Windows 10 version 2004 or later, or Windows 11. Open **Settings** from the toolbar’s **More** menu or the xLight icon in the notification area.

![xLight 0.5 Light page with an editable monitor preview and independent edge brightness](assets/settings.png)

## Set up your light

1. On **Light**, use the **Display** menu or the monitor buttons above the preview when available. Choose **All displays** to light every screen. Use **Screen edges** for a flush glow or **Inset frame** for a rounded border above the taskbar.
2. Set the master brightness and warmth. Click an edge in the preview to adjust its brightness. Use the **Top**, **Bottom**, **Left**, and **Right** buttons to turn individual sides on or off.
3. Drag either end of the highlighted segment to adjust length. Drag the middle to move a shorter segment. Width, length, position, and softness apply to all lit edges.

The glow lets clicks through and clears the area under your pointer. Hold **Ctrl+Shift+F10** to see the entire desktop without the glow. Release the shortcut to bring it back.

[Full inset frame](assets/settings-inset.png) · [Short lights on two edges](assets/settings-partial.png) · [Light theme](assets/settings-light.png)

## Floating toolbar

![Compact xLight toolbar with a drag grip, power, brightness, presets, and More](assets/toolbar.png)

Drag the grip to move the toolbar. Drop it near a screen edge to snap it into place. xLight remembers where you put it on each display. Use **Presets** to switch setups and **More** (⋯) for warmth, displays, boost, and Settings. **Preferences** lets you customize the controls or reset the position.

## Presets and backup

![Presets page showing saved lighting setups and backup controls](assets/presets.png)

Choose **Calls**, **Streaming**, or **Night** to get started. Select a preset and choose **Apply** to restore its lighting and display selection. Enter a name and select **Save** to keep your own setup. Reusing a name updates that preset.

Use **Export** to save your presets to a JSON file and **Import** to bring them back. xLight skips identical presets and gives conflicting copies a new name. Your library can hold up to 16 presets.

## Automation

![Automation page showing example rules for Microsoft Teams and OBS](assets/lighting-options.png)

| Page | What you can do |
| --- | --- |
| [Displays](assets/lighting-displays.png) | Give each monitor its own preset. Choose **All displays** on the Light page to use them together. |
| **Apps** | Pick a running app or type its executable name, choose a preset, and select **Save rule**. The rule takes priority while that app is in front. Switch away to restore your usual lighting. |
| [Shortcuts](assets/lighting-shortcuts.png) | Assign three global keyboard shortcuts to saved presets. |
| [Boost](assets/lighting-boost.png) | Raise brightness to full for 15 or 30 minutes while keeping the relative level of each edge. You can end a boost early. |

App and display presets scale with your master brightness. The status line shows what’s active. The Light page edits your shared setup.

## Preferences

![Preferences page showing Windows startup, capture, fullscreen, pointer, and toolbar options](assets/preferences.png)

- **Start quietly with Windows** starts xLight in the notification area with your saved light state. Open Settings to bring back your enabled toolbar.
- **Exclude from screen capture** hides the glow and toolbar in apps that support Windows capture exclusion.
- **Pause in fullscreen apps** pauses the light on the display covered by the active fullscreen app.
- **Cursor clearance** changes the size of the transparent spot around your pointer.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl+Shift+L` | Toggle the light |
| `Ctrl+Shift+↑` or `Ctrl+Shift+↓` | Raise or lower brightness |
| `Ctrl+Shift+F10` | Hold to hide the glow |
| `Ctrl+Shift+1`, `2`, or `3` | Apply an assigned preset |

## Updating

Choose **Check for updates** in Preferences. Exit xLight before replacing the executable. Your settings and presets carry over. If you move the executable to a different folder, enable **Start quietly with Windows** again from the new location.
