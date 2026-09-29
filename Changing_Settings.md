# Changing Settings

SigPlot allows you to change plot settings at runtime using the `change_settings` method.
This is useful for building interactive controls that let users customize the plot
appearance without recreating it.

## Changing Colors

You can change the foreground and background colors of a plot by passing a `colors`
object to `change_settings`.  This immediately redraws the plot with the new colors.

```javascript
// Switch to a light theme
plot.change_settings({ colors: { bg: "#FFFFFF", fg: "#000000" } });

// Switch to a dark theme
plot.change_settings({ colors: { bg: "#000000", fg: "#00FF00" } });
```

In this example, buttons let you switch between different color themes.

```html
/*vue*/
<desc>
Use the buttons to change the plot color theme
</desc>

<style>
    #plot {
    height: 400px;
    width: 100%;
    }
    #controls {
    padding: 10px 0;
    }
    #controls button {
    padding: 6px 14px;
    margin-right: 5px;
    cursor: pointer;
    }
</style>

<template>
    <div>
        <div id='plot'></div>
        <div id='controls'>
            <button id='theme-dark'>Dark Theme</button>
            <button id='theme-light'>Light Theme</button>
            <button id='theme-green'>Green on Black</button>
            <button id='theme-blue'>Blue on White</button>
        </div>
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
            var data = [];
            for (var i = 0; i < 1024; i++) {
                data.push(Math.sin(i * 0.02 * Math.PI) + 0.5 * Math.cos(i * 0.05 * Math.PI));
            }
            plot.overlay_array(data, {
                xunits: "Time",
                yunits: "Amplitude"
            }, {
                name: "Signal"
            });

            document.getElementById('theme-dark').addEventListener('click', function() {
                plot.change_settings({ colors: { bg: "#000000", fg: "#FFFFFF" } });
            });
            document.getElementById('theme-light').addEventListener('click', function() {
                plot.change_settings({ colors: { bg: "#FFFFFF", fg: "#000000" } });
            });
            document.getElementById('theme-green').addEventListener('click', function() {
                plot.change_settings({ colors: { bg: "#000000", fg: "#00FF00" } });
            });
            document.getElementById('theme-blue').addEventListener('click', function() {
                plot.change_settings({ colors: { bg: "#FFFFFF", fg: "#0066CC" } });
            });
        }
    }
</script>
```

## Changing Colormaps on Raster Plots

For raster plots, the `cmap` setting controls the colormap used to render data.  SigPlot
ships with several built-in colormaps.  You can switch between them dynamically to
find the best visualization for your data.

| Index | Colormap      |
|-------|---------------|
| 0     | Greyscale     |
| 1     | Ramp Colormap |
| 2     | Color Wheel   |
| 3     | Spectrum      |
| 4     | CaleWhite     |
| 5     | HotDesat      |

```javascript
// Switch to the Spectrum colormap
plot.change_settings({ cmap: 3 });
```

```html
/*vue*/
<desc>
Use the buttons to change the raster plot colormap
</desc>

<style>
    #plot2 {
    height: 400px;
    width: 100%;
    }
    #controls2 {
    padding: 10px 0;
    }
    #controls2 button {
    padding: 6px 14px;
    margin-right: 5px;
    margin-bottom: 5px;
    cursor: pointer;
    }
</style>

<template>
    <div>
        <div id='plot2'></div>
        <div id='controls2'>
            <button id='cmap-0'>Greyscale</button>
            <button id='cmap-1'>Ramp</button>
            <button id='cmap-2'>Color Wheel</button>
            <button id='cmap-3'>Spectrum</button>
            <button id='cmap-4'>CaleWhite</button>
            <button id='cmap-5'>HotDesat</button>
        </div>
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
            var frameSize = 128;
            var numFrames = 64;
            var data = [];
            for (var row = 0; row < numFrames; row++) {
                for (var col = 0; col < frameSize; col++) {
                    data.push(Math.sin(col * 0.1) * Math.cos(row * 0.1));
                }
            }
            plot.overlay_array(data, { subsize: frameSize });

            for (var c = 0; c <= 5; c++) {
                (function(cmapIndex) {
                    document.getElementById('cmap-' + cmapIndex).addEventListener('click', function() {
                        plot.change_settings({ cmap: cmapIndex });
                    });
                })(c);
            }
        }
    }
</script>
```

## Toggling Crosshairs, Legend, and Grid

Several display features can be toggled on or off at runtime via `change_settings`.
Crosshairs use the `cross` setting; `xcnt` is a separate mouse-tag control that configures
when `mtag` events are emitted.

```javascript
// Crosshairs: false=off, "vertical", "horizontal", true=both
plot.change_settings({ cross: true });

// Mouse-tag controls: 0=off, 1=left-click, 2=continuous
plot.change_settings({ xcnt: 1 });

// Show or hide the legend
plot.change_settings({ legend: true });

// Show or hide the grid
plot.change_settings({ grid: true });
```

In this example, buttons let you change crosshair modes, toggle the legend, and toggle
the grid.

```html
/*vue*/
<desc>
Toggle crosshairs, legend, and grid with the buttons below
</desc>

<style>
    #plot3 {
    height: 400px;
    width: 100%;
    }
    #controls3 {
    padding: 10px 0;
    }
    #controls3 button {
    padding: 6px 14px;
    margin-right: 5px;
    cursor: pointer;
    }
</style>

<template>
    <div>
        <div id='plot3'></div>
        <div id='controls3'>
            <button id='cross-off'>Crosshairs Off</button>
            <button id='cross-vert'>Vertical</button>
            <button id='cross-horiz'>Horizontal</button>
            <button id='cross-both'>Both</button>
            <button id='toggle-legend'>Toggle Legend</button>
            <button id='toggle-grid'>Toggle Grid</button>
        </div>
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
            var data = [];
            for (var i = 0; i < 1024; i++) {
                data.push(Math.sin(i * 0.015 * Math.PI));
            }
            plot.overlay_array(data, {
                xunits: "Time",
                yunits: "Amplitude"
            }, {
                name: "Sine Wave"
            });

            var legendOn = true;
            var gridOn = true;

            document.getElementById('cross-off').addEventListener('click', function() {
                plot.change_settings({ cross: false });
            });
            document.getElementById('cross-vert').addEventListener('click', function() {
                plot.change_settings({ cross: "vertical" });
            });
            document.getElementById('cross-horiz').addEventListener('click', function() {
                plot.change_settings({ cross: "horizontal" });
            });
            document.getElementById('cross-both').addEventListener('click', function() {
                plot.change_settings({ cross: true });
            });
            document.getElementById('toggle-legend').addEventListener('click', function() {
                legendOn = !legendOn;
                plot.change_settings({ legend: legendOn });
            });
            document.getElementById('toggle-grid').addEventListener('click', function() {
                gridOn = !gridOn;
                plot.change_settings({ grid: gridOn });
            });
        }
    }
</script>
```

## Settings Reference

| Setting   | Type          | Description                                      |
|-----------|---------------|--------------------------------------------------|
| `colors` | Object        | `{ bg: "#000000", fg: "#FFFFFF" }` colors      |
| `cmap`    | Number/String/Array | Colormap for raster plots                 |
| `autol`   | Number        | Auto-level for raster plots (`0` disables it)    |
| `cross`   | Boolean/String| Crosshair mode (`false`, `"vertical"`, `"horizontal"`, `true`) |
| `xcnt`    | Number/String | Mouse-tag controls (`0`, `1`, `2`, `"leftmouse"`, `"continuous"`) |
| `legend`  | Boolean       | Show or hide the legend                          |
| `grid`    | Boolean       | Show or hide the grid                            |
