# Dock Indicator

A theme-colored line beside an app icon means it has an open window. Minimize every window and the line stays visible. Close the last one and it disappears. Click the icon to bring a window back.

Dock Indicator is based on Omarchy’s floating-workspace dock. It reads the existing dock position and pinned apps from Omarchy’s settings. The indicator follows the screen edge on all four sides.

Right-click the app grid icon and select **Window dots** to show a mark for each window. Filled dots are open windows and hollow dots are minimized windows. A plus sign means more windows than fit beside the icon. Turn the setting off to return to the single line.

Right-click an app icon to see its window titles. Select a title to focus that window or restore it from the dock. The workspace number is shown beside each title. A hollow circle marks a minimized window and its number shows where it was minimized. If Omarchy has no record of its previous workspace, the number is omitted. If several windows have the same title, each has its own row. Windows with an empty title use the app name. Scroll the list to reach additional windows.

## Installation

Requires Omarchy Quattro with the built-in dock, Hyprland and Omarchy Shell (Quickshell). Tested on Omarchy 4.5.0-3. All runtime dependencies ship with that installation.

```sh
omarchy plugin add https://github.com/OrzSabaku/omarchy-dock-indicator.git --enable
```

Enabling the plugin replaces the built-in dock. Switch to a floating workspace to see it.

## Removal

```sh
omarchy plugin remove sabaku.dock
omarchy plugin enable omarchy.dock
```

## License

MIT. Adapted from the [Omarchy dock](https://github.com/omacom/omarchy/tree/quattro/shell/plugins/dock). See [LICENSE](LICENSE).
