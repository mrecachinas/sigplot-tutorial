# Menu

SigPlot includes a built-in main menu and a comprehensive set of keyboard shortcuts
that give users quick access to common plot operations.

## Built-In Menu

Middle-clicking on a SigPlot plot, or pressing the `M` key while the mouse is over the
plot, opens the built-in menu.  Right-clicking does not open the menu; it unzooms one
level.

The main menu includes these top-level sections:

- **Refresh** — redraw the plot
- **Cntrls** — configure mouse-tag controls (`Off`, `LM Click`, or `Continuous`)
- **CX Mode** — choose complex-data display modes such as Magnitude, Phase, Real, Imaginary, or log modes
- **Scaling** — set X/Y/Z axis parameters or auto-scaling modes
- **View** — reset zoom or expand/shrink X and Y ranges
- **Grid** — toggle the grid overlay
- **Settings** — configure all-mode, mouse drag behavior, crosshairs, mouse-wheel behavior, phase units, and more
- **Colormap** — choose colormaps and auto-leveling controls for raster data
- **Traces** — modify all traces or individual layers, including colors, symbols, line type, thickness, and opacity
- **Files**, **Plugins**, **Keypress Info**, **Save as**, and **Exit**

Try middle-clicking on the plot below, or hover over it and press `M`, to explore the
available menu options.

```html
/*vue*/
<desc>
Middle-click on the plot, or hover and press M, to open the menu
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
                xunits: "Time",
                yunits: "Amplitude"
            }, {
                name: "Sine Wave"
            });
            plot.overlay_array(data2, {
                xunits: "Time",
                yunits: "Amplitude"
            }, {
                name: "Cosine Wave"
            });
        }
    }
</script>
```

## Keyboard Shortcuts

SigPlot provides keyboard shortcuts for common operations.  These work whenever the mouse
is over the plot.

| Key | Action                                              |
|-----|-----------------------------------------------------|
| `?` | Show the main help box                              |
| `A` | Toggle readout mode: abscissa, index, reciprocal, time |
| `B` | While dragging a rubber box, cycle box/horizontal/vertical drag mode |
| `C` | Toggle mouse-tag controls                           |
| `K` | Show or hide the marker                             |
| `L` | Toggle the legend on/off                            |
| `M` | Open the built-in menu                              |
| `R` | Toggle the x/y readout                              |
| `S` | Toggle specs and axes                               |
| `T` | Show the timecode value at the mouse                |
| `X` | In 1D mode, show the X value; in 2D mode, toggle x-cut display |
| `Y` | In 1D mode, show the Y value; in 2D mode, toggle y-cut display |
| `Z` | Show the Z value when available                     |
| `P` | In 2D mode, display p-cuts along the side and bottom |
| `F` | Toggle fullscreen                                   |
| `G` | Toggle the grid overlay on/off                      |
| `Ctrl+I` | Invert colors                                  |

Try using these shortcuts on the plot below.  Press `L` to toggle the legend, `G` for the
grid, or `M` to open the menu.

```html
/*vue*/
<desc>
Try keyboard shortcuts: L=legend, G=grid, M=menu, F=fullscreen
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
        <div id='info2'>Hover over the plot and press: L (legend), G (grid), M (menu), F (fullscreen)</div>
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
                xunits: "Time",
                yunits: "Amplitude"
            }, {
                name: "Multi-Tone Signal"
            });
        }
    }
</script>
```

## The Menu Event

You can listen for the `showmenu` event to detect when SigPlot is about to show its menu.
This can be useful for analytics, or for customizing behavior when the menu is shown.

```javascript
plot.addListener("showmenu", function(evt) {
    console.log("Menu opened at x=" + evt.x + ", y=" + evt.y);
});
```

## Menu on Raster Plots

Raster plots have additional menu options beyond what line plots offer.  These include
colormap selection and auto-leveling controls.

Try middle-clicking on the raster plot below, or hover over it and press `M`, to see the
additional options available for 2D data.

```html
/*vue*/
<desc>
Middle-click on this raster plot, or hover and press M, to see 2D menu options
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
| Open menu        | Middle-click on the plot, or press `M` |
| Zoom in          | Left-click and drag a box              |
| Unzoom one level | Right-click                            |
| Reset all zoom levels | Open the menu and choose **View → Reset** |
| Toggle legend    | Press `L` or use the menu              |
| Toggle grid      | Press `G` or use the menu              |
| Change crosshairs| Use **Settings → Mouse → CROSShairs**  |
| Show X/Y value   | Press `X` or `Y`                       |
| Show timecode    | Press `T`                              |
| Toggle controls  | Press `C` or use the **Cntrls** menu   |
| Toggle fullscreen| Press `F`                              |
