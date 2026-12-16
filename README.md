# Brisa macOS File Explorer

**macOS-style window look and controls for Windows 11 File Explorer.**

Brisa is an experimental Windhawk mod that brings a Finder-inspired browsing experience to the native Windows 11 File Explorer. It is not a separate file manager.

**Main source:** 1.1.0.3 (beta 3) · **Platform:** Windows 11 x64, modern File Explorer · **License:** GPL-3.0-only

> **Review candidate:** 1.1.0.4 (beta 4) is available on the [submission branch](https://github.com/alex-alp-plugins/brisa-macos-file-explorer/tree/brisa-windhawk-submission) and in [Windhawk PR #8808](https://github.com/ramensoftware/windhawk-mods/pull/8808). See the [review response and verification status](docs/beta-4-review.md). The candidate has passed source-level and portable tests; it still needs Windows/Windhawk compilation and runtime verification. The main source remains beta 3 as a fallback.

## Screenshot

![Brisa Columns view in dark mode](assets/brisa-columns-dark.webp)

## Features

- macOS-inspired traffic-light window controls, neutral tabs, rounded address and search fields, and classic blue folder icons.
- Direct buttons for Icons, List with details, Columns, and Gallery, plus the layout menu.
- Finder-style column navigation and file previews on supported local fixed drives.
- Multiple selection with Ctrl+click, Shift+click, Ctrl+A and marquee selection in the active column.
- Drag selected items to folders, other columns or compatible applications.
- Resizable columns; double-click a divider to fit the displayed names.
- Clickable bottom path bar and a Gallery view with a large preview.
- System, light and dark appearance options.

## Install the experimental source build

1. Install [Windhawk](https://windhawk.net/).
2. Disable Windows 11 File Explorer Styler and other Explorer XAML styling mods to avoid conflicts.
3. In Windhawk, choose **Create a new mod** and replace the editor contents with [Brisa's complete source](https://raw.githubusercontent.com/alex-alp-plugins/brisa-macos-file-explorer/main/mods/brisa-folders.wh.cpp).
4. Compile and enable the mod. Save your work, reopen Explorer, and if necessary restart Windows Explorer through Task Manager.

Brisa is not yet approved for the official Windhawk catalog. This repository distributes the experimental source; no compiled binary is provided here.

## Usage and limitations

Use the view buttons near the traffic lights to switch layouts. In Columns, click a folder to reveal the next column or a file to preview it. Drag a divider to resize a column, or double-click it to fit its names. The native command bar still operates on the underlying Explorer folder, not Brisa's custom selection.

Columns and Gallery currently support local fixed-drive folders. Some custom icons, overlays, cloud items and cached views may retain native artwork. The floating traffic-light strip may overlap tabs on some configurations; it can be disabled. The red button closes the entire Explorer window. Hiding the native caption buttons may disable Alt+Space and the native maximize hover menu.

Disable Brisa and reopen Explorer to undo the changes. For troubleshooting, enable Windhawk logging and look for `Brisa:` entries. This is an experimental beta, not a certified release.

## Credits and license

Brisa theme and integration by **Alex Lopez Perez** ([@alex-alp-plugins](https://github.com/alex-alp-plugins)).

Derived from [Windows 11 File Explorer Styler](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/windows-11-file-explorer-styler.wh.cpp) 1.7.2 by [m417z](https://github.com/m417z) and contributors. Brisa replaces the theme catalog, integrates Finder-inspired controls and browsing layouts, adds diagnostics, and removes the upstream statistics timer. The styling engine and its attribution are retained.

The Brisa mod is licensed under **GNU GPL v3 only**. The full license is included at the end of [the source file](mods/brisa-folders.wh.cpp). The upstream repository's other mods retain their respective licenses. Brisa is an independent community project and is not affiliated with Apple or Microsoft.

## Official Windhawk submission

The [brisa-windhawk-submission branch](https://github.com/alex-alp-plugins/brisa-macos-file-explorer/tree/brisa-windhawk-submission) contains the source-only Brisa commit, separate from this project README. See the [upstream contribution instructions](https://github.com/ramensoftware/windhawk-mods#submitting-a-new-mod).
