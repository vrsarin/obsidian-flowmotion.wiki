# Exporting diagrams

The export writes diagrams as files that open in a web browser, outside Obsidian. It is a developer tool. It is not in the plugin, and you cannot use it from Obsidian. Use it to check the renderer, or to produce files for a document.

## Output formats

The functions are in `src/export/html.ts`:

| Function | Output | Notes |
| --- | --- | --- |
| `animatedSvg(model, theme)` | An SVG that animates by itself | Uses SMIL, so the theme must use literal colours. `theme` is `light` or `dark` |
| `staticSvg(model, theme, at)` | An SVG with no movement | `at` is the time shown. The default is the idle state, before anything runs |
| `standaloneHtml(models, runtimeJs, css, title, theme)` | One HTML page with the controls | Embeds the runtime bundle (`dist/flowmotion-runtime.js`) and the stylesheet |

## Create the example files

The script `scripts/build-examples.ts` exports five YAML examples: `retain-poc`, `retain`, `recall`, `reflect`, and `hindsight-retain`. The last one is a storyboard.

1. Run `npm run build` first. The script reads `dist/flowmotion-runtime.js` and `styles.css`, so the build must have run.
2. Run `npm run examples`.
3. Open the `out` folder.

The script writes the following files:

| File | What it is |
| --- | --- |
| `out/<name>.animated.svg` | The animated diagram, light theme |
| `out/<name>.animated.dark.svg` | The animated diagram, dark theme |
| `out/<name>.static.svg` | The diagram with no movement |
| `out/preview.html` | One page with the five examples and their controls |
| `out/hindsight.html` | One page with only the `hindsight-retain` storyboard |

The `out` folder is created when it does not exist. The files are overwritten on each run.

## Export one file

`scripts/render-one.ts` writes the static SVG for a single source file:

```text
npx tsx scripts/render-one.ts <source file> <output file> [theme]
```

The source can be any input format that `buildModel` accepts. The theme is optional. Use it to check a new diagram before you add it to the examples.

## Related pages

- [Testing and examples](Developer-Testing-and-Examples)
- [Rendering and playback](Developer-Rendering-and-Playback)
