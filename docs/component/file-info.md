# File Info

## Requirements
- `foobar2000` `2.25` or later. 32bit and 64bit are both supported.
- `Windows 10` or later.

[Download :material-download:](https://github.com/marc2k3/marc2k3.github.io/releases/latest/){ .md-button .md-button--primary }

## Overview
This is an embedded UI element for `Default UI` and `Columns UI`.

![file info](../images/file-info.png)

At first glance, it may look similar to the built in `Selection Properties` but the key differences are:

- it's single item only preferring now playing or the focused playlist item when stopped
- because it falls back on the focused playlist item, it always displays something so long as your playlist is not empty
- it displays all metadata regardless of `Preferences`
- all extra information from `Playback Statistics` and 3rd party components are displayed in their own sections
- multi-value tags are displayed one per line to make them readable
- you may right click the colum headers to turn alternate row shading on/off

!!! note
	This uses `foobar2000` `SDK` list controls which do not match how group headers look
	in `Columns UI` which was authored totally independently. There are always going to be
	visual differences on any components built in the same way.

## Changes

### 1.5
- Fix font related bugs.

### 1.4
- More bug fixes.

### 1.3
- Minor bug fixes.

### 1.2
- Improve colour handling when used with `Columns UI`.
- You can now right click the column headers to turn alternate row shading on or off.

### 1.1
- Fix bug where panel did not respond to tag updates when playback was stopped.

### 1.0
- Initial release.
