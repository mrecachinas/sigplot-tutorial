# Streaming Raster Plots

A streaming raster plot (also known as a falling raster or waterfall display) builds up a
2D image row by row.  Each time you push a new row of data, SigPlot shifts the display
and adds the new row, creating a spectrogram-like visualization.  This is commonly used to
display spectrum data over time, where each row represents a single spectrum and the color
indicates signal intensity.

To create a streaming raster, use `overlay_pipe` with `type: 2000` to indicate 2D data.
The `subsize` field specifies how many columns (points) are in each row.  Passing
`drawmode: "falling"` as a layer option makes the raster behave like a waterfall.

```javascript
var layer = plot.overlay_pipe({
    type: 2000,    // 2D data (raster)
    subsize: 128,  // number of columns per row
    xstart: 0,
    xdelta: 1,
    ydelta: 1      // spacing between rows
}, {
    drawmode: "falling"
});
```

Each call to `plot.push(layer, row)` adds one row to the raster.  In falling mode, SigPlot
shifts the display as new rows arrive.

## Basic Streaming Raster

In this first example, we push rows of random data into a raster pipe every 100ms.  You will
see a continuously falling noise pattern.

```javascript
var layer = plot.overlay_pipe({
    type: 2000,
    subsize: 128,
    xstart: 0,
    xdelta: 1,
    ydelta: 1
}, {
    drawmode: "falling"
});

setInterval(function() {
    var row = [];
    for (var i = 0; i < 128; i++) {
        row.push(Math.random());
    }
    plot.push(layer, row);
}, 100);
```

```html
/*vue*/
<desc>
Streaming Raster Plot - Random Noise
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
            var layer = plot.overlay_pipe({
                type: 2000,
                subsize: 128,
                xstart: 0,
                xdelta: 1,
                ydelta: 1
            }, {
                drawmode: "falling"
            });
            this.interval = setInterval(function() {
                var row = [];
                for (var i = 0; i < 128; i++) {
                    row.push(Math.random());
                }
                plot.push(layer, row);
            }, 100);
        },
        beforeDestroy() {
            clearInterval(this.interval);
        }
    }
</script>
```

## Simulated Spectrogram

A more realistic example is a simulated spectrogram display.  Here we generate each row as a
noise floor with a Gaussian-shaped peak that drifts across the frequency axis over time.  This
simulates a signal whose frequency is slowly changing, which is a common pattern in spectrum
analysis.

```javascript
var center = 64; // starting center bin
setInterval(function() {
    var row = [];
    for (var i = 0; i < 256; i++) {
        // noise floor + Gaussian peak
        var signal = Math.exp(-0.5 * Math.pow((i - center) / 5, 2));
        row.push(signal + 0.1 * Math.random());
    }
    plot.push(layer, row);
    center = center + 0.5; // drift the peak
    if (center > 200) { center = 56; }
}, 100);
```

```html
/*vue*/
<desc>
Streaming Raster Plot - Simulated Spectrogram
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
            var layer = plot.overlay_pipe({
                type: 2000,
                subsize: 256,
                xstart: 0,
                xdelta: 1,
                ydelta: 1
            }, {
                drawmode: "falling"
            });
            var center = 64;
            this.interval = setInterval(function() {
                var row = [];
                for (var i = 0; i < 256; i++) {
                    var signal = Math.exp(-0.5 * Math.pow((i - center) / 5, 2));
                    row.push(signal + 0.1 * Math.random());
                }
                plot.push(layer, row);
                center = center + 0.5;
                if (center > 200) { center = 56; }
            }, 100);
        },
        beforeDestroy() {
            clearInterval(this.interval);
        }
    }
</script>
```
