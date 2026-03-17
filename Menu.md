# Menu

SigPlot includes a built-in context menu and a comprehensive set of keyboard shortcuts
that give users quick access to common plot operations.

## Right-Click Context Menu

Right-clicking on a SigPlot plot opens a context menu with options for controlling the
display.  The menu includes sections for:

- **Zoom** — zoom in, unzoom, or full unzoom
- **Scaling** — adjust x-axis and y-axis scaling modes (linear, log, etc.)
- **Grid** — toggle the grid overlay
- **Crosshairs** — enable or change crosshair modes
- **Legend** — show or hide the legend
- **Traces** — show, hide, or modify individual data layers

Try right-clicking on the plot below to explore the available menu options.

```html
/*vue*/
<desc>
Right-click on the plot to open the context menu
</desc>

<style>
    #plot {
    height: 400px;
    width: 100%;
    }
</style>

<template>
    <div>
        <div id='plot'></div>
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
            var data1 = [];
            var data2 = [];
            for (var i = 0; i < 1024; i++) {
                data1.push(Math.sin(i * 0.02 * Math.PI));
                data2.push(0.5 * Math.cos(i * 0.03 * Math.PI));
            }
            plot.overlay_array(data1, {
                xunits: "Frequency",
                yunits: "Amplitude"
            }, {
                name: "Sine Wave"
            });
            plot.overlay_array(data2, {
                xunits: "Frequency",
                yunits: "Amplitude"
            }, {
                name: "Cosine Wave"
            });
        }
    }
</script>
```

## Keyboard Shortcuts

SigPlot provides keyboard shortcuts for the most common operations.  These work whenever
the mouse is over the plot.

| Key | Action                                              |
|-----|-----------------------------------------------------|
| `M` | Unzoom one level                                    |
| `F` | Full unzoom (return to original view)               |
| `L` | Toggle the legend on/off                            |
| `G` | Toggle the grid overlay on/off                      |
| `X` | Toggle crosshairs                                   |
| `T` | Toggle traces (show/hide data layers)               |
| `C` | Toggle continuous scrolling (raster plots)          |
| `Y` | Auto-scale the y-axis                               |
| `A` | Auto-scale the y-axis (same as Y)                   |

Try using these shortcuts on the plot below.  Press `L` to toggle the legend, `G` for the
grid, or `X` to turn on crosshairs.

```html
/*vue*/
<desc>
Try keyboard shortcuts: L=legend, G=grid, X=crosshairs, M=unzoom
</desc>

<style>
    #plot2 {
    height: 400px;
    width: 100%;
    }
    #info2 {
    padding: 10px;
    font-family: monospace;
    background: #f4f4f4;
    border: 1px solid #ddd;
    margin-top: 5px;
    }
</style>

<template>
    <div>
        <div id='plot2'></div>
        <div id='info2'>Hover over the plot and press: L (legend), G (grid), X (crosshairs), M (unzoom), F (full unzoom)</div>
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
            var data = [];
            for (var i = 0; i < 2048; i++) {
                data.push(Math.sin(i * 0.01 * Math.PI) + 0.5 * Math.sin(i * 0.04 * Math.PI) + 0.25 * Math.cos(i * 0.07 * Math.PI));
            }
            plot.overlay_array(data, {
                xunits: "Frequency",
                yunits: "Amplitude"
            }, {
                name: "Multi-Tone Signal"
            });
        }
    }
</script>
```

## The Menu Event

You can listen for the `showmenu` event to detect when the user opens the context menu.
This can be useful for analytics, or for customizing behavior when the menu is shown.

```javascript
plot.addListener("showmenu", function(evt) {
    console.log("Context menu opened");
});
```

## Menu on Raster Plots

Raster plots have additional menu options beyond what line plots offer.  These include
colormap selection, auto-leveling controls, and continuous scrolling mode.

Try right-clicking on the raster plot below to see the additional options available for
2D data.

```html
/*vue*/
<desc>
Right-click on this raster plot to see additional menu options for 2D data
</desc>

<style>
    #plot3 {
    height: 400px;
    width: 100%;
    }
</style>

<template>
    <div>
        <div id='plot3'></div>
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
            var frameSize = 128;
            var numFrames = 64;
            var data = [];
            for (var row = 0; row < numFrames; row++) {
                for (var col = 0; col < frameSize; col++) {
                    data.push(Math.sin(col * 0.1) * Math.cos(row * 0.15) + 0.3 * Math.random());
                }
            }
            plot.overlay_array(data, { subsize: frameSize });
        }
    }
</script>
```

## Quick Reference

| Feature          | How to Access                          |
|------------------|----------------------------------------|
| Context menu     | Right-click on the plot                |
| Zoom in          | Left-click and drag, or use menu       |
| Unzoom           | Press `M`, middle-click, or use menu   |
| Full unzoom      | Press `F` or use menu                  |
| Toggle legend    | Press `L` or use menu                  |
| Toggle grid      | Press `G` or use menu                  |
| Toggle crosshairs| Press `X` or use menu                  |
| Auto-scale Y     | Press `Y` or `A`                       |
| Toggle traces    | Press `T`                              |
| Continuous scroll| Press `C` (raster plots only)          |
