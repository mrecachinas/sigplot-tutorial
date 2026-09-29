# Mouse Events

SigPlot provides a powerful event system that allows you to respond to mouse interactions
on the plot.  You can listen for clicks, mouse movement, and other events using the
`addListener` method.

## Listening for Clicks with `mtag`

The most common mouse event is `mtag`, which fires when the user clicks on the plot.  The
event callback receives an object with both real-world coordinates (`x`, `y`) and pixel
coordinates (`xpos`, `ypos`).

```javascript
plot.addListener("mtag", function(evt) {
    console.log("Clicked at x=" + evt.x + ", y=" + evt.y);
    console.log("Pixel position: " + evt.xpos + ", " + evt.ypos);
});
```

In this first example, we plot a sine wave and display the clicked coordinates in a
status area below the plot.  Try clicking on different parts of the plot.

```html
/*vue*/
<desc>
Click on the plot to see real-world coordinates
</desc>

<style>
    #plot {
    height: 400px;
    width: 100%;
    }
    #info {
    padding: 10px;
    font-family: monospace;
    background: #f4f4f4;
    border: 1px solid #ddd;
    margin-top: 5px;
    }
</style>

<template>
    <div>
        <div id='plot'></div>
        <div id='info'>Click on the plot to see coordinates</div>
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
                data.push(Math.sin(i * 0.01 * Math.PI));
            }
            plot.overlay_array(data, {
                xunits: "Time",
                yunits: "Amplitude"
            }, {
                name: "Sine Wave"
            });
            plot.addListener("mtag", function(evt) {
                var el = document.getElementById('info');
                el.innerHTML = "Clicked at x=" + evt.x.toFixed(4) +
                    ", y=" + evt.y.toFixed(4) +
                    " (pixel: " + evt.xpos + ", " + evt.ypos + ")";
            });
        }
    }
</script>
```

## Real-Time Mouse Tracking with `mmove`

The `mmove` event fires continuously as the mouse moves over the plot.  This is useful
for building real-time coordinate displays or crosshair-style overlays.

```javascript
plot.addListener("mmove", function(evt) {
    // evt.x and evt.y are real-world coordinates
    // evt.xpos and evt.ypos are pixel coordinates
});
```

In this example, the status area updates in real time as you move the mouse.

```html
/*vue*/
<desc>
Move the mouse over the plot to track coordinates in real time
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
        <div id='info2'>Move the mouse over the plot</div>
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
                data.push(Math.sin(i * 0.01 * Math.PI) + 0.5 * Math.sin(i * 0.03 * Math.PI));
            }
            plot.overlay_array(data, {
                xunits: "Time",
                yunits: "Amplitude"
            }, {
                name: "Composite Signal"
            });
            plot.addListener("mmove", function(evt) {
                var el = document.getElementById('info2');
                el.innerHTML = "Real: x=" + evt.x.toFixed(4) + ", y=" + evt.y.toFixed(4) +
                    " | Pixel: x=" + evt.xpos + ", y=" + evt.ypos;
            });
        }
    }
</script>
```

## Marking Points on Click

You can combine mouse events with plot operations to create interactive experiences.
In this example, each time you click on the plot, a new annotation layer is added
at that position, visually marking where you clicked.  We use `overlay_array` to add a
short vertical impulse at each clicked x-position.

```javascript
plot.addListener("mtag", function(evt) {
    // Add a vertical marker at the clicked x position
    plot.overlay_array([evt.y], {
        xstart: evt.x,
        xdelta: 1
    }, {
        color: "red",
        symbol: 6,
        radius: 5,
        name: "Marker"
    });
});
```

```html
/*vue*/
<desc>
Click on the plot to place markers at those positions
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
        <div id='info3'>Click on the plot to add markers</div>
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
                data.push(Math.sin(i * 0.02 * Math.PI));
            }
            plot.overlay_array(data, {
                xunits: "Time",
                yunits: "Amplitude"
            }, {
                name: "Signal"
            });
            var markerCount = 0;
            plot.addListener("mtag", function(evt) {
                markerCount++;
                plot.overlay_array([evt.y], {
                    xstart: evt.x,
                    xdelta: 1
                }, {
                    color: "red",
                    symbol: 6,
                    radius: 5,
                    name: "Marker " + markerCount
                });
                var el = document.getElementById('info3');
                el.innerHTML = "Placed marker " + markerCount +
                    " at x=" + evt.x.toFixed(4) + ", y=" + evt.y.toFixed(4);
            });
        }
    }
</script>
```

## Removing Listeners

When you no longer need to listen for an event, you can remove the listener with
`removeListener`.  Be sure to keep a reference to the callback function so you can
pass it to `removeListener`.

```javascript
var myCallback = function(evt) {
    console.log("Clicked at x=" + evt.x);
};

// Add the listener
plot.addListener("mtag", myCallback);

// Later, remove it
plot.removeListener("mtag", myCallback);
```

## Event Reference

| Event        | Description                                    |
|--------------|------------------------------------------------|
| `mtag`       | Fired for mouse-tag actions (by default, a left click; select rubberboxes also include `w`, `h`, `wpxl`, and `hpxl`) |
| `mmove`      | Fired as the mouse moves over the plot         |
| `mdown`      | Fired when a mouse button is pressed           |
| `mup`        | Fired when a mouse button is released          |
| `mclick`     | Fired after a click-style `mtag` action        |
| `zoom`       | Fired after zooming; includes `xmin`, `xmax`, `ymin`, `ymax`, `level`, and `inContinuousZoom` |
| `unzoom`     | Fired after unzooming; includes `xmin`, `xmax`, `ymin`, `ymax`, and `level` |
| `showmenu`   | Fired before the SigPlot menu is shown (middle-click or `M`) or for custom menus when `nomenu` is enabled |
| `sigplotexit`| Fired by the built-in menu's **Exit** item      |
