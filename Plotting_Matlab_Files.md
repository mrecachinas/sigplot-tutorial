# Plotting MATLAB Files

SigPlot has limited native support for `.mat` files, and there are several
straightforward alternatives for getting MATLAB data into SigPlot.  This tutorial
covers the most common approaches.

## Native `.mat` Loading

SigPlot's bundled reader can load simple MATLAB v5 `.mat` files directly from a URL
with `overlay_href`.  The reader is intended for one-dimensional numeric arrays; it
does not handle MATLAB v7.3/HDF5 files or preserve MATLAB axis metadata.

```javascript
plot.overlay_href("signal.mat");
```

For multidimensional arrays, compressed files, v7.3 files, or data that needs explicit
sample spacing and units, export to JSON, raw binary, or BLUE instead.

## Approach 1: Export Data as JSON from MATLAB

The simplest approach is to export your data as JSON in MATLAB and then load it in
JavaScript.

In MATLAB:
```matlab
x = linspace(0, 2*pi, 256);
y = sin(x) .* exp(-x/5);
json_str = jsonencode(y);
fid = fopen('signal.json', 'w');
fprintf(fid, '%s', json_str);
fclose(fid);
```

In JavaScript, you would fetch and parse the JSON, then pass the array to SigPlot.
Below we simulate this by using inline data that represents the output of
`jsonencode()`.

```javascript
// Data that would come from MATLAB's jsonencode()
var matlabData = [...]; // array of numbers
plot.overlay_array(matlabData, {
    xstart: 0,
    xdelta: 2 * Math.PI / 256,
    yunits: 20
});
```

```html
/*vue*/
<desc>
Simulated MATLAB JSON Export (Damped Sine)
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
            // Simulate data from MATLAB: y = sin(x) .* exp(-x/5)
            var npts = 256;
            var xdelta = 2 * Math.PI / npts;
            var data = [];
            for (var i = 0; i < npts; i++) {
                var x = i * xdelta;
                data.push(Math.sin(x) * Math.exp(-x / 5));
            }
            plot.overlay_array(data, {
                xstart: 0,
                xdelta: xdelta,
                yunits: 20
            }, {
                name: "Damped Sine (from MATLAB)"
            });
        }
    }
</script>
```

## Fetching a JSON File at Runtime

In a real application, you would fetch the JSON file from your server:

```javascript
fetch("signal.json")
    .then(function(response) { return response.json(); })
    .then(function(data) {
        plot.overlay_array(data, {
            xstart: 0,
            xdelta: 0.001
        });
    });
```

## Approach 2: Export as Raw Binary from MATLAB

For large datasets, binary files are more efficient than JSON.  In MATLAB, you can
write raw binary data:

```matlab
y = sin(linspace(0, 4*pi, 1024));
fid = fopen('signal.raw', 'w');
fwrite(fid, y, 'float32');
fclose(fid);
```

Then load the binary file in SigPlot by fetching the bytes, creating a typed array,
and passing the matching format in the `overlay_array` header overrides.

```javascript
fetch("signal.raw")
    .then(function(response) { return response.arrayBuffer(); })
    .then(function(buffer) {
        var data = new Float32Array(buffer);
        plot.overlay_array(data, {
            format: "SF", // Scalar Float (32-bit)
            xstart: 0,
            xdelta: 4 * Math.PI / 1024,
            yunits: 20
        });
    });
```

Below we simulate this result using `overlay_array`:

```html
/*vue*/
<desc>
Simulated MATLAB Raw Binary Export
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
            // Simulate: y = sin(linspace(0, 4*pi, 1024))
            var npts = 1024;
            var data = new Float32Array(npts);
            for (var i = 0; i < npts; i++) {
                data[i] = Math.sin(4 * Math.PI * i / npts);
            }
            plot.overlay_array(data, {
                format: "SF",
                xstart: 0,
                xdelta: 4 * Math.PI / npts,
                yunits: 20
            }, {
                name: "Sine Wave (raw binary)",
                color: "green"
            });
        }
    }
</script>
```

## Approach 3: Convert .mat to BLUE Format

The BLUE (or Platinum) file format is natively supported by SigPlot.  If you have
access to the MIDAS toolset or compatible utilities, you can convert `.mat` files to
BLUE format.

In MATLAB with the appropriate toolbox:
```matlab
% Using MIDAS M-file utilities
y = sin(linspace(0, 2*pi, 512));
write_bluefile('signal.tmp', y, 'xdelta', 0.001, 'xstart', 0);
```

Once converted, loading in SigPlot is straightforward because BLUE files contain
their own header metadata:

```javascript
plot.overlay_href("signal.tmp");
```

## Plotting Multiple MATLAB Variables

A common MATLAB workflow involves exporting multiple variables.  You can overlay them
on the same SigPlot instance to compare signals.

```javascript
plot.overlay_array(signal1, { xstart: 0, xdelta: 0.001, yunits: 20 }, { name: "Channel 1", color: "red" });
plot.overlay_array(signal2, { xstart: 0, xdelta: 0.001, yunits: 20 }, { name: "Channel 2", color: "blue" });
```

```html
/*vue*/
<desc>
Multiple MATLAB Signals Overlaid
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
            var npts = 512;
            var xdelta = 2 * Math.PI / npts;
            var signal1 = [];
            var signal2 = [];
            for (var i = 0; i < npts; i++) {
                var x = i * xdelta;
                signal1.push(Math.sin(x));
                signal2.push(Math.cos(x) * 0.8);
            }
            plot.overlay_array(signal1, {
                xstart: 0,
                xdelta: xdelta,
                yunits: 20
            }, {
                name: "Channel 1 (sin)",
                color: "red"
            });
            plot.overlay_array(signal2, {
                xstart: 0,
                xdelta: xdelta,
                yunits: 20
            }, {
                name: "Channel 2 (cos)",
                color: "blue"
            });
        }
    }
</script>
```

## Summary of Approaches

| Approach | MATLAB Command | JavaScript Load Method | Best For |
|---|---|---|---|
| Native `.mat` | Save a simple 1D v5 `.mat` file | `overlay_href()` | Simple 1D numeric arrays |
| JSON export | `jsonencode()` + `fprintf()` | `fetch()` → `overlay_array()` | Small to medium datasets |
| Raw binary | `fwrite(fid, y, 'float32')` | `fetch()` → typed array → `overlay_array()` | Large datasets |
| BLUE conversion | `write_bluefile()` | `overlay_href()` | Full metadata preservation |
