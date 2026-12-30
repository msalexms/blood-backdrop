<p align="center"><img src=".github/header.svg" alt="blood-backdrop: Soft coloured glows, still or drifting" width="100%"></p>

# blood-backdrop

[![CI](https://github.com/msalexms/blood-backdrop/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-backdrop/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-backdrop?color=d3202f)](https://github.com/msalexms/blood-backdrop/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-backdrop.svg)](https://bloodpkg.org/pkg/msalexms/blood-backdrop/)

**Soft coloured glows over a dark base, for Blood apps.**

Backdrops that stay still or drift like a lava lamp, ready-made or random, with a one-line text form for settings files. The library draws nothing: it gives you colours, and you paint them your way. It has no dependencies and does no I/O.

## Features

- Eight presets, from quiet still ones to a moving lava.
- Random backdrops of related hues, the same for the same seed.
- A text form to save one in a settings file and read it back.
- The colours at the corners of a grid of cells, at any moment of the movement.
- Hue rotation of a colour, and the place of each glow, for an editor.
- Pure functions with no clock: you pass the time.

## Install

Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.3.1`](https://github.com/msalexms/blood-backdrop/tree/v0.3.1); with Blood 0.0.19, [`v0.3.0`](https://github.com/msalexms/blood-backdrop/tree/v0.3.0). Blood is pre-alpha, so expect this library to change with it.

In your `package.blood`:

```blood
deps: [
    Dep { name: "backdrop", source: .Git { url: "https://github.com/msalexms/blood-backdrop", tag: "v0.3.2" } }
]
```

Then run `blood pkg lock`.

## Quick start

```blood
if backdrop.preset("lava") is .Some(b) {
    // The colours at the corners of 32 x 16 cells, 2.5 seconds into the movement.
    let corners = b.grid(1280.0, 720.0, 32, 16, 2.5)
}
```

Paint two triangles per cell with interpolated colours (in `ui`, a `View.canvas` and `Ctx.tri`).
Edges are smoothed, so let each triangle go a few points under the next one.

## Guide

### Text form

The base colour, then up to five glows as `#rrggbb@x,y,size` and optionally `motion=0..100`:

```text
#0a0b0c #28d2a0@22,30,55 motion=35
```

`x`, `y` and `size` are hundredths of the area; `x` and `y` go up to 100 and `size` up to 200. `parse` returns `None` for text that isn't a backdrop.

### Animation

- Pass the seconds yourself, and keep them small: they become an `f32` inside.
- Only redraw when `motion` is above 0.

## API

| API | What it does |
| --- | --- |
| `Backdrop`, `Glow`, `Rgb` | A base colour, its glows and how much they move |
| `preset(name)`, `PRESETS` | `midnight`, `nebula`, `ember`, `aurora`, `sunset`, `ocean`, `lava`, `forest` |
| `random(seed)` | Three or four related hues |
| `parse(text)`, `Backdrop.text` | From and to the text form |
| `Backdrop.grid(w, h, cols, rows, seconds)` | The colours at the corners of the cells, row by row |
| `Backdrop.glow_at(i, w, h, seconds)` | The centre and radius of one glow |
| `Backdrop.suited(base, dark)` | The same for a light or a dark program: one made for the other brightness takes `base` and only a breath of its colours |
| `Rgb.turned(degrees)` | The same colour in another hue |
| `Rgb.hex` | `#rrggbb` |
| `MAX_GLOWS` | Five |

## Platforms

Linux and Windows. It is plain Blood with no calls to the system; CI runs the tests on Linux.

## Development

```sh
blood test
```

## Related

- [blood-frost](https://github.com/msalexms/blood-frost): acrylic or mica behind a translucent window on Windows 11.
- [blood-icons](https://github.com/msalexms/blood-icons): vector icons to paint over it.
- [blood-settings](https://github.com/msalexms/blood-settings): settings and terminal themes as data.

## Licence

MIT, see [LICENSE](LICENSE).
