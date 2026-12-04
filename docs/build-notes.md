# 25×25 ARGB Pixel Art Display — Build Notes

## Display architecture

The 25×25 matrix contains 625 addressable LED positions. Instead of using a prefabricated matrix PCB, ARGB LED strip sections were mounted across the panel row by row. The photos in `images/sticking-strips.jpg` and `images/assembled-strips.jpg` document the physical grid. Verify the strip's data direction, row order, and power injection against the actual build before changing WLED matrix settings or duplicating the wiring.

The controller is an ESP8266-WROOM running WLED. An RCWL-0516 microwave motion sensor provides the trigger used by a modified WLED firmware build to enable the display on detected motion. The exact GPIO, firmware patch, timeout, supply ratings, and strip chipset are not included in the source materials and are not specified here. Keep WLED's LED count and mapping aligned with the 25×25 physical matrix.

## CAD and mechanical assembly

| Part | File | Role |
| --- | --- | --- |
| 5×25 diffuser grid | `cad/led-grid-5x25.stl` | Print five modules to form the 25×25 diffuser face |
| Main frame left/right | `cad/frame-left.stl`, `cad/frame-right.stl` | Split enclosure body for easier printing |
| Top cover left/right | `cad/top-cover-left.stl`, `cad/top-cover-right.stl` | Split front cover |
| Controller box | `cad/circuit-holder-box.stl` | Holds the control electronics |
| Controller lid | `cad/circuit-holder-box-lid.stl` | Closes the controller box |

The image set shows the modular diffusers, the frame from both sides, and the printed components before assembly. Verify STL scale, fit, and chosen fastening method with a small test print before printing all five grids. The controller box and lid are separate STL files.

## Suggested inspection sequence

1. Confirm LED strip polarity and direction on each section before joining it to the next row.
2. Check continuity of the strip power rails and data path, and make sure the controller and LEDs share the intended ground reference.
3. Test small sections before running the entire 625-pixel display; size the supply and wiring for the actual LED strip current.
4. Place the five diffuser modules over the rows and check pixel alignment, then fit the left/right frame and top cover pieces.
5. Test WLED mapping and the RCWL-0516 motion response with the actual modified firmware.

## Repository contents

- `cad/`: the seven original STL exports from the project CAD folder.
- `images/`: project photographs resized for GitHub viewing.
- `media/demo.gif`: a preview made from the first 30 seconds of the [full Drive video](https://drive.google.com/file/d/1s2OSM8mYexxWKGU6o5BOA6peZ5DG-EFl/view).

The WLED modification is described as implemented in the build, but its firmware source and binary were not supplied in the Drive folder. The video remains linked from Drive because the original MP4 is large.
