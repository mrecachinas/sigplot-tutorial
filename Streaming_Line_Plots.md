# Streaming Line Plots

SigPlot supports real-time streaming data through the concept of a **pipe**.  A pipe is a
layer that you can continuously push new data into, causing the plot to update live.  This
is useful for displaying data from sensors, radios, or simulations in real time.

To create a pipe, use `overlay_pipe` which returns a layer index (the pipe handle).  You
then call `plot.push(layerIndex, data)` to send new data into the pipe, and SigPlot will
redraw automatically.

```javascript
var layerIndex = plot.overlay_pipe({
    type: 1000,   // 1D data (line plot)
    subsize: 1024, // number of points per frame
    xstart: 0,
    xdelta: 1
});
```

The pipe header takes the same fields as an `overlay_array` header.  The `type` field is set
to `1000` to indicate 1D data (a line plot), and `subsize` specifies how many points are in
each frame of data pushed to the pipe.

## Basic Streaming Sine Wave

In this first example, we create a pipe and use `setInterval` to push a phase-shifting sine
wave every 100ms.  Each push replaces the previous frame, so the plot shows a continuously
moving waveform.

```javascript
var layerIndex = plot.overlay_pipe({
    type: 1000,
    subsize: 1024,
    xstart: 0,
    xdelta: 1
});

var phase = 0;
setInterval(function() {
    var data = [];
    for (var i = 0; i < 1024; i++) {
        data.push(Math.sin(2 * Math.PI * i / 1024 + phase));
    }
    plot.push(layerIndex, data);
    phase += 0.1;
}, 100);
```

```html
/*vue*/
<desc>
Streaming Line Plot - Phase-Shifting Sine Wave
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
            var layerIndex = plot.overlay_pipe({
                type: 1000,
                subsize: 1024,
                xstart: 0,
                xdelta: 1
            });
            var phase = 0;
            setInterval(function() {
                var data = [];
                for (var i = 0; i < 1024; i++) {
                    data.push(Math.sin(2 * Math.PI * i / 1024 + phase));
                }
                plot.push(layerIndex, data);
                phase += 0.1;
            }, 100);
        }
    }
</script>
```

## Streaming Noise

This example pushes random noise into the pipe every 100ms.  Each frame is entirely new
random data, simulating a live noise signal.

```javascript
setInterval(function() {
    var data = [];
    for (var i = 0; i < 1024; i++) {
        data.push(Math.random() - 0.5);
    }
    plot.push(layerIndex, data);
}, 100);
```

```html
/*vue*/
<desc>
Streaming Line Plot - Random Noise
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
            var layerIndex = plot.overlay_pipe({
                type: 1000,
                subsize: 1024,
                xstart: 0,
                xdelta: 1
            });
            setInterval(function() {
                var data = [];
                for (var i = 0; i < 1024; i++) {
                    data.push(Math.random() - 0.5);
                }
                plot.push(layerIndex, data);
            }, 100);
        }
    }
</script>
```

## Multiple Streaming Pipes

You can create multiple pipes on the same plot.  Each call to `overlay_pipe` returns a
separate layer index, and you push data to each pipe independently.  Here we show a sine
wave and a cosine wave streaming simultaneously.

```javascript
var layer1 = plot.overlay_pipe({
    type: 1000, subsize: 1024, xstart: 0, xdelta: 1
});
var layer2 = plot.overlay_pipe({
    type: 1000, subsize: 1024, xstart: 0, xdelta: 1
});

var phase = 0;
setInterval(function() {
    var sine = [], cosine = [];
    for (var i = 0; i < 1024; i++) {
        sine.push(Math.sin(2 * Math.PI * i / 1024 + phase));
        cosine.push(Math.cos(2 * Math.PI * i / 1024 + phase));
    }
    plot.push(layer1, sine);
    plot.push(layer2, cosine);
    phase += 0.1;
}, 100);
```

```html
/*vue*/
<desc>
Streaming Line Plot - Multiple Pipes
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
            var layer1 = plot.overlay_pipe({
                type: 1000,
                subsize: 1024,
                xstart: 0,
                xdelta: 1
            });
            var layer2 = plot.overlay_pipe({
                type: 1000,
                subsize: 1024,
                xstart: 0,
                xdelta: 1
            });
            var phase = 0;
            setInterval(function() {
                var sine = [], cosine = [];
                for (var i = 0; i < 1024; i++) {
                    sine.push(Math.sin(2 * Math.PI * i / 1024 + phase));
                    cosine.push(Math.cos(2 * Math.PI * i / 1024 + phase));
                }
                plot.push(layer1, sine);
                plot.push(layer2, cosine);
                phase += 0.1;
            }, 100);
        }
    }
</script>
```
