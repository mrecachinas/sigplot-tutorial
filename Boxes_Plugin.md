# Boxes Plugin

The `BoxesPlugin` lets you draw rectangular regions on a SigPlot plot.  Boxes can be
used to highlight regions of interest, mark signal bands, annotate noise floors, or
visually partition a plot into labeled zones.

## Drawing a Simple Box

To draw a box on a plot, create a `BoxesPlugin` instance, add it to the plot, and then
call `add_box` with an object that specifies the position, size, and style.  The `x` and
`y` values are the upper-left corner in real plot units.  The `w` value extends to the
right, and `h` extends downward toward smaller y values.

```javascript
var boxesPlugin = new sigplot.plugins.BoxesPlugin();
plot.add_plugin(boxesPlugin);

boxesPlugin.add_box({
    x: 400,
    y: 0.5,
    w: 200,
    h: 1.0,
    fillStyle: "rgba(255, 0, 0, 0.3)",
    strokeStyle: "red",
    lineWidth: 2,
    fill: true
});
```

```html
/*vue*/
<desc>
A sine wave with a highlighted region drawn as a red box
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
            var data = [];
            for (var i = 0; i < 1024; i++) {
                data.push(Math.sin(2 * Math.PI * i / 128));
            }
            plot.overlay_array(data, {}, { name: "Sine Wave" });

            var boxesPlugin = new sigplot.plugins.BoxesPlugin();
            plot.add_plugin(boxesPlugin);

            boxesPlugin.add_box({
                x: 400,
                y: 0.5,
                w: 200,
                h: 1.0,
                fillStyle: "rgba(255, 0, 0, 0.3)",
                strokeStyle: "red",
                lineWidth: 2,
                fill: true
            });
        }
    }
</script>
```

## Multiple Colored Regions

You can add multiple boxes to a single plot to mark different regions.  Each box can have
its own color and style, making it easy to visually distinguish between areas like signal
bands, noise floors, and guard bands.

```javascript
boxesPlugin.add_box({
    x: 0, y: 1.5, w: 300, h: 3.0,
    fillStyle: "rgba(0, 128, 255, 0.2)",
    strokeStyle: "dodgerblue", lineWidth: 2, fill: true
});
boxesPlugin.add_box({
    x: 362, y: 1.5, w: 300, h: 3.0,
    fillStyle: "rgba(255, 0, 0, 0.2)",
    strokeStyle: "red", lineWidth: 2, fill: true
});
boxesPlugin.add_box({
    x: 724, y: 1.5, w: 300, h: 3.0,
    fillStyle: "rgba(0, 200, 0, 0.2)",
    strokeStyle: "limegreen", lineWidth: 2, fill: true
});
```

```html
/*vue*/
<desc>
Multiple colored boxes marking Signal, Noise, and Guard Band regions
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
            var data = [];
            for (var i = 0; i < 1024; i++) {
                data.push(Math.sin(2 * Math.PI * i / 128) + (Math.random() - 0.5) * 0.3);
            }
            plot.overlay_array(data, {}, { name: "Noisy Signal" });

            var boxesPlugin = new sigplot.plugins.BoxesPlugin();
            plot.add_plugin(boxesPlugin);

            boxesPlugin.add_box({
                x: 0, y: 1.5, w: 300, h: 3.0,
                fillStyle: "rgba(0, 128, 255, 0.2)",
                strokeStyle: "dodgerblue",
                lineWidth: 2,
                fill: true
            });
            boxesPlugin.add_box({
                x: 362, y: 1.5, w: 300, h: 3.0,
                fillStyle: "rgba(255, 0, 0, 0.2)",
                strokeStyle: "red",
                lineWidth: 2,
                fill: true
            });
            boxesPlugin.add_box({
                x: 724, y: 1.5, w: 300, h: 3.0,
                fillStyle: "rgba(0, 200, 0, 0.2)",
                strokeStyle: "limegreen",
                lineWidth: 2,
                fill: true
            });
        }
    }
</script>
```

## Boxes with Labels

Boxes support a `text` property that renders a label next to the box.  Use the plugin's
`font` constructor option to control the text style.  This is useful for labeling regions
directly on the plot without needing a separate annotation plugin.

```javascript
var boxesPlugin = new sigplot.plugins.BoxesPlugin({
    font: "bold 14px Arial"
});

boxesPlugin.add_box({
    x: 200,
    y: 0.5,
    w: 100,
    h: 1.0,
    fillStyle: "rgba(255, 165, 0, 0.3)",
    strokeStyle: "orange",
    fill: true,
    text: "Region of Interest"
});
```

```html
/*vue*/
<desc>
Labeled boxes marking different regions on a sine wave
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
            var data = [];
            for (var i = 0; i < 1024; i++) {
                data.push(Math.sin(2 * Math.PI * i / 128));
            }
            plot.overlay_array(data, {}, { name: "Sine Wave" });

            var boxesPlugin = new sigplot.plugins.BoxesPlugin({
                font: "bold 14px Arial"
            });
            plot.add_plugin(boxesPlugin);

            boxesPlugin.add_box({
                x: 50, y: 1.2, w: 250, h: 2.4,
                fillStyle: "rgba(0, 128, 255, 0.2)",
                strokeStyle: "dodgerblue",
                lineWidth: 2,
                fill: true,
                text: "Signal"
            });
            boxesPlugin.add_box({
                x: 380, y: 1.2, w: 250, h: 2.4,
                fillStyle: "rgba(255, 200, 0, 0.2)",
                strokeStyle: "orange",
                lineWidth: 2,
                fill: true,
                text: "Guard Band"
            });
            boxesPlugin.add_box({
                x: 720, y: 1.2, w: 250, h: 2.4,
                fillStyle: "rgba(255, 0, 0, 0.2)",
                strokeStyle: "red",
                lineWidth: 2,
                fill: true,
                text: "Noise"
            });
        }
    }
</script>
```
