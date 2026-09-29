# Plotting Raw Files

Raw binary files contain only data — no header, no metadata.  To plot a raw file in
SigPlot, you must tell it the data format, sample spacing, and any other parameters
that would normally come from a file header.

## Loading a Raw File with Fetch

Raw files have no BLUE header, so fetch the bytes, create the matching typed array,
and pass it to `overlay_array` with the header values SigPlot needs:

```javascript
fetch("path/to/raw_data.bin")
    .then(function(response) { return response.arrayBuffer(); })
    .then(function(buffer) {
        var data = new Float32Array(buffer);
        plot.overlay_array(data, {
            format: "SF",  // Scalar Float (32-bit)
            xstart: 0,
            xdelta: 0.001, // 1 ms between samples
            xunits: 1,
            yunits: 20
        });
    });
```

Use `overlay_href` for BLUE files, not raw files; non-`.mat` URLs are parsed as BLUE
headers.

## Plotting a Simulated Raw File

Below we generate a test signal — a noisy sine wave — and plot it using `overlay_array`.
This is equivalent to what you would see after loading a raw binary file containing
32-bit float samples.

```javascript
var npts = 2048;
var data = new Float32Array(npts);
for (var i = 0; i < npts; i++) {
    data[i] = Math.sin(2 * Math.PI * 10 * i / npts);
    data[i] += (Math.random() - 0.5) * 0.3;
}
plot.overlay_array(data, {
    format: "SF",
    xstart: 0,
    xdelta: 0.001,
    xunits: 1,
    yunits: 20
});
```

```html
/*vue*/
<desc>
Simulated Raw Float Data (Noisy Sine)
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
            var npts = 2048;
            var data = new Float32Array(npts);
            for (var i = 0; i < npts; i++) {
                data[i] = Math.sin(2 * Math.PI * 10 * i / npts);
                data[i] += (Math.random() - 0.5) * 0.3;
            }
            plot.overlay_array(data, {
                format: "SF",
                xstart: 0,
                xdelta: 0.001,
                xunits: 1,
                yunits: 20
            }, {
                name: "Raw Float Signal"
            });
        }
    }
</script>
```

## Loading Raw Data with the Fetch API

If you have a raw binary file on a server, you can use the Fetch API to download it
as an `ArrayBuffer`, create the appropriate typed array, and then pass it to SigPlot.
This gives you full control over how the binary data is interpreted.

```javascript
fetch("data.bin")
    .then(function(response) { return response.arrayBuffer(); })
    .then(function(buffer) {
        var data = new Float32Array(buffer);
        plot.overlay_array(data, {
            format: "SF",
            xstart: 0,
            xdelta: 0.001,
            xunits: 1,
            yunits: 20
        });
    });
```

For different data types, use the corresponding typed array and format code:

```javascript
// 64-bit double
var data = new Float64Array(buffer);

// 16-bit signed integer
var data = new Int16Array(buffer);

// 8-bit signed byte
var data = new Int8Array(buffer);
```

Below we simulate a Fetch-based workflow by building a `Float32Array` from scratch
and plotting it:

```html
/*vue*/
<desc>
Simulated Fetch + ArrayBuffer Workflow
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
            // Simulate: create an ArrayBuffer as if fetched from a server
            var npts = 1024;
            var buffer = new ArrayBuffer(npts * 4); // 4 bytes per float32
            var view = new Float32Array(buffer);
            for (var i = 0; i < npts; i++) {
                var t = i / npts;
                view[i] = Math.sin(2 * Math.PI * 8 * t) * Math.exp(-3 * t);
            }
            // Plot the data as if it came from fetch().arrayBuffer()
            var data = new Float32Array(buffer);
            plot.overlay_array(data, {
                format: "SF",
                xstart: 0,
                xdelta: 1.0 / npts,
                xunits: 1,
                yunits: 20
            }, {
                name: "Fetched Signal",
                color: "lime"
            });
        }
    }
</script>
```

## Comparing Different Data Types

When a raw file uses integer or byte formats, the sample values may need scaling.
The choice of format affects both precision and file size.

```html
/*vue*/
<desc>
Comparing Float vs Integer Representations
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
            var npts = 256;
            var floatData = new Float32Array(npts);
            var intData = new Float32Array(npts);
            for (var i = 0; i < npts; i++) {
                var t = i / npts;
                var val = Math.sin(2 * Math.PI * 5 * t);
                floatData[i] = val;
                // Simulate 8-bit quantization: scale to 0-255 then back
                intData[i] = (Math.round((val + 1) * 127.5) / 127.5) - 1;
            }
            plot.overlay_array(floatData, {
                xstart: 0,
                xdelta: 1.0 / npts,
                xunits: 1,
                yunits: 20
            }, {
                name: "Float32 (SF)",
                color: "cyan"
            });
            plot.overlay_array(intData, {
                xstart: 0,
                xdelta: 1.0 / npts,
                xunits: 1,
                yunits: 20
            }, {
                name: "8-bit Quantized (SB)",
                color: "orange"
            });
        }
    }
</script>
```

## Format Codes Reference

When using `overlay_array` with raw typed arrays, specify the matching `format` in the
header overrides when you need SigPlot's header to reflect the source data type:

| Format Code | Description | Typed Array | Bytes per Element |
|---|---|---|---|
| SB | Scalar Byte (8-bit signed) | `Int8Array` | 1 |
| SI | Scalar Integer (16-bit signed) | `Int16Array` | 2 |
| SL | Scalar Long (32-bit signed int) | `Int32Array` | 4 |
| SF | Scalar Float (32-bit) | `Float32Array` | 4 |
| SD | Scalar Double (64-bit) | `Float64Array` | 8 |
| CF | Complex Float (32-bit per component) | `Float32Array` (interleaved I/Q) | 8 |
| CD | Complex Double (64-bit per component) | `Float64Array` (interleaved I/Q) | 16 |

## Byte Order and Endianness

Raw binary files may use either big-endian or little-endian byte order.  By default,
SigPlot assumes the system's native byte order for raw files.

If your file uses a different byte order, you can use a `DataView` to read the data
with explicit endianness before passing it to SigPlot:

```javascript
fetch("big_endian_data.bin")
    .then(function(response) { return response.arrayBuffer(); })
    .then(function(buffer) {
        var view = new DataView(buffer);
        var npts = buffer.byteLength / 4; // 4 bytes per float32
        var data = new Float32Array(npts);
        for (var i = 0; i < npts; i++) {
            data[i] = view.getFloat32(i * 4, false); // false = big-endian
        }
        plot.overlay_array(data, {
            format: "SF",
            xstart: 0,
            xdelta: 0.001,
            xunits: 1,
            yunits: 20
        });
    });
```

BLUE files store their byte order in the header, but this SigPlot build only supports
BLUE data whose byte order matches the browser's ArrayBuffer endianness.  For raw
files, the `DataView` approach above is the safest way to handle big-endian data.
