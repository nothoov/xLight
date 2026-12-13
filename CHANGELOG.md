# Changelog

## [0.5](https://github.com/nothoov/xLight/releases/tag/v0.5)

- **One Settings window** with Light, Presets, Automation, and Preferences. The status line shows which preset or app is controlling the glow and how much boost time remains.
- **Edit the preview directly.** Click a monitor edge to adjust its brightness. Drag the ends to change the length and the middle to shift shorter segments.
- **Smaller floating toolbar** with power, brightness, presets, and a More menu. Drag it near an edge to snap it into place. xLight remembers the position on each monitor.
- **Running-app picker** for automatic presets. You can also enter an executable name for an app that’s closed.
- **Smoother preset changes**, an option to start quietly with Windows, and JSON preset backup and restore.
- **New xLight logo** with a cyan X filament, plus updated light and dark layouts for different display scales.

## [0.4](https://github.com/nothoov/xLight/releases/tag/v0.4)

- Adjust the brightness of each edge while keeping one master brightness control.
- Give each monitor its own lighting preset, including when all displays are lit.
- Switch lighting automatically when a matching desktop app is in the foreground.
- Assign presets to **Ctrl+Shift+1**, **2**, and **3**.
- Boost the light for 15 or 30 minutes from **Lighting options** or the notification-area menu.
- Hold **Ctrl+Shift+F10** to reveal the desktop beneath the glow, then release to restore the light. The pointer still clears the glow beneath it during normal use.

## [0.3.1](https://github.com/nothoov/xLight/releases/tag/v0.3.1)

- Added **Edge fit** in Settings. **Screen edges** reaches the physical screen boundary, including all four corners when all edges are enabled at 100% length. **Inset frame** keeps the rounded glow above the taskbar.
- The monitor preview shows the selected fit, and xLight remembers it after restart. Both modes keep the glow click-through and clear it under the pointer.

## [0.3](https://github.com/nothoov/xLight/releases/tag/v0.3)

- Added independent edge selection in the monitor preview and positioning for shorter glow segments.
- Added named lighting presets for appearance and display settings, with quick switching from the notification-area menu.
- Added adjustable softness and three cursor clearance sizes. The spot under the pointer is fully transparent at each size.
- Added an option to pause the glow on the display occupied by a fullscreen app and restore it afterward.
- Redesigned the floating toolbar as a compact row of icons with tooltips and a drag grip. With all controls visible, it measures 292 px wide at 100% scaling.

## [0.2](https://github.com/nothoov/xLight/releases/tag/v0.2)

- Added **Glow width** and **Glow length**. Set the thickness from 30 to 160 logical pixels and light 20–100% of each edge. Shorter segments stay centered.
- Added width and length to the live monitor preview. Both preferences carry over when you restart xLight.
- Improved the clear spot that follows the pointer over the glow. It reacts faster, exposes the area underneath, and relights the previous spot as you move.

## [0.1](https://github.com/nothoov/xLight/releases/tag/v0.1)

- First public release for 64-bit Windows, with adjustable brightness and color temperature, support for one or all displays, hotkeys, and optional screen-capture exclusion.
- Added a movable toolbar and live monitor preview. The toolbar holds its opacity while you drag, and the pointer cutout pauses until you drop it.
