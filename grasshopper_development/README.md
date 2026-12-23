# Grasshopper Development

## Custom curve direction

Under **Custom Curve Injection**, turn on `INJECT_CUSTOM_CURVES` and
`KEEP_CUSTOM_DIRECTION` to preserve the direction of each input curve.
The second toggle is off by default, so curves still match the first
curve until you opt in. Both controls are also on the Remote Control Panel.

Preserving direction takes priority over `SPIRALIZE_CONTOURS`. The slicer
keeps the layers separate because joining opposite directions can fold
a spiral back on itself. Turn off `KEEP_CUSTOM_DIRECTION` to use the
selected spiral setting again. This has no effect on slices generated
from geometry.

Seam placement is independent. Enable `BYPASS_SEAM_ADJUSTMENT` to retain
closed-curve start points at the seam step. Other processing, such as
centering the model and adding a skirt, still applies.

### Regression check for [#23](https://github.com/digitaldesignunit/clayprinting-slicer/issues/23)

1. In a copy of the development `.gh`, connect three open polylines to
   `CUSTOM_CURVES_INPUT`, one branch per layer. Use XY points (0, 0),
   (10, 8), (22, 6), (40, 0) at Z = 0, 2 and 4 mm. Reverse only the
   middle polyline. Enable `INJECT_CUSTOM_CURVES` and `CREATE_GCODE`.
2. With `SPIRALIZE_CONTOURS` off, inspect the paths after the seam filter
   and the G-code feeding `SaveGCODE`. With `KEEP_CUSTOM_DIRECTION` off,
   all three polylines run toward increasing X. Turn it on. The middle
   polyline should now print toward decreasing X. Ignore skirt, travel
   and retraction moves. No file save or printer is needed.
3. With direction preservation still on, enable `SPIRALIZE_CONTOURS`.
   Expect the same three layers and the same motion commands. Disable
   both toggles to restore the original direction matching.
4. Repeat with closed polylines of opposite winding. Check winding
   separately from the start point. Test with and without seam adjustment.
5. Disable `INJECT_CUSTOM_CURVES` and slice a solid. Changing
   `KEEP_CUSTOM_DIRECTION` should leave the generated paths unchanged.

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