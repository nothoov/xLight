<p align="center"><img src="assets/xlight-logo.png" width="120" alt="xLight bulb with a metallic cyan X"></p>

# xLight

Turn the edges of your monitor into a soft light for video calls, recording, and streaming. Adjust the glow on each side, save your favorite setups, and switch between them from the keyboard or the Windows notification area.

**[Download xLight.exe](https://github.com/nothoov/xLight/releases/latest/download/xLight.exe)** · [Release notes](https://github.com/nothoov/xLight/releases/latest) · [Changelog](CHANGELOG.md)

Run the portable executable on 64-bit Windows 10 version 2004 or newer, or on Windows 11. Open **Settings** from the floating toolbar or the xLight icon in the notification area.

## Screenshots

![xLight Settings with a live monitor preview and the bottom edge brightness selected](assets/settings.png)

![Lighting options showing example app presets for Teams and OBS](assets/lighting-options.png)

[Per-display preset screenshot](assets/lighting-displays.png) · [Preset shortcut screenshot](assets/lighting-shortcuts.png)

![The floating xLight toolbar with a drag grip and quick controls](assets/toolbar.png)

## Shape the glow

| Setting | What it controls |
| --- | --- |
| **Edges** | Click a side of the preview or use **Top**, **Bottom**, **Left**, or **Right** to turn it on or off. |
| **Brightness** | Change the master brightness from 20% to 100%. |
| **Edge brightness** | Choose a side and dim it independently from 0% to 100% of the master level. |
| **Color temperature** | Shift from cool blue-white to warm amber. |
| **Glow width** | Set the width from 30 to 160 logical pixels. |
| **Glow length** | Light 20% to 100% of each selected edge. |
| **Position** and **Softness** | Move shorter segments along their edges and control how gradually the glow fades. |
| **Display** | Light one connected display or all displays. |
| **Edge fit** | Choose **Screen edges** for a flush glow or **Inset frame** for a rounded border above the taskbar. |

The glow lets clicks through. **Cursor clearance** sets the size of the clear spot under your pointer. Hold **Ctrl+Shift+F10** to hide the entire glow, then release it to bring the light back.

**Pause in fullscreen apps** hides the glow on the display occupied by a fullscreen app. **Exclude from screen capture** hides the glow and toolbar in apps that support Windows capture exclusion.

## Presets and lighting options

xLight includes **Calls**, **Streaming**, and **Night**. Choose a preset and select **Apply**, or choose it from **Lighting presets** in the notification-area menu. Applying a preset restores the display selection it was saved with. To save your own setup, type a name and select **Save**. Use the same name to update a preset.

Open **Lighting options** from Settings or the notification-area menu to manage these features.

- **Per-display presets** let each monitor use its own saved lighting. When **All displays** is selected, those assignments run side by side.
- **App presets** switch the glow while a matching desktop app is in the foreground. Enter the app’s executable name, such as `Zoom.exe`. The app preset takes priority while that app has focus. Your monitor or default lighting resumes when you switch away.
- **Preset shortcuts** assign saved setups to **Ctrl+Shift+1**, **2**, or **3**.
- **Brightness boost** raises the active glow to full brightness for 15 or 30 minutes while keeping each edge’s relative level. End it early from Lighting options or the notification-area menu.

When a monitor or app preset is active, its saved brightness scales with the master brightness. The Settings preview shows the default lighting you’re editing.

## Quick controls

Hover over a toolbar icon to see its action. Drag the dotted grip to move the toolbar. Use **Reset toolbar position** in Settings to put it back.

| Shortcut | Action |
| --- | --- |
| `Ctrl+Shift+L` | Toggle the light |
| `Ctrl+Shift+↑` | Increase brightness |
| `Ctrl+Shift+↓` | Decrease brightness |
| `Ctrl+Shift+F10` | Hold to hide the glow |
| `Ctrl+Shift+1`, `2`, or `3` | Apply an assigned preset |

## Updating

Exit xLight before replacing the executable. Your preferences carry over. Use **Check for updates** in Settings to open the latest release when an update is available.
