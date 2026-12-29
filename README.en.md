[한국어](README.md) | **English**

# Hit Mask HDAs — Hit Up · Hit Radial

## Overview

Two HDAs that generate grayscale masks for hit effects in Houdini Copernicus. **Change the Master Seed and you get a new texture shape right away.** Results are saved as 1024×1024 TGA or PNG.

- **Hit Up**: a fan-shaped hit that bursts upward
- **Hit Radial**: a hit that bursts outward from the center in every direction

<img src="docs/images/en/hit-mask-demo.gif" alt="Hit Radial shapes changing with the Master Seed" width="760">

## Examples

These images only change the Master Seed from 1 to 40. Nothing else was touched. The number in the top left is the seed, and seeds go up to 1000.

### Hit Up

![Hit Up, seeds 1-40](docs/images/hit_up_seed_1-40.png)

### Hit Radial

![Hit Radial, seeds 1-40](docs/images/hit_radial_seed_1-40.png)

## Download and install

**English UI**

- Hit Up (Upward Burst) · [Hit\_Up\_v001\_EN.hda](otls/en/Hit_Up_v001_EN.hda)
- Hit Radial (Radial Burst) · [Hit\_Radial\_v001\_EN.hda](otls/en/Hit_Radial_v001_EN.hda)

Put the files in the `otls` folder of your Houdini user preferences and restart Houdini. In a COP network, press Tab and search for `hit`.
Example: `C:\Users\<username>\Documents\houdini22.0\otls`

> Install either the English or the Korean version, not both. They share the same node types, so scenes made with one open in the other.

Made and tested in Houdini 22.0.368.

## How to use

1. In a Copernicus network, press Tab, search for `hit` and create the node.
2. Drag **Master Seed** until you find a shape you like. The values for that shape are filled into the parameters below.
3. Refine it tab by tab, **1) Outline → 2) Erosion → 3) Effects**, then save from the **Export** tab.

> Changing the Master Seed again overwrites any values you edited by hand, so pick a seed first and refine afterwards. Seed 0 is the default shape.

All captures below use Master Seed 42.

### Hit Up

**1) Outline**

Sets the overall fan shape with the corner count, corner heights and base tilt. Set View to `1) Outline` to see the guides while you adjust.

<img src="docs/images/en/use_up_1_outline.png" alt="Hit Up Outline tab" width="760">

**2) Erosion**

Cuts into the outline to form the top spikes. Changing the seed on this tab changes the spikes and keeps the outline. Turn on `Bottom Erosion` to cut into the base as well.

<img src="docs/images/en/use_up_2_erode.png" alt="Hit Up Erosion tab" width="760">

**3) Effects**

**Inner Gradient** controls brightness with a ramp. `Shape` switches between Fan and Vertical.

**Zoom Blur** blurs outward from the center. `Strength` sets how far it spreads, `Softness` how soft it is, and `Blur Margin` adds room so the blur is not cut off. Both effects are off by default. Turn them on with their checkboxes, separately or together.

<img src="docs/images/en/use_up_3_effect.png" alt="Hit Up Effects tab" width="760">

### Hit Radial

**1) Outline**

Sets the overall shape spreading from the center with the corner count and rotation. Set View to `1) Outline` to see the guides while you adjust.

<img src="docs/images/en/use_radial_1_outline.png" alt="Hit Radial Outline tab" width="760">

**2) Erosion**

Cuts into the outline to form the spikes. Changing the seed on this tab changes the spikes and keeps the outline. Turn on `Small Spikes` to add smaller ones.

<img src="docs/images/en/use_radial_2_erode.png" alt="Hit Radial Erosion tab" width="760">

**3) Effects**

**Inner Gradient** controls the brightness inside the shape with a ramp. **Zoom Blur** works the same way as in Hit Up.

<img src="docs/images/en/use_radial_3_effect.png" alt="Hit Radial Effects tab" width="760">

### Export

Check the file format (TGA / PNG) and path, then press `Save`. The default path is `D:/Houdini_Export`, so change it if you don't have a D drive. The default file name includes the seed number (for example `Hit_Up_s0042.tga`). Any effects you turned on are saved too.

<img src="docs/images/en/use_export.png" alt="Export tab" width="560">

|  | Final Mask | 1) Outline | 2) Erosion (with Guides) |
| --- | --- | --- | --- |
| **View menu** | <img src="docs/images/en/view_up_1_final.png" alt="Final mask" width="220"> | <img src="docs/images/en/view_up_2_outline.png" alt="Outline" width="220"> | <img src="docs/images/en/view_up_3_erode.png" alt="Erosion guides" width="220"> |
