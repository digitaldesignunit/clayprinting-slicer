# Grasshopper Development

## Custom curve direction

With `INJECT_CUSTOM_CURVES` enabled, `KEEP_CUSTOM_DIRECTION` preserves the
direction of each curve by default. Turn it off to match the first curve
as in earlier versions. Slices generated from geometry always use the
existing direction matching. Seam adjustment remains independent.

### Regression check for [#23](https://github.com/digitaldesignunit/clayprinting-slicer/issues/23)

1. Connect two parallel lines on successive layers to `CUSTOM_CURVES_INPUT`,
   one branch per layer. Draw the lower line left to right and the upper line
   right to left. Enable `INJECT_CUSTOM_CURVES` and `BYPASS_SEAM_ADJUSTMENT`.
2. Inspect `SLICE_CURVES` immediately after the seam filter with `End Points`.
   The lines should still run in opposite directions. Turn off
   `KEEP_CUSTOM_DIRECTION` and both should run left to right. The branch paths
   and item order should stay the same.
3. Repeat with two closed polylines of opposite winding. Check the direction
   along each curve, since reversing a closed curve can leave its start point
   unchanged. With `KEEP_CUSTOM_DIRECTION` on, re-enable seam adjustment and
   change `ADJUST_SEAM`. The start points can move without changing winding.
4. Disable `INJECT_CUSTOM_CURVES` and switch `KEEP_CUSTOM_DIRECTION` on and off.
   The generated slices should be identical in both cases.

## Copy-Paste Info for Grasshopper Development

### Python Virtual Environment

```
#! python3
# venv: DDU_SLICER
# potpourri3d
# numpy==1.26.4
# scipy==1.13.0
# scikit-learn==1.4.2
```

### Author & Version

```
Author: Max Benjamin Eschenbach
License: MIT License
Version: 250314
```

### Component Params (Python)
```
# GHENV COMPONENT SETTINGS
ghenv.Component.Name = "GenerateGCODE"
ghenv.Component.NickName = "GenerateGCODE"
ghenv.Component.Category = "DDUClayPrintingSlicer"
ghenv.Component.SubCategory = "7 GCODE"
```

### Component Params (C#)
```
// GHENV COMPONENT SETTINGS
this.Component.Name = "";
this.Component.NickName = "";
this.Component.Category = "DDUClayPrintingSlicer";

this.Component.SubCategory = "1 Slicing";
this.Component.SubCategory = "2 Slice Processing";;
this.Component.SubCategory = "3 Infill";

this.Component.SubCategory = "6 Analysis";
this.Component.SubCategory = "7 GCODE";
this.Component.SubCategory = "8 Visualisation";
this.Component.SubCategory = "9 Utilities";
```