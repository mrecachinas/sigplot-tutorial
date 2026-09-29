# Plotting Audio Buffers

SigPlot is well suited for visualizing audio data in real-time.  The Web Audio API
provides access to microphone input and audio file decoding, producing `Float32Array`
buffers that can be plotted directly with SigPlot.

## Web Audio API Basics

The Web Audio API uses an `AudioContext` to manage audio processing.  Audio data flows
through a graph of nodes — sources, processors, and destinations.  To visualize audio,
you tap into this graph and feed the sample buffers to SigPlot.

```javascript
var audioCtx = new (window.AudioContext || window.webkitAudioContext)();
var analyser = audioCtx.createAnalyser();
analyser.fftSize = 2048;
```

Modern browsers may start an `AudioContext` in the suspended state until the user
interacts with the page.  Create or resume the context from a click, tap, or keypress
before connecting live audio:

```javascript
button.addEventListener("click", function() {
    if (audioCtx.state === "suspended") {
        audioCtx.resume();
    }
});
```

## Plotting a Synthetic Audio Signal

Before dealing with real microphone input, let's generate a synthetic 440 Hz tone
(the standard A4 pitch) at a 44,100 Hz sample rate and plot a 50 ms window of it.
This demonstrates the waveform shape you would see from a real audio source.

```javascript
var sampleRate = 44100;
var duration = 0.05; // 50ms
var freq = 440; // A4
var npts = Math.floor(sampleRate * duration);
var data = [];
for (var i = 0; i < npts; i++) {
    data.push(Math.sin(2 * Math.PI * freq * i / sampleRate));
}
plot.overlay_array(data, {
    xstart: 0,
    xdelta: 1.0 / sampleRate,
    xunits: 1, // Time (sec)
    yunits: 20 // Amplitude
});
```

The `xdelta` of `1 / 44100` tells SigPlot that each sample is separated by one sample
period, so the x-axis displays time in seconds.

```html
/*vue*/
<desc>
Synthetic 440 Hz Tone (50 ms window)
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
            var sampleRate = 44100;
            var duration = 0.05;
            var freq = 440;
            var npts = Math.floor(sampleRate * duration);
            var data = [];
            for (var i = 0; i < npts; i++) {
                data.push(Math.sin(2 * Math.PI * freq * i / sampleRate));
            }
            plot.overlay_array(data, {
                xstart: 0,
                xdelta: 1.0 / sampleRate,
                xunits: 1,
                yunits: 20
            }, {
                name: "440 Hz Tone"
            });
        }
    }
</script>
```

## Plotting a Multi-Tone Signal

Real audio signals contain many frequencies.  Here we combine a 440 Hz tone with a
880 Hz harmonic to create a more complex waveform.

```javascript
for (var i = 0; i < npts; i++) {
    data.push(
        0.7 * Math.sin(2 * Math.PI * 440 * i / sampleRate) +
        0.3 * Math.sin(2 * Math.PI * 880 * i / sampleRate)
    );
}
```

```html
/*vue*/
<desc>
Multi-Tone Audio Signal (440 Hz + 880 Hz)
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
            var sampleRate = 44100;
            var duration = 0.05;
            var npts = Math.floor(sampleRate * duration);
            var data = [];
            for (var i = 0; i < npts; i++) {
                data.push(
                    0.7 * Math.sin(2 * Math.PI * 440 * i / sampleRate) +
                    0.3 * Math.sin(2 * Math.PI * 880 * i / sampleRate)
                );
            }
            plot.overlay_array(data, {
                xstart: 0,
                xdelta: 1.0 / sampleRate,
                xunits: 1,
                yunits: 20
            }, {
                name: "440 Hz + 880 Hz",
                color: "orange"
            });
        }
    }
</script>
```

## Streaming Audio with overlay_pipe

For real-time audio visualization, you need to continuously push new buffers into
SigPlot.  The `overlay_pipe` method creates a streaming layer that accepts new data
as it arrives.  This is ideal for microphone input or live audio streams.

First, create a pipe with parameters matching your audio source:

```javascript
var pipe = plot.overlay_pipe({
    xstart: 0,
    xdelta: 1.0 / 44100,
    xunits: 1,        // Time (sec)
    yunits: 20        // Amplitude
}, {
    framesize: 2048   // samples shown in the line plot
});
```

Then push data into the pipe whenever a new audio buffer is available:

```javascript
plot.push(pipe, data);
```

Below is a simulation that generates and pushes new buffers on a timer, mimicking
the behavior of a real audio source.  Each buffer contains a 440 Hz tone with added
noise.

```html
/*vue*/
<desc>
Streaming Audio Pipe (Simulated)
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
            var sampleRate = 44100;
            var bufferSize = 2048;
            var freq = 440;
            var pipe = plot.overlay_pipe({
                xstart: 0,
                xdelta: 1.0 / sampleRate,
                xunits: 1,
                yunits: 20
            }, {
                name: "Live Audio",
                framesize: bufferSize
            });
            var phase = 0;
            this.audioInterval = setInterval(function() {
                var data = new Float32Array(bufferSize);
                for (var i = 0; i < bufferSize; i++) {
                    data[i] = Math.sin(2 * Math.PI * freq * (phase + i) / sampleRate);
                    data[i] += (Math.random() - 0.5) * 0.1;
                }
                phase += bufferSize;
                plot.push(pipe, data);
            }, Math.floor(1000 * bufferSize / sampleRate));
        },
        beforeDestroy() {
            clearInterval(this.audioInterval);
        }
    }
</script>
```

## Connecting to the Web Audio API

In a real application, you would connect SigPlot to actual audio hardware.  There are
two common approaches:

### Using ScriptProcessorNode (deprecated but widely supported)

```javascript
var audioCtx = new (window.AudioContext || window.webkitAudioContext)();

navigator.mediaDevices.getUserMedia({ audio: true }).then(function(stream) {
    var source = audioCtx.createMediaStreamSource(stream);
    var processor = audioCtx.createScriptProcessor(2048, 1, 1);

    var pipe = plot.overlay_pipe({
        xstart: 0,
        xdelta: 1.0 / audioCtx.sampleRate,
        xunits: 1,
        yunits: 20
    }, {
        framesize: 2048
    });

    processor.onaudioprocess = function(event) {
        var audioData = event.inputBuffer.getChannelData(0);
        plot.push(pipe, audioData);
    };

    source.connect(processor);
    processor.connect(audioCtx.destination);
});
```

### Using AnalyserNode for Frequency Domain

The `AnalyserNode` provides frequency-domain data via FFT, which is useful for
spectrum displays:

```javascript
var analyser = audioCtx.createAnalyser();
analyser.fftSize = 2048;
source.connect(analyser);

var pipe = plot.overlay_pipe({
    xstart: 0,
    xdelta: audioCtx.sampleRate / analyser.fftSize,
    xunits: 3 // Frequency (Hz)
}, {
    framesize: analyser.frequencyBinCount
});

var dataArray = new Float32Array(analyser.frequencyBinCount);
function draw() {
    analyser.getFloatFrequencyData(dataArray);
    plot.push(pipe, dataArray);
    requestAnimationFrame(draw);
}
draw();
```

> **Note:** The examples above require microphone access and will prompt the user
> for permission.  They cannot run inside this documentation but serve as templates
> for your own applications.
