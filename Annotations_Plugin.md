# Annotations Plugin

The `AnnotationPlugin` lets you add text labels, images, canvases, or videos to specific
positions on a SigPlot plot.  Annotations are placed in real plot coordinates and move
with the data when the plot is zoomed or panned.  They can also respond to hover and
click events.

## Adding Text Annotations

To annotate a plot, create an `AnnotationPlugin` instance, add it to the plot, and call
`add_annotation` with an object describing the position and content.  The `x` and `y`
values are in real plot units, and `value` is the text to display.

```javascript
var annot = new sigplot.plugins.AnnotationPlugin();
plot.add_plugin(annot);

annot.add_annotation({
    x: 256,
    y: 0.85,
    value: "Peak",
    color: "red",
    font: "bold 16px Arial"
});
```

```html
/*vue*/
<desc>
A sine wave with text annotations marking peaks and troughs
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

            var annot = new sigplot.plugins.AnnotationPlugin();
            plot.add_plugin(annot);

            // Mark near the first peak at sample 32 (sin peaks at PI/2)
            annot.add_annotation({
                x: 32,
                y: 0.85,
                value: "Peak",
                color: "lime",
                font: "bold 14px Arial"
            });
            // Mark near the first trough at sample 96 (sin troughs at 3*PI/2)
            annot.add_annotation({
                x: 96,
                y: -0.85,
                value: "Trough",
                color: "red",
                font: "bold 14px Arial"
            });
            // Mark near the second peak
            annot.add_annotation({
                x: 160,
                y: 0.85,
                value: "Peak",
                color: "lime",
                font: "bold 14px Arial"
            });
            // Mark near the second trough
            annot.add_annotation({
                x: 224,
                y: -0.85,
                value: "Trough",
                color: "red",
                font: "bold 14px Arial"
            });
        }
    }
</script>
```

## Annotations with Popups

Annotations can display a popup with additional detail when the user hovers over them.
Set the `popup` property to a string and the `highlight_color` property to change the
annotation color on hover.

```javascript
annot.add_annotation({
    x: 512,
    y: 0.75,
    value: "★",
    color: "yellow",
    font: "bold 20px Arial",
    highlight_color: "orange",
    popup: "This is a point of interest at sample 512"
});
```

```html
/*vue*/
<desc>
Annotations with popup text shown on hover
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
                data.push(Math.sin(2 * Math.PI * i / 128));
            }
            plot.overlay_array(data, {}, { name: "Sine Wave" });

            var annot = new sigplot.plugins.AnnotationPlugin();
            plot.add_plugin(annot);

            annot.add_annotation({
                x: 32,
                y: 0.85,
                value: "★ Peak 1",
                color: "yellow",
                font: "bold 16px Arial",
                highlight_color: "orange",
                popup: "First peak at sample 32\nAmplitude: 1.0"
            });
            annot.add_annotation({
                x: 160,
                y: 0.85,
                value: "★ Peak 2",
                color: "yellow",
                font: "bold 16px Arial",
                highlight_color: "orange",
                popup: "Second peak at sample 160\nAmplitude: 1.0"
            });
            annot.add_annotation({
                x: 512,
                y: 0.0,
                value: "★ Zero Crossing",
                color: "cyan",
                font: "bold 14px Arial",
                highlight_color: "white",
                popup: "Zero crossing at sample 512"
            });
        }
    }
</script>
```

## Clickable Annotations

Annotations can respond to click events via the `onclick` callback.  This is useful for
building interactive plots where clicking on a label opens details, navigates to another
view, or triggers an action.

```javascript
annot.add_annotation({
    x: 256,
    y: 0.85,
    value: "Click Me",
    color: "lime",
    font: "bold 16px Arial",
    onclick: function() {
        alert("You clicked the annotation at sample 256!");
    }
});
```

```html
/*vue*/
<desc>
Clickable annotations that display information when clicked
</desc>

<style>
    #plot3 {
    height: 400px;
    width: 100%;
    }
    #click-info {
    padding: 10px;
    font-family: monospace;
    font-size: 14px;
    color: #ccc;
    background: #333;
    margin-top: 5px;
    }
</style>

<template>
    <div>
        <div id='plot3'></div>
        <div id='click-info'>Click an annotation to see details</div>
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

            var annot = new sigplot.plugins.AnnotationPlugin();
            plot.add_plugin(annot);

            var labels = [
                { x: 32, y: 0.85, label: "Peak A", desc: "First peak — amplitude 1.0" },
                { x: 96, y: -0.85, label: "Trough A", desc: "First trough — amplitude -1.0" },
                { x: 160, y: 0.85, label: "Peak B", desc: "Second peak — amplitude 1.0" },
                { x: 224, y: -0.85, label: "Trough B", desc: "Second trough — amplitude -1.0" }
            ];

            labels.forEach(function(item) {
                annot.add_annotation({
                    x: item.x,
                    y: item.y,
                    value: item.label,
                    color: item.y > 0 ? "lime" : "red",
                    font: "bold 14px Arial",
                    highlight_color: "white",
                    popup: item.desc,
                    onclick: (function(info) {
                        return function() {
                            document.getElementById('click-info').textContent =
                                "Clicked: " + info.label + " at x=" + info.x +
                                " — " + info.desc;
                        };
                    })(item)
                });
            });
        }
    }
</script>
```
