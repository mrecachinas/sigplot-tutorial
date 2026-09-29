# Accordion Plugin

The `AccordionPlugin` adds a resizable band or region selection to your SigPlot plots.
Unlike paired sliders, an accordion is a single control with a center line and two edges
that can be dragged to adjust the width of the selection.  Accordions are commonly used
to select frequency bands, time windows, or amplitude ranges.

## Creating a Vertical Accordion

To add an accordion, create an `AccordionPlugin` instance and add it to the plot.  Use
`set_center` and `set_width` to position and size it in real units.  By default, the
accordion is vertical; set `shade_area: true` to shade the selected region.

```javascript
var accordion = new sigplot.plugins.AccordionPlugin({
    direction: "vertical",
    shade_area: true
});
plot.add_plugin(accordion);
accordion.set_center(500);
accordion.set_width(100);
```

```html
/*vue*/
<desc>
A sine wave with a vertical accordion selecting a frequency band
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
            plot.overlay_array(data, {}, { name: "Signal" });

            var accordion = new sigplot.plugins.AccordionPlugin({
                direction: "vertical",
                shade_area: true
            });
            plot.add_plugin(accordion);
            accordion.set_center(500);
            accordion.set_width(100);
        }
    }
</script>
```

## Horizontal Accordion

A horizontal accordion selects a range along the y-axis.  This is useful for marking
amplitude thresholds or selecting a value band on a plot.  Set the `direction` option
to `"horizontal"` and use `set_center` and `set_width` to control its position.

```javascript
var accordion = new sigplot.plugins.AccordionPlugin({
    direction: "horizontal",
    shade_area: true,
    draw_center_line: true,
    draw_edge_lines: true
});
plot.add_plugin(accordion);
accordion.set_center(0);
accordion.set_width(0.5);
```

```html
/*vue*/
<desc>
A sine wave with a horizontal accordion selecting an amplitude range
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
            plot.overlay_array(data, {}, { name: "Signal" });

            var accordion = new sigplot.plugins.AccordionPlugin({
                direction: "horizontal",
                shade_area: true,
                draw_center_line: true,
                draw_edge_lines: true
            });
            plot.add_plugin(accordion);
            accordion.set_center(0);
            accordion.set_width(0.5);
        }
    }
</script>
```

## Updating an Accordion from Controls

You can update an accordion programmatically with `set_center` and `set_width`.  This is
a reliable way to connect external controls to an accordion.  Programmatic changes emit
an `"accordiontag"` event with `center` and `width` fields.  The plugin also exposes
`prevent_move` and `prevent_resize` options when you want the accordion to be
display-only or only partially interactive.

```javascript
var accordion = new sigplot.plugins.AccordionPlugin({
    direction: "vertical",
    shade_area: true
});
plot.add_plugin(accordion);

accordion.addListener("accordiontag", function(evt) {
    if (evt.center === undefined || evt.width === undefined) return;
    document.getElementById('accordion-info').textContent =
        "Center: " + evt.center.toFixed(2) +
        ", Width: " + evt.width.toFixed(2);
});

accordion.set_center(512);
accordion.set_width(100);

document.getElementById('accordion-narrow').addEventListener('click', function() {
    accordion.set_width(50);
});
document.getElementById('accordion-wide').addEventListener('click', function() {
    accordion.set_width(200);
});
document.getElementById('accordion-center').addEventListener('click', function() {
    accordion.set_center(512);
});
```

```html
/*vue*/
<desc>
Accordion controlled by buttons outside the plot
</desc>

<style>
    #plot3 {
    height: 400px;
    width: 100%;
    }
    #accordion-info {
    padding: 10px;
    font-family: monospace;
    font-size: 14px;
    color: #ccc;
    background: #333;
    margin-top: 5px;
    }
    #accordion-controls {
    margin-top: 5px;
    }
    #accordion-controls button {
    margin-right: 5px;
    }
</style>

<template>
    <div>
        <div id='plot3'></div>
        <div id='accordion-controls'>
            <button id='accordion-narrow'>Narrow</button>
            <button id='accordion-wide'>Wide</button>
            <button id='accordion-center'>Center</button>
        </div>
        <div id='accordion-info'>Center: 512.00, Width: 100.00</div>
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
            plot.overlay_array(data, {}, { name: "Signal" });

            var accordion = new sigplot.plugins.AccordionPlugin({
                direction: "vertical",
                shade_area: true
            });
            plot.add_plugin(accordion);

            accordion.addListener("accordiontag", function(evt) {
                if (evt.center === undefined || evt.width === undefined) return;
                document.getElementById('accordion-info').textContent =
                    "Center: " + evt.center.toFixed(2) +
                    ", Width: " + evt.width.toFixed(2);
            });

            accordion.set_center(512);
            accordion.set_width(100);

            document.getElementById('accordion-narrow').addEventListener('click', function() {
                accordion.set_width(50);
            });
            document.getElementById('accordion-wide').addEventListener('click', function() {
                accordion.set_width(200);
            });
            document.getElementById('accordion-center').addEventListener('click', function() {
                accordion.set_center(512);
            });
        }
    }
</script>
```
