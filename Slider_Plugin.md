# Slider Plugin

The `SliderPlugin` adds interactive line markers to your SigPlot plots. Sliders can be
dragged by the user to select specific values along the x or y axis.  They are commonly
used to mark frequencies, time positions, or threshold levels.

## Creating a Basic Slider

To add a slider to a plot, create a `SliderPlugin` instance and add it to the plot using
`add_plugin`.  By default, sliders are vertical (i.e. they mark a position along the x-axis).
Use `set_position` to place the slider at a specific value in real units.

```javascript
var slider = new sigplot.plugins.SliderPlugin({
    direction: "vertical",
    name: "Marker"
});
plot.add_plugin(slider);
slider.set_position(512);
```

```html
/*vue*/
<desc>
A sine wave with a vertical slider positioned at sample 512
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

            var slider = new sigplot.plugins.SliderPlugin({
                direction: "vertical",
                name: "Marker"
            });
            plot.add_plugin(slider);
            slider.set_position(512);
        }
    }
</script>
```

## Listening for Slider Events

You can listen for the `"slidertag"` event, which fires when the slider is moved
programmatically or when the user releases it at a new position.  The callback receives
an event object with `.position` in real units and `.location` in pixels.  This is useful
for displaying the selected position in a separate element.

```javascript
slider.addListener("slidertag", function(evt) {
    document.getElementById('info').textContent =
        "Position: x=" + evt.position.toFixed(2);
});
```

```html
/*vue*/
<desc>
Slider with event listener that displays position below the plot
</desc>

<style>
    #plot2 {
    height: 400px;
    width: 100%;
    }
    #info {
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
        <div id='plot2'></div>
        <div id='info'>Drag the slider to see its position</div>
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

            var slider = new sigplot.plugins.SliderPlugin({
                direction: "vertical",
                name: "Marker"
            });
            plot.add_plugin(slider);
            slider.set_position(256);

            slider.addListener("slidertag", function(evt) {
                document.getElementById('info').textContent =
                    "Position: x=" + evt.position.toFixed(2);
            });
        }
    }
</script>
```

## Paired Sliders for Range Selection

Two sliders can be paired together using the `pair` method.  This is useful for selecting
a range along the x-axis—for example, marking the start and end of a region of interest.
When a paired slider is highlighted or dragged, SigPlot draws a dashed distance indicator
between the two sliders.

```javascript
var sliderLeft = new sigplot.plugins.SliderPlugin({
    direction: "vertical",
    name: "Start"
});
var sliderRight = new sigplot.plugins.SliderPlugin({
    direction: "vertical",
    name: "End"
});
plot.add_plugin(sliderLeft);
plot.add_plugin(sliderRight);

sliderLeft.set_position(300);
sliderRight.set_position(700);
sliderLeft.pair(sliderRight);
```

```html
/*vue*/
<desc>
Two paired sliders selecting a range on a sine wave
</desc>

<style>
    #plot3 {
    height: 400px;
    width: 100%;
    }
    #range-info {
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
        <div id='range-info'>Drag either slider to adjust the range</div>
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

            var sliderLeft = new sigplot.plugins.SliderPlugin({
                direction: "vertical",
                name: "Start"
            });
            var sliderRight = new sigplot.plugins.SliderPlugin({
                direction: "vertical",
                name: "End"
            });
            plot.add_plugin(sliderLeft);
            plot.add_plugin(sliderRight);

            sliderLeft.set_position(300);
            sliderRight.set_position(700);
            sliderLeft.pair(sliderRight);

            function updateRange() {
                var left = sliderLeft.get_position();
                var right = sliderRight.get_position();
                document.getElementById('range-info').textContent =
                    "Range: " + left.toFixed(2) + " — " + right.toFixed(2) +
                    " (width: " + Math.abs(right - left).toFixed(2) + ")";
            }

            sliderLeft.addListener("slidertag", updateRange);
            sliderRight.addListener("slidertag", updateRange);
        }
    }
</script>
```
