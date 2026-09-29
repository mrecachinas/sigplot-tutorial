# Plotting BLUE Files

BLUE files (also known as Platinum files) are a binary data format widely used in
signal processing and software-defined radio.  SigPlot has native support for BLUE
files — it can read the embedded header to automatically determine data type, sample
rate, units, and more.

## What Is a BLUE File?

A BLUE file consists of two parts:

1. **Header** (512 bytes) — contains metadata such as data type, number of points,
   sample delta, start value, and units
2. **Data** — the raw binary samples immediately following the header

Because the header carries all the metadata, SigPlot can plot a BLUE file with a
single call and no additional options.

## Loading a BLUE File

The simplest way to plot a BLUE file is with `overlay_href`.  SigPlot reads the
header automatically.

```javascript
plot.overlay_href("path/to/file.tmp");
```

You can also pass layer options to customize the display:

```javascript
plot.overlay_href("path/to/file.tmp", null, {
    color: "red",
    name: "My Signal"
});
```

> **Note:** `overlay_href` loads files via HTTP, so the file must be served by a web
> server.  You cannot load local filesystem paths directly in a browser.

## Simulating a Type 1000 (1D) BLUE File

Type 1000 BLUE files contain one-dimensional data and are displayed as line plots.
Below we use `overlay_array` to demonstrate what a loaded BLUE file looks like.
The data represents a chirp signal — a sine wave whose frequency increases over time.

```javascript
var npts = 1024;
var data = new Float32Array(npts);
for (var i = 0; i < npts; i++) {
    var t = i / npts;
    data[i] = Math.sin(2 * Math.PI * (10 + 200 * t) * t);
}
plot.overlay_array(data, {
    xstart: 0,
    xdelta: 1.0 / 1024,
    xunits: 1,
    yunits: 20
});
```

```html
/*vue*/
<desc>
Type 1000 BLUE File (1D Chirp Signal)
</desc>

<style>
    #plot {
    height: 400px;
    width: 100%;
    }
</style>

<template>
    <div id='plot'>
    </div>
</template>

<script>
    export default {
        mounted() {
            var plot = new sigplot.Plot(document.getElementById('plot'), {
                autohide_readout: true,
                autohide_panbars: true,
                no_legend_button: true,
                legend: true
            });
            var npts = 1024;
            var data = new Float32Array(npts);
            for (var i = 0; i < npts; i++) {
                var t = i / npts;
                data[i] = Math.sin(2 * Math.PI * (10 + 200 * t) * t);
            }
            plot.overlay_array(data, {
                xstart: 0,
                xdelta: 1.0 / 1024,
                xunits: 1,
                yunits: 20
            }, {
                name: "Chirp Signal"
            });
        }
    }
</script>
```

## Loading Multiple BLUE Files

You can overlay multiple BLUE files on the same plot.  Each call to `overlay_href`
returns a layer UUID/handle, which you can use later to remove or modify the layer.

```javascript
var layer1 = plot.overlay_href("signal_a.tmp", null, {
    color: "cyan",
    name: "Signal A"
});
var layer2 = plot.overlay_href("signal_b.tmp", null, {
    color: "yellow",
    name: "Signal B"
});
```

To remove a layer:

```javascript
plot.deoverlay(layer1);  // remove a specific layer
plot.deoverlay();         // remove all layers
```

Below we simulate two overlaid BLUE files using `overlay_array`:

```html
/*vue*/
<desc>
Multiple Overlaid BLUE Files
</desc>

<style>
    #plot2 {
    height: 400px;
    width: 100%;
    }
</style>

<template>
    <div id='plot2'>
    </div>
</template>

<script>
    export default {
        mounted() {
            var plot = new sigplot.Plot(document.getElementById('plot2'), {
                autohide_readout: true,
                autohide_panbars: true,
                no_legend_button: true,
                legend: true
            });
            var npts = 512;
            var signalA = new Float32Array(npts);
            var signalB = new Float32Array(npts);
            for (var i = 0; i < npts; i++) {
                var t = i / npts;
                signalA[i] = Math.sin(2 * Math.PI * 5 * t);
                signalB[i] = 0.5 * Math.sin(2 * Math.PI * 12 * t + Math.PI / 4);
            }
            plot.overlay_array(signalA, {
                xstart: 0,
                xdelta: 1.0 / npts,
                xunits: 1,
                yunits: 20
            }, {
                name: "Signal A (5 Hz)",
                color: "cyan"
            });
            plot.overlay_array(signalB, {
                xstart: 0,
                xdelta: 1.0 / npts,
                xunits: 1,
                yunits: 20
            }, {
                name: "Signal B (12 Hz)",
                color: "yellow"
            });
        }
    }
</script>
```

## Type 2000 (2D) BLUE Files — Raster Plots

Type 2000 BLUE files contain two-dimensional data and are displayed as raster
(waterfall) plots.  Each row of the raster represents one frame of data.  Below
we simulate a Type 2000 file by generating a 2D dataset.

```html
/*vue*/
<desc>
Type 2000 BLUE File (2D Raster)
</desc>

<style>
    #plot3 {
    height: 400px;
    width: 100%;
    }
</style>

<template>
    <div id='plot3'>
    </div>
</template>

<script>
    export default {
        mounted() {
            var plot = new sigplot.Plot(document.getElementById('plot3'), {
                autohide_readout: true,
                autohide_panbars: true,
                no_legend_button: true,
                legend: true
            });
            var subsize = 128;
            var rows = 64;
            var data = new Float32Array(subsize * rows);
            for (var r = 0; r < rows; r++) {
                var freq = 5 + r * 0.5;
                for (var c = 0; c < subsize; c++) {
                    data[r * subsize + c] = Math.sin(2 * Math.PI * freq * c / subsize);
                }
            }
            plot.overlay_array(data, {
                subsize: subsize,
                xstart: 0,
                xdelta: 1.0 / subsize,
                xunits: 1,
                ystart: 0,
                ydelta: 1,
                yunits: 0
            });
        }
    }
</script>
```

## Overriding Header Values

Sometimes you need to override values in a BLUE file's header without modifying the
file itself.  Pass header overrides as the fourth argument to `overlay_href`:

```javascript
plot.overlay_href("file.tmp", null, {
    name: "Adjusted Signal"
}, {
    xstart: 100,       // override the start value
    xdelta: 0.002,     // override the sample delta
    xunits: 3          // override units to Frequency (Hz)
});
```

This is useful when you have a file whose header contains default or placeholder
values that need adjustment for your display.  For an already-loaded layer, use
`plot.headermod(layerHandle, { xstart: 100, xdelta: 0.002, xunits: 3 })`.

## BLUE File Type Codes Reference

| Type Code | Description | Plot Type |
|---|---|---|
| 1000 | 1D data | Line plot |
| 2000 | 2D data | Raster plot |

Scalar versus complex data is specified by the first character of the format code:
`S` for scalar data and `C` for complex I/Q data.

## BLUE File Data Format Codes

The data format in a BLUE header specifies how the binary samples are stored:

| Format | Description | Bytes per Element |
|---|---|---|
| SF | Scalar Float (32-bit) | 4 |
| SD | Scalar Double (64-bit) | 8 |
| SI | Scalar Integer (16-bit) | 2 |
| SL | Scalar Long (32-bit int) | 4 |
| SB | Scalar Byte (8-bit) | 1 |
| CF | Complex Float (32-bit per component) | 8 |
| CD | Complex Double (64-bit per component) | 16 |
