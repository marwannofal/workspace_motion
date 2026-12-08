# Workspace Motion

Workspace Motion is an animated workspace switcher for the GNOME Shell top bar. Put it beside the clock, at either edge, or in the center and move the clock to a different spot.

## Demo

[![Warp animates across four GNOME workspaces](./workspace-motion-demo.gif)](./workspace-motion-demo.mp4)

[Watch the original MP4](./workspace-motion-demo.mp4)

## Animations

| Effect | What happens when you switch workspaces |
| --- | --- |
| **Tide** | A turquoise wave trails droplets and lands in a ripple. |
| **Warp** | A violet comet arcs across the bar and opens a rotating orbit. |
| **Spark** | An amber bolt connects the workspaces and scatters sparks on arrival. |
| **Pixel Forge** | Blue tiles scatter and reassemble at the selected workspace. |

## Install

The extension targets GNOME Shell **46, 47, 48, 49, and 50**. Check your version with `gnome-shell --version`.

Run this command from the directory containing `workspace-motion-gnome-shell.zip`.

```bash
gnome-extensions install workspace-motion-gnome-shell.zip
```

Log out and back in, then enable the extension and open its preferences.

```bash
gnome-extensions enable workspace-motion
gnome-extensions prefs workspace-motion
```

To update an existing installation, run `gnome-extensions install --force workspace-motion-gnome-shell.zip` and log out and back in.

## Use Workspace Motion

- **Click** a marker to switch to that workspace.
- **Scroll** over the indicator to move between workspaces when scroll switching is enabled.
- **Right-click** the indicator to open preferences.

The indicator also follows workspace switches made with GNOME keyboard shortcuts, gestures, or the overview. It follows GNOME’s workspace count and keeps the active workspace visible when the number of displayed markers is capped.

### Arrange the top bar

Open **Appearance → Top bar**. Set **Indicator placement** and **Clock placement** independently.

| Layout | Indicator placement | Clock placement |
| --- | --- | --- |
| Centered clock with the indicator beside it | Immediately left or right of the clock | Default |
| Indicator at the far left | Far left corner | Default |
| Indicator at the far right with the clock on the left | Far right corner | Left section |
| Indicator in the center with the clock on the right | Center (take the clock’s spot) | Default |
| Indicator in the center with the clock at the far left | Center (take the clock’s spot) | Far left corner |

When the indicator is in **Left section** or **Right section**, adjust **Indicator order within a section** to move it among nearby items. The value `0` puts it nearest the center. Disabling the extension restores the previous clock position if Workspace Motion moved it.

### Customize the appearance and motion

Under **Appearance**, choose the effect and the shapes of the active and inactive markers. Adjust marker size, workspace spacing, the maximum number of visible workspaces, and whether to show numbers. To override an effect’s color, enter a six-digit hex value such as `#7BF5DA` and apply it. Clear the field to restore the effect’s default color.

**Animation preview** has four sample workspaces and controls to replay a switch or cycle through them.

Under **Motion & controls**, adjust the animation speed, choose **30 or 60 FPS**, enable animation while idle, and configure scroll switching and wraparound. Workspace Motion respects GNOME’s system animation setting.

## Hide GNOME’s built-in workspace dots

To show only the Workspace Motion indicator, open **Visibility** in Just Perfection and turn off **Activities Button**. Press **Super** whenever you want to open the Activities overview. [Just Perfection on GNOME Extensions](https://extensions.gnome.org/extension/3843/just-perfection/)

## Troubleshooting

- **Extension unavailable after installing.** Check the GNOME Shell version and log out and back in to refresh the extension list.
- **Markers switch without animation.** Check whether system animations are enabled in GNOME.
- **Two Workspace Motion entries appear.** Disable the earlier build in the Extensions app and enable the one with the ID `workspace-motion`.

Use this command to check the extension’s status.

```bash
gnome-extensions info workspace-motion
```

## Build from source

Run these commands from the source directory to compile the GSettings schema and package the extension.

```bash
glib-compile-schemas --strict schemas
zip -X workspace-motion-gnome-shell.zip \
    metadata.json extension.js prefs.js config.js renderer.js panelPlacement.js \
    stylesheet.css README.md schemas/*.gschema.xml schemas/gschemas.compiled
```
