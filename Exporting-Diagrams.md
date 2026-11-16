# Exporting diagrams

> **Note:** This is a developer tool. It is not in the FlowMotion plugin, and you cannot use it from Obsidian. Use it only if you work with the FlowMotion source code.

FlowMotion can write diagrams as files that open in a web browser, outside Obsidian. The export creates three kinds of file:

- **Animated SVG**: a picture that moves when you open it. There is a light version and a dark version.
- **Static SVG**: a picture with no movement, for documents and print.
- **HTML pages**: a page that shows several diagrams with their playback controls.

## Create the example files

1. Open a terminal in the FlowMotion folder.
2. Type `npm run examples` and press Enter.
3. Open the `out` folder. It now contains the exported files.

The script exports the example diagrams in the `examples` folder. Each diagram gets its own files:

| File | What it is |
| --- | --- |
| `<name>.animated.svg` | The animated diagram, light version |
| `<name>.animated.dark.svg` | The animated diagram, dark version |
| `<name>.static.svg` | The diagram without movement |
| `preview.html` | A page that shows all the example diagrams |
| `hindsight.html` | A page that shows the storyboard example |

## Use the files

- Open an animated SVG in a web browser to watch it.
- Use a static SVG in a document, or to print a diagram.
- Open an HTML page in a web browser to view the diagrams with their controls.

## Related pages

- [Known limitations](Known-Limitations).
