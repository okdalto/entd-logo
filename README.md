# ENTD_LOGO

Generates identity logos for ENTD (영상디자인학과) at Kookmin University, made with Processing and a GLSL shader.

Status: finished in 2018, kept for reference.

[한국어](README.ko.md)

## What it does

Every logo is a quadrilateral with rounded corners, one letter of E, N, T, D at each corner, and simplex noise blending four random colours across it. Every `setInterval` frames the shape either takes a new random form or collapses back to the centre. The panel changes speed, size and colours while it runs, and `record` writes the frames to disk.

## Run

1. Install [Processing](https://processing.org/download).
2. In Processing, open the library manager and install ControlP5.
3. Open `ENTD_LOGO/ENTD_LOGO.pde` and press Run.

## Controls

| Control | Range | Starts at | Effect |
|---|---|---|---|
| `speed` | 0.01–0.05 | 0.01 | How fast the colour noise moves |
| `setRectSize` | 0–499 | 200 | How far the corners can spread from the centre |
| `setInterval` | 10–500 | 100 | Frames between two changes of shape |
| `returnRate` | 0.01–1.0 | 0.1 | How quickly the shape and colours move to their next target |
| `backgroundR`, `backgroundG`, `backgroundB` | 0–255 | 0 | Background colour |
| `textColorToggle` | on / off | on | Letters in white (on) or black (off) |
| `setTextSize` | 0–50 | 15 | Letter size |
| `record` | on / off | off | While on, saves every frame as a PNG to `result0/` on the desktop; the next recording goes to `result1/`, and so on |

The recording numbers start again from 0 each time the sketch starts, so move earlier recordings before you record again.

## How it works

`ENTD_LOGO.pde` picks the corner positions and skips shapes that fold inward. `data/frag.glsl` colours each pixel by its distance to the four corners, multiplied by the noise. The letters are SVG files in `data/`.

## Licence

The code is under the [MIT License](LICENSE). The noise functions in `ENTD_LOGO/data/frag.glsl` are by Ian McEwan, Ashima Arts, also MIT; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The licence covers the code, not the right to use the department's name or logo.
