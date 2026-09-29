# Basic I/Q Plots

I/Q (In-phase/Quadrature) data is a common representation of complex signals used in
signal processing and software-defined radio.  The data consists of interleaved real (I)
and imaginary (Q) pairs: `[I0, Q0, I1, Q1, I2, Q2, ...]`.  A complex sinusoid, for example,
is represented as cosine values for the I component and sine values for the Q component.

To plot I/Q data in SigPlot, you use `overlay_array` with the `format` field set to `"CF"`
(complex float) in the data header.  This tells SigPlot that the array contains interleaved
I,Q pairs.

First, let's generate a simple complex sinusoid:

```javascript
var data = [];
var npts = 1024;
var freq = 0.1;
for (var i = 0; i < npts; i++) {
    data.push(Math.cos(2 * Math.PI * freq * i)); // real/I
    data.push(Math.sin(2 * Math.PI * freq * i)); // imaginary/Q
}
```

By default, SigPlot starts in Real (`cmode: 3`) mode, even for complex data.  The
`cmode` plot option controls how complex data is displayed:

| cmode | Display Mode |
|-------|-------------|
| 1 | Magnitude (Mag) |
| 2 | Phase |
| 3 | Real |
| 4 | Imaginary |
| 5 | Imaginary vs Real |
| 6 | Magnitude (10·log10) |
| 7 | Magnitude (20·log10) |

Here is our complex sinusoid plotted as magnitude by explicitly setting `cmode: 1`
(the string alias `"MA"` also works):

```html
/*vue*/
<desc>
I/Q Data - Magnitude (cmode 1)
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
                legend: true,
                cmode: 1,
                ymin: 0,
                ymax: 2
            });
            var data = [];
            var npts = 1024;
            var freq = 0.1;
            for (var i = 0; i < npts; i++) {
                data.push(Math.cos(2 * Math.PI * freq * i)); // I
                data.push(Math.sin(2 * Math.PI * freq * i)); // Q
            }
            plot.overlay_array(data, {
                format: "CF",
                xdelta: 1
            });
        }
    }
</script>
```

Since our signal is a pure complex sinusoid with unit amplitude, the magnitude is a constant
value of 1.0 across all samples.  To see the actual waveform shape, we can use `cmode: 3`
(or the string alias `"RE"`) to display just the real (I) part of the data.

```javascript
var plot = new sigplot.Plot(document.getElementById('plot2'), {
    autohide_readout: true,
    autohide_panbars: true,
    no_legend_button: true,
    legend: true,
    cmode: 3 // display real part
});
```

```html
/*vue*/
<desc>
I/Q Data - Real Part (cmode 3)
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
                legend: true,
                cmode: 3
            });
            var data = [];
            var npts = 1024;
            var freq = 0.1;
            for (var i = 0; i < npts; i++) {
                data.push(Math.cos(2 * Math.PI * freq * i)); // I
                data.push(Math.sin(2 * Math.PI * freq * i)); // Q
            }
            plot.overlay_array(data, {
                format: "CF",
                xdelta: 1
            });
        }
    }
</script>
```

Now you can see the cosine waveform of the real component.

Finally, `cmode: 5` (or the string alias `"IR"`) plots Imaginary vs Real, which produces a constellation-like display.
For a pure complex sinusoid, this traces out a circle.  This view is commonly used in
communications to visualize signal modulation (e.g., QPSK, QAM constellations).

```javascript
var plot = new sigplot.Plot(document.getElementById('plot3'), {
    autohide_readout: true,
    autohide_panbars: true,
    no_legend_button: true,
    legend: true,
    cmode: 5 // Imaginary vs Real
});
```

```html
/*vue*/
<desc>
I/Q Data - Imaginary vs Real (cmode 5)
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
                legend: true,
                cmode: 5
            });
            var data = [];
            var npts = 1024;
            var freq = 0.1;
            for (var i = 0; i < npts; i++) {
                data.push(Math.cos(2 * Math.PI * freq * i)); // I
                data.push(Math.sin(2 * Math.PI * freq * i)); // Q
            }
            plot.overlay_array(data, {
                format: "CF",
                xdelta: 1
            });
        }
    }
</script>
```
