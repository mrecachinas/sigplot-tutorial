# Basic Raster Plots

A raster plot (also known as Layer2D) displays two-dimensional data as a grid of colored
cells, similar to a heatmap or spectrogram.  Each value in the data is mapped to a color
based on its value.  Raster plots are commonly used in signal processing to visualize
spectrograms, waterfall displays, or any data that has two independent axes.

The simplest way to create a raster is by passing a 2D array to `overlay_array`.  Below is our basic raster
plot.

```html
/*vue*/
<desc>
SigPlot Basic Raster Plot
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
            var plot = new sigplot.Plot(document.getElementById('plot'), {});
            var data = [
                [0, 0, 1, 0, 0],
                [0, 0, 1, 0, 0],
                [0, 0, 1, 0, 0],
                [0, 0, 1, 0, 0],
                [0, 0, 1, 0, 0],
                [0, 0, 1, 0, 0],
            ];
            plot.overlay_array(data);
        }
    }
</script>
```

Alternatively, you can plot rasters by providing a flat array with a `subsize` parameter.  The `subsize`
tells SigPlot how many values make up each row of the raster.

```javascript
var data = [
    0, 0, 1, 0, 0,
    0, 0, 1, 0, 0,
    0, 0, 1, 0, 0,
    0, 0, 1, 0, 0,
    0, 0, 1, 0, 0,
    0, 0, 1, 0, 0,
];
plot.overlay_array(data, { subsize: 5 });
```

We will also clean up the plot by enabling auto-hiding of extra UI elements.

```html
/*vue*/
<desc>
SigPlot Basic Raster Plot With Subsize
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
            var data = [
                0, 0, 1, 0, 0,
                0, 0, 1, 0, 0,
                0, 0, 1, 0, 0,
                0, 0, 1, 0, 0,
                0, 0, 1, 0, 0,
                0, 0, 1, 0, 0,
            ];
            plot.overlay_array(data, { subsize: 5 });
        }
    }
</script>
```

Next, we will customize the raster by adding axis labels and adjusting the colormap.  The data header
accepts `xstart`, `xdelta`, `xunits` for the horizontal axis and `ystart`, `ydelta`, `yunits` for the
vertical axis.  The plot option `cmap` selects the colormap used to render data values as colors.

Common colormap values are:

| cmap | Name |
| --- | --- |
| 0 | Greyscale |
| 1 | Ramp Colormap |
| 2 | Color Wheel |
| 3 | Spectrum |
| 4 | calewhite |
| 5 | HotDesat |

String colormap names are case-sensitive; using numeric values avoids case mix-ups.

```javascript
var plot = new sigplot.Plot(document.getElementById('plot3'), {
    autohide_readout: true,
    autohide_panbars: true,
    no_legend_button: true,
    cmap: 3 // Spectrum colormap
});

plot.overlay_array(data, {
    subsize: 64,
    xstart: 100,
    xdelta: 0.01,
    xunits: "Frequency",
    ystart: 0,
    ydelta: 1,
    yunits: "Time"
});
```

```html
/*vue*/
<desc>
SigPlot Raster Plot With Colormap and Axis Labels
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
                cmap: 3
            });
            var nrows = 32;
            var ncols = 64;
            var data = [];
            for (var row = 0; row < nrows; row++) {
                for (var col = 0; col < ncols; col++) {
                    data.push(Math.sin(2 * Math.PI * col / ncols) * Math.cos(2 * Math.PI * row / nrows));
                }
            }
            plot.overlay_array(data, {
                subsize: ncols,
                xstart: 100,
                xdelta: 0.01,
                xunits: "Frequency",
                ystart: 0,
                ydelta: 1,
                yunits: "Time"
            });
        }
    }
</script>
```

Just like line plots, you can fix the axis ranges on a raster plot.  For raster plots you can also
set `zmin` and `zmax` to control the color scaling.  If you do not set `zmin`/`zmax`, SigPlot will
auto-scale the colors to the range of your data.  The `autol` setting controls automatic leveling:
`0` disables it, `1` uses the current min/max, values greater than `1` smooth toward the current
min/max, and the default raster behavior smooths like an `autol` value of 5.

```javascript
var plot = new sigplot.Plot(document.getElementById('plot4'), {
    autohide_readout: true,
    autohide_panbars: true,
    no_legend_button: true,
    cmap: 5, // HotDesat colormap
    zmin: -1.0,
    zmax: 1.0,
    xmin: 100,
    xmax: 100.64,
    ymin: 0,
    ymax: 32
});
```

```html
/*vue*/
<desc>
SigPlot Raster Plot With Fixed Axes and Color Scaling
</desc>

<style>
    #plot4 {
    height: 400px;
    width: 100%;
    }
</style>

<template>
    <div id='plot4'>
    </div>
</template>

<script>
    export default {
        mounted() {
            var plot = new sigplot.Plot(document.getElementById('plot4'), {
                autohide_readout: true,
                autohide_panbars: true,
                no_legend_button: true,
                cmap: 5,
                zmin: -1.0,
                zmax: 1.0,
                xmin: 100,
                xmax: 100.64,
                ymin: 0,
                ymax: 32
            });
            var nrows = 32;
            var ncols = 64;
            var data = [];
            for (var row = 0; row < nrows; row++) {
                for (var col = 0; col < ncols; col++) {
                    data.push(Math.sin(2 * Math.PI * col / ncols) * Math.cos(2 * Math.PI * row / nrows));
                }
            }
            plot.overlay_array(data, {
                subsize: ncols,
                xstart: 100,
                xdelta: 0.01,
                xunits: "Frequency",
                ystart: 0,
                ydelta: 1,
                yunits: "Time"
            });
        }
    }
</script>
```