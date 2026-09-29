# Streaming Line Plots

SigPlot supports real-time streaming data through the concept of a **pipe**.  A pipe is a
layer that you can continuously push new data into, causing the plot to update live.  This
is useful for displaying data from sensors, radios, or simulations in real time.

To create a pipe, use `overlay_pipe` which returns a layer UUID (the pipe handle).  You
then call `plot.push(layer, data)` to send new data into the pipe, and SigPlot will
redraw automatically.

```javascript
var layer = plot.overlay_pipe({
    xstart: 0,
    xdelta: 1
}, {
    framesize: 1024 // number of points per frame
});
```

The pipe header takes the same fields as an `overlay_array` header.  For 1D streaming
pipes, put the number of points per frame in the layer option `framesize`; setting
`subsize` greater than 1 creates a raster (type 2000) layer.

## Basic Streaming Sine Wave

In this first example, we create a pipe and use `setInterval` to push a phase-shifting sine
wave every 100ms.  Each push replaces the previous frame, so the plot shows a continuously
moving waveform.

```javascript
var layer = plot.overlay_pipe({
    xstart: 0,
    xdelta: 1
}, {
    framesize: 1024
});

var phase = 0;
setInterval(function() {
    var data = [];
    for (var i = 0; i < 1024; i++) {
        data.push(Math.sin(2 * Math.PI * i / 1024 + phase));
    }
    plot.push(layer, data);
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
            var layer = plot.overlay_pipe({
                xstart: 0,
                xdelta: 1
            }, {
                framesize: 1024
            });
            var phase = 0;
            this.interval = setInterval(function() {
                var data = [];
                for (var i = 0; i < 1024; i++) {
                    data.push(Math.sin(2 * Math.PI * i / 1024 + phase));
                }
                plot.push(layer, data);
                phase += 0.1;
            }, 100);
        },
        beforeDestroy() {
            clearInterval(this.interval);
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
    plot.push(layer, data);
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
            var layer = plot.overlay_pipe({
                xstart: 0,
                xdelta: 1
            }, {
                framesize: 1024
            });
            this.interval = setInterval(function() {
                var data = [];
                for (var i = 0; i < 1024; i++) {
                    data.push(Math.random() - 0.5);
                }
                plot.push(layer, data);
            }, 100);
        },
        beforeDestroy() {
            clearInterval(this.interval);
        }
    }
</script>
```

## Multiple Streaming Pipes

You can create multiple pipes on the same plot.  Each call to `overlay_pipe` returns a
separate layer UUID, and you push data to each pipe independently.  Here we show a sine
wave and a cosine wave streaming simultaneously.

```javascript
var layer1 = plot.overlay_pipe({ xstart: 0, xdelta: 1 }, { framesize: 1024 });
var layer2 = plot.overlay_pipe({ xstart: 0, xdelta: 1 }, { framesize: 1024 });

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
                xstart: 0,
                xdelta: 1
            }, {
                framesize: 1024
            });
            var layer2 = plot.overlay_pipe({
                xstart: 0,
                xdelta: 1
            }, {
                framesize: 1024
            });
            var phase = 0;
            this.interval = setInterval(function() {
                var sine = [], cosine = [];
                for (var i = 0; i < 1024; i++) {
                    sine.push(Math.sin(2 * Math.PI * i / 1024 + phase));
                    cosine.push(Math.cos(2 * Math.PI * i / 1024 + phase));
                }
                plot.push(layer1, sine);
                plot.push(layer2, cosine);
                phase += 0.1;
            }, 100);
        },
        beforeDestroy() {
            clearInterval(this.interval);
        }
    }
</script>
```
