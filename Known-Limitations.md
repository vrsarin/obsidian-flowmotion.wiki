# Known limitations

This page lists known gaps in FlowMotion features and test coverage.

## Testing status

- The drawing engine has been tested.
- Automated desktop tests cover plugin loading, SVG rendering, settings, add-on status/notices, and restart persistence. The matrix includes Obsidian 1.4.5, 1.15.1, and latest.
- Full draw.io editing and Monaco interactions still need manual checks. The tests download draw.io and mount Monaco, but they do not drive the full editors.
- Presentations (Reveal.js and Obsidian's core slides) have not yet been verified.
- FlowMotion is desktop-only (`isDesktopOnly` is `true`).

## Diagrams

- Text graphs and event YAML flows cannot target whole groups. Storyboard arrow endpoints can reference cards or groups.
- Feedback loops are drawn, but they animate only once.
- Click links work only in flowcharts.
- Notes, and `loop` or `alt` blocks, are accepted but not shown.
- In dense diagrams, arrows can overlap.
- Some diagram types are not supported. See [Diagram types](Diagram-Types#not-supported-yet).
- In the YAML format, branches follow the paths you write. FlowMotion does not calculate them from data.
- Animated SVG exports use SMIL and depend on viewer support. They repeat independently and do not retain interactive pauses or player state. GIF export is unavailable.
- The export snapshots the theme palette, not arbitrary CSS snippets or custom fonts.

For format-specific rules and fields accepted without behavior, use the [authoring reference](Authoring-Reference).

## Size limits

| Item                                                | Limit           |
| --------------------------------------------------- | --------------- |
| Nodes in a diagram                                  | 200             |
| Flows (arrows) in a diagram                         | 400             |
| Events in a YAML diagram                            | 1000            |
| Length of a label                                   | 120 characters  |
| Duration of one step (`%% @duration` or `duration`) | 60000 ms        |
| Elements in a storyboard                            | 300             |
| Length of a storyboard beat (`ms`)                  | 200 to 60000 ms |
| Length of a storyboard beat, default (`speed`)      | 300 to 20000 ms |

A diagram that goes over a limit shows an error. Split a large diagram into two or more smaller ones.

## Installation

- The current release is installed from its source package. It needs Node.js and a build step, as described in [Getting started](Getting-Started).
- draw.io and Monaco are optional downloads for desktop Obsidian. CodeMirror is the default diagram editor, including on mobile. See [Settings](Settings#optional-add-ons).

## Reporting a problem

If you find a problem that is not listed here, see [Troubleshooting and FAQ](Troubleshooting-and-FAQ).
