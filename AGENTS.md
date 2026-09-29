# AGENTS.md

Guidance for AI agents and contributors working on the SigPlot tutorial.

## What this repo is

A [docsify](https://docsify.js.org) site (no build step) that teaches
[SigPlot](https://github.com/spectriclabs/sigplot). It is served as static files via
GitHub Pages (`.nojekyll` keeps Jekyll out of the way).

- `index.html` — docsify config. Loads Vue 2, `docsify-demo-box-vue`, and SigPlot
  **latest** from jsDelivr (`cdn.jsdelivr.net/npm/sigplot/dist/sigplot-debug.js`).
- `_sidebar.md` — navigation. Every new page must be added here.
- `README.md` — the Introduction page; explains the example format to readers.
- `*.md` at the root — one page per tutorial topic. `appendix/` holds reference pages.
- `examples/hello_world/` — a standalone legacy webpack sample; not part of the site.
- The root `package-lock.json` has no matching `package.json` and is not used by the site.

## Previewing locally

```sh
npx docsify-cli serve .     # http://localhost:3000
# or any static server:
python3 -m http.server 3000
```

Open each page you touch, open the browser devtools console, and confirm there are no
errors. Then **look at every plot** — an example can run without errors and still draw
the wrong thing (e.g. a raster instead of a line, or a box drawn off-screen).

## Writing a page

1. Open with a short conceptual intro, then build up examples from simple to advanced.
   Follow the style of `Basic_Line_Plots.md`.
2. Show a focused ```` ```javascript ```` snippet, then the full runnable example.
   The snippet must match the code in the full example.
3. Add the page to `_sidebar.md` in the correct section.

### Runnable example format

Examples are ```` ```html ```` code blocks whose first line is `/*vue*/`. They are rendered
by `docsify-demo-box-vue` and can be opened in JSFiddle.

````html
```html
/*vue*/
<desc>
Short title of the example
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
            var plot = new sigplot.Plot(document.getElementById('plot2'), {});
            plot.overlay_array([1, 2, 3]);
        }
    }
</script>
```
````

Rules:

- **Element IDs must be unique per page.** All examples on a page are mounted together.
  Use `plot`, `plot2`, `plot3`, and so on.
- Put only SigPlot/vanilla JS in `mounted()`. Readers are told that the code does not
  depend on Vue.
- Examples must work offline from the CDN bundle alone. Do not rely on data files, user
  file pickers, or microphone access in a runnable example. Show those as plain snippets
  instead.
- If you use `setInterval`/`setTimeout`, store the handle and clear it in `beforeDestroy()`.
- Plugins are accessed as `sigplot.plugins.{SliderPlugin, AccordionPlugin, BoxesPlugin,
  AnnotationPlugin, PlaybackControlsPlugin}`.

## Verifying SigPlot API claims

The site always loads the **latest** published SigPlot. Check every option, event, and
default against the source for that version
([spectriclabs/sigplot](https://github.com/spectriclabs/sigplot) `js/`, plus `test/` for
real usage). `bluefile`/`matfile` readers ship with the package but are only easy to
inspect in the built `dist/sigplot-debug.js`. Do not guess API names.

Known pitfalls:

- **1D pipes:** any `subsize > 1` forces `type: 2000` (raster), regardless of `type`.
  For streaming line plots, use `overlay_pipe({ xdelta: 1 }, { framesize: N })`.
- **Layer handles:** `overlay_*` returns a layer **UUID** string, not an index. `push()`
  rejects numeric indexes.
- **Default `cmode` is 3 (Real)**, even for complex data. Set `cmode: 1` (or `"MA"`) for
  magnitude. `6` = 10·log10 and `7` = 20·log10.
- **Units:** `xunits`/`yunits` codes are listed in `appendix/Units.md`. For example,
  `1` = Time, `3` = Frequency, `20` = Amplitude, `26` = 10*Log. Using a string such as
  `"Amplitude"` avoids mix-ups.
- **Mouse/keys:** left-drag zooms, right-click unzooms one level, and middle-click or `M`
  opens the menu. `F` toggles fullscreen. `plot.unzoom()` with no argument unzooms
  **all** levels. Use `unzoom(1)` for one level. The zoom event is `"zoom"`.
- **Settings:** colors are `change_settings({ colors: { bg, fg } })`. Crosshairs are
  `cross` (`xcnt` controls mouse-tag behavior). The grid is on by default.
- **Boxes plugin:** `(x, y)` is the **upper-left** corner and `h` extends downward. A box
  covering −0.5..0.5 is `y: 0.5, h: 1`. Per-box `font` is ignored, so set it on the
  plugin constructor.
- **Slider events** carry `evt.position`/`evt.location`, not `evt.x`/`evt.y`.
- **Playback plugin** starts in the `"paused"` state.
- **Raster `drawmode`** defaults to `"scrolling"`. Use `"falling"`/`"rising"` for a true
  waterfall.
- **`overlay_href(href, onload, layerOptions, overrides)`**: header overrides go in the
  **4th** argument. Non-`.mat` URLs are parsed as BLUE files, so raw binary data should be
  fetched and passed to `overlay_array`.

## Conventions

- Plain Markdown. Don't add a build system or new runtime dependencies to `index.html`
  unless the change calls for it.
- Existing files mix CRLF and LF line endings. Keep each file's existing endings and use
  LF for new files.
- Keep claims precise. If SigPlot behavior looks like a bug (for example, the accordion
  `min_width`/`max_width` only apply with `discrete_widths`), don't document it as
  working. Leave it out or note the limitation.
