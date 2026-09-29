# Playback Controls Plugin

The `PlaybackControlsPlugin` adds a play/pause button to a SigPlot plot.  This is
especially useful for streaming or animated plots where you want to give the user
control over whether data continues to flow.  Clicking the button toggles between
`"playing"` and `"paused"` states.  The control starts in the `"paused"` state.

## Streaming Plot with Playback Controls

In this example we create a streaming pipe plot that pushes a new row of data at
regular intervals.  A `PlaybackControlsPlugin` is added so the user can pause and
resume the data stream.  We listen for the `"playbackevt"` event to know when the
state changes.

```javascript
var playback = new sigplot.plugins.PlaybackControlsPlugin({
    size: 30,
    strokeStyle: "white"
});
plot.add_plugin(playback);

var playing = false;
playback.addListener("playbackevt", function(evt) {
    playing = (evt.state === "playing");
});

var pipe = plot.overlay_pipe({ type: 2000, subsize: 1024 });
this.playbackInterval = setInterval(function() {
    if (!playing) return;
    var data = [];
    for (var i = 0; i < 1024; i++) {
        data.push(Math.random());
    }
    plot.push(pipe, data);
}, 100);
```

```html
/*vue*/
<desc>
A streaming raster plot with play/pause controls
</desc>

<style>
    #plot {
    height: 400px;
    width: 100%;
    }
    #playback-status {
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
        <div id='plot'></div>
        <div id='playback-status'>Status: paused — click the button on the plot to play</div>
    </div>
</template>

<script>
    export default {
        mounted() {
            var plot = new sigplot.Plot(document.getElementById('plot'), {
                autohide_readout: true,
                autohide_panbars: true,
                no_legend_button: true
            });

            var playback = new sigplot.plugins.PlaybackControlsPlugin({
                size: 30,
                strokeStyle: "white"
            });
            plot.add_plugin(playback);

            var playing = false;
            playback.addListener("playbackevt", function(evt) {
                playing = (evt.state === "playing");
                document.getElementById('playback-status').textContent =
                    "Status: " + evt.state;
            });

            var pipe = plot.overlay_pipe({ type: 2000, subsize: 1024 });
            this.playbackInterval = setInterval(function() {
                if (!playing) return;
                var data = [];
                for (var i = 0; i < 1024; i++) {
                    data.push(Math.random());
                }
                plot.push(pipe, data);
            }, 100);
        },
        beforeDestroy() {
            clearInterval(this.playbackInterval);
        }
    }
</script>
```

## Custom-Styled Playback Button

You can customize the appearance of the playback button by setting `size`, `strokeStyle`,
`fillStyle`, and `lineWidth`.  You can also position the button at a specific location
using the `position` option.

```javascript
var playback = new sigplot.plugins.PlaybackControlsPlugin({
    size: 40,
    strokeStyle: "cyan",
    fillStyle: "rgba(0, 255, 255, 0.2)",
    lineWidth: 3
});
plot.add_plugin(playback);
```

```html
/*vue*/
<desc>
A streaming plot with a custom-styled playback button
</desc>

<style>
    #plot2 {
    height: 400px;
    width: 100%;
    }
    #playback-status2 {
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
        <div id='playback-status2'>Status: paused</div>
    </div>
</template>

<script>
    export default {
        mounted() {
            var plot = new sigplot.Plot(document.getElementById('plot2'), {
                autohide_readout: true,
                autohide_panbars: true,
                no_legend_button: true
            });

            var playback = new sigplot.plugins.PlaybackControlsPlugin({
                size: 40,
                strokeStyle: "cyan",
                fillStyle: "rgba(0, 255, 255, 0.2)",
                lineWidth: 3
            });
            plot.add_plugin(playback);

            var playing = false;
            var phase = 0;
            playback.addListener("playbackevt", function(evt) {
                playing = (evt.state === "playing");
                document.getElementById('playback-status2').textContent =
                    "Status: " + evt.state;
            });

            var pipe = plot.overlay_pipe({ type: 2000, subsize: 512 });
            this.playbackInterval2 = setInterval(function() {
                if (!playing) return;
                var data = [];
                for (var i = 0; i < 512; i++) {
                    data.push(
                        Math.sin(2 * Math.PI * i / 64 + phase) +
                        (Math.random() - 0.5) * 0.5
                    );
                }
                phase += 0.1;
                plot.push(pipe, data);
            }, 100);
        },
        beforeDestroy() {
            clearInterval(this.playbackInterval2);
        }
    }
</script>
```
