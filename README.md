# 25×25 ARGB Pixel Art Display

A 625-pixel display assembled from individually mounted addressable LED strips. The matrix runs WLED on an ESP8266-WROOM module, with an RCWL-0516 microwave motion sensor and modified WLED firmware that turns the display on when motion is detected. The enclosure and diffuser system use custom 3D printed parts.

| Mario pixel art | Music pixel art |
| --- | --- |
| ![Mario pixel art on the display](images/mario-pixel-art.webp) | ![Music themed pixel art on the display](images/music-pixel-art.webp) |

## Demo

![Animated preview of the pixel art display](media/demo.gif)

The GIF is a low-frame-rate, compressed preview and appears choppy compared with the display in real life. The actual animations are much smoother. [Watch the complete Drive video for the real motion and appearance](https://drive.google.com/file/d/1s2OSM8mYexxWKGU6o5BOA6peZ5DG-EFl/view).

## Hardware

| Component | Role |
| --- | --- |
| 25×25 ARGB LED matrix | 625 individually addressable pixels, built by mounting LED strip sections row by row |
| ESP8266-WROOM | Runs WLED and sends pixel data to the matrix |
| RCWL-0516 motion sensor | Provides motion input to the modified WLED firmware |
| Five modular 5×25 diffuser grids | Separate each LED into a defined pixel cell |
| 3D printed frame and top cover | Left and right sections make the large enclosure easier to print |
| Circuit holder box and lid | Enclose the controller electronics |

The display is **not a ready-made 25×25 LED PCB**. ARGB strip sections were stuck in place one at a time to form the grid and connected to the controller. The diffuser grids are printed as five 5×25 modules, together covering the full 25×25 face.

| Placing the ARGB strips | Completed strip matrix |
| --- | --- |
| ![ARGB strip sections being placed on the panel](images/sticking-strips.jpg) | ![Assembled 25×25 LED strip matrix](images/assembled-strips.jpg) |

## Pixel art and motion control

WLED drives the display animations and pixel art through the ESP8266-WROOM. The RCWL-0516 detects movement; the modified WLED firmware uses that input to switch the display on only when motion is detected. The demo includes an off interval and several animations. The firmware source or binary is not in the supplied project folder, so this repository documents the hardware and CAD without presenting an unverified firmware build.

| Mario pixel art (Without Diffuser) | Hand Emoji (Without Diffuser) |
| --- | --- |
| ![Mario pixel art on the LED grid](images/mario.jpg) | ![Completed pixel display showing an emoji](images/praying-emoji.jpg) |

## 3D printed structure

The [CAD folder](cad/) contains all seven STL files for the printed structure. The 5×25 grid is printed as a repeatable module; five copies span the height of the display. Both the main frame and top cover are divided into left and right pieces for smaller print beds. The controller enclosure has a separate box and lid.

| Modular diffuser grids | Assembled front |
| --- | --- |
| ![Five separate 5×25 diffuser grids](images/led-diffuser-grids.jpg) | ![Diffusers assembled into the display](images/assembled-diffuser-grids.jpg) |

| Front frame sections | Back frame and electronics enclosure |
| --- | --- |
| ![Split front frame pieces](images/front-frame.jpg) | ![Rear frame parts](images/back-frame.jpg) |

![Printed parts and electrical components arranged for assembly](images/printed-parts-components.jpg)

![Controller circuit holder box](images/microcontroller-box.jpg)

### STL files

| File | Print quantity | Purpose |
| --- | ---: | --- |
| [LED Grid](cad/led-grid-5x25.stl) | 5 | Modular 5×25 diffuser cells |
| [Frame Left](cad/frame-left.stl) and [Frame Right](cad/frame-right.stl) | 1 each | Split main frame |
| [Top Cover Left](cad/top-cover-left.stl) and [Top Cover Right](cad/top-cover-right.stl) | 1 each | Split front cover |
| [Circuit Holder Box](cad/circuit-holder-box.stl) | 1 | Controller enclosure |
| [Circuit Holder Box Lid](cad/circuit-holder-box-lid.stl) | 1 | Enclosure lid |

See [build notes](docs/build-notes.md) for the assembly sequence, project file map, and what to check before reproducing the wiring.

## License

This project is available under the [MIT License](LICENSE).

## Star this project

If you like this project, please consider giving the repository a ⭐ on GitHub.
