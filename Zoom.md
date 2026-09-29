# Zoom

SigPlot has built-in support for zooming into regions of a plot.  You can zoom using
mouse interactions or programmatically through the API.

## Mouse-Based Zooming

The simplest way to zoom is with the mouse:

1. **Zoom in**: Left-click and drag to draw a zoom box around the region of interest
2. **Unzoom one level**: Right-click on the plot
3. **Open the menu**: Middle-click on the plot, or press the `M` key, and choose **View → Reset** to unzoom all levels

Try it on the plot below.  Left-click and drag to zoom into a portion of the sine wave,
then right-click to unzoom one level.  Press `M` to open the menu.  The `F` key toggles
fullscreen; it does not unzoom.

```html
/*vue*/
<desc>
Try zooming: left-click and drag to zoom, right-click to unzoom, M opens the menu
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
            var data = [];
            for (var i = 0; i < 2048; i++) {
                data.push(Math.sin(i * 0.01 * Math.PI) + 0.3 * Math.sin(i * 0.05 * Math.PI));
            }
            plot.overlay_array(data, {
                xunits: "Time",
                yunits: "Amplitude"
            }, {
                name: "Composite Signal"
            });
        }
    }
</script>
```

## Programmatic Zooming

You can also zoom programmatically using the `zoom` method.  This is useful when you want
to focus the user on a specific region of the data, for example in response to a button
click or an external event.

```javascript
// Zoom to a specific region
plot.zoom({ x: 200, y: -0.5 }, { x: 600, y: 0.5 });

// Unzoom one level
plot.unzoom(1);

// Full unzoom (reset to original view)
plot.unzoom();
```

In this example, buttons below the plot let you jump to specific regions or reset the
view.

```html
/*vue*/
<desc>
Use the buttons to zoom to different regions of the plot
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
    cursor: pointer;
    }
</style>

<template>
    <div>
        <div id='plot2'></div>
        <div id='controls2'>
            <button id='zoom-left'>Zoom Left Half</button>
            <button id='zoom-right'>Zoom Right Half</button>
            <button id='zoom-peak'>Zoom to Peak</button>
            <button id='zoom-reset'>Full Unzoom</button>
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
            var data = [];
            for (var i = 0; i < 2048; i++) {
                data.push(Math.sin(i * 0.01 * Math.PI) + 0.3 * Math.sin(i * 0.05 * Math.PI));
            }
            plot.overlay_array(data, {
                xunits: "Time",
                yunits: "Amplitude"
            }, {
                name: "Composite Signal"
            });

            document.getElementById('zoom-left').addEventListener('click', function() {
                plot.zoom({ x: 0, y: -1.5 }, { x: 1024, y: 1.5 });
            });
            document.getElementById('zoom-right').addEventListener('click', function() {
                plot.zoom({ x: 1024, y: -1.5 }, { x: 2048, y: 1.5 });
            });
            document.getElementById('zoom-peak').addEventListener('click', function() {
                plot.zoom({ x: 0, y: 0.8 }, { x: 500, y: 1.4 });
            });
            document.getElementById('zoom-reset').addEventListener('click', function() {
                plot.unzoom();
            });
        }
    }
</script>
```

## Zoom Events

When the user completes a zoom box selection, SigPlot fires the `zoom` event.  The event
includes the new `xmin`, `xmax`, `ymin`, `ymax`, `level`, and `inContinuousZoom` values.
You can listen for this event to perform custom actions whenever the user zooms, such as
loading higher-resolution data for the zoomed region.

```javascript
plot.addListener("zoom", function(evt) {
    console.log("Zoom completed at level " + evt.level);
    console.log("New x-range: " + evt.xmin + " to " + evt.xmax);
    console.log("New y-range: " + evt.ymin + " to " + evt.ymax);
});
```

In this example, the status area displays the zoom region each time you zoom in.

```html
/*vue*/
<desc>
Draw a zoom box to see the zoom event details below the plot
</desc>

<style>
    #plot3 {
    height: 400px;
    width: 100%;
    }
    #info3 {
    padding: 10px;
    font-family: monospace;
    background: #f4f4f4;
    border: 1px solid #ddd;
    margin-top: 5px;
    }
</style>

<template>
    <div>
        <div id='plot3'></div>
        <div id='info3'>Draw a zoom box to see event details</div>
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
            for (var i = 0; i < 2048; i++) {
                data.push(Math.sin(i * 0.01 * Math.PI) + 0.5 * Math.cos(i * 0.03 * Math.PI));
            }
            plot.overlay_array(data, {
                xunits: "Time",
                yunits: "Amplitude"
            }, {
                name: "Signal"
            });
            plot.addListener("zoom", function(evt) {
                var el = document.getElementById('info3');
                el.innerHTML = "Zoom event — " +
                    "x: " + evt.xmin.toFixed(2) + " to " + evt.xmax.toFixed(2) +
                    " | y: " + evt.ymin.toFixed(4) + " to " + evt.ymax.toFixed(4);
            });
        }
    }
</script>
```

## Zoom Summary

| Action             | Method                                          |
|--------------------|--------------------------------------------------|
| Mouse zoom in      | Left-click and drag a box                       |
| Mouse unzoom       | Right-click                                     |
| Open menu          | Middle-click or press `M`                       |
| Programmatic zoom  | `plot.zoom({x: xmin, y: ymin}, {x: xmax, y: ymax})` |
| Programmatic unzoom| `plot.unzoom(1)` (one level) or `plot.unzoom()` (full) |
| Zoom event         | `plot.addListener("zoom", callback)`            |
