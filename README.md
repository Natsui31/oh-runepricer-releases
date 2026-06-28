# RunePricer

RunePricer is an OriathHub plugin for Path of Exile 2.

It displays estimated reward values for Runeshape and Expedition encounters directly in the overlay, helping compare rewards without modifying the game UI.

## Features

* Displays estimated Exalted Orb values on visible Runeshape reward rows.
* Highlights unavailable or unresolved prices with an optional missing-price marker.
* Supports price coloring to make high-value rewards easier to identify.
* Displays the estimated best Expedition encounter reward value on the large map and minimap.
* Displays optional world-space reward labels for Expedition encounters.
* Can hide overlay elements when the game is not focused.
* Provides adjustable font scale and positioning options.
* Includes optional troubleshooting/debug views.

## Automatic installation

1. Open OriathHub.
2. Go to `Plugins Marketplace`.
3. Paste the RunePricer repository URL:

```text
https://github.com/Natsui31/RunePricer
```

4. Click `Download`.
5. Wait while OriathHub downloads and installs the plugin.
6. Enable `RunePricer` from the plugin list.

## Manual Installation

1. Open the latest GitHub Release.
2. Download the RunePricer ZIP package.
3. Extract the archive into your OriathHub plugins directory.
4. Restart OriathHub.
5. Enable `RunePricer` from the plugin list.

## Requirements

* Windows x64.
* Path of Exile 2.
* A compatible OriathHub installation.

Check the release notes for compatibility information.

## Configuration

RunePricer can be configured from the OriathHub plugin settings.

Available options include:

* show or hide the overlay;
* show missing price markers;
* price color mode;
* panel overlay positioning;
* large map and minimap font scale;
* world-space overlay visibility;
* hiding the world overlay while the reward panel is visible;
* hiding the overlay when the game is not focused;
* troubleshooting/debug display.

## Known limitations

* Prices are estimates and depend on the pricing data available to OriathHub.
* Some rewards may not resolve to a known price and may display `-`.
* Compatibility can change after Path of Exile 2 or OriathHub updates.

## Attribution

RunePricer is based on the original RunecraftHelper plugin by yokkenUA.

Original repository: https://github.com/yokkenUA/RunecraftHelper

## Disclaimer

RunePricer is an overlay plugin. It does not automate gameplay or modify game files.

Using third-party tools with an online game may carry account risk under the game's Terms of Service. Use at your own discretion.
