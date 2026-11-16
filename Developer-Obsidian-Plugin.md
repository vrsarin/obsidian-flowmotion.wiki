# Obsidian plugin

The plugin is the layer between Obsidian and the core. It finds diagrams in notes, runs them, opens the editors, and adds the commands and menus. The core code has no Obsidian dependency, so the plugin is the only place that imports `obsidian`.

## Entry point and lifecycle

`src/obsidian/main.ts` defines the plugin class. The `onload` method registers everything. The `onunload` method releases it.

On load, the plugin registers:

- **Code block processor** for ```` ```flowmotion ````. It creates one runtime per block. Each runtime is owned by a small class, and Obsidian calls its `onunload` when the note view is destroyed. The class removes itself from the registry and destroys the player.
- **Vault listener** on `modify`. A saved diagram file is redrawn in the notes that embed it.
- **View** for `.flow` files (`FlowView`), and the `.flow` extension.
- **Commands**, listed in [Editing and help](Editing-and-Help#commands).
- **Editor extension**, `flowLanguageExtension`, and an editor suggestion provider, `FlowSuggest`. Both work on the note source.
- **Context menu** entries, for notes, folders, and files.
- **Settings tab**, `FlowMotionSettings`.

On unload, the plugin clears its cache, disposes the Monaco loader, and stops the draw.io server.

## Settings

The settings are stored with `loadData` and `saveData`. The defaults are:

| Key | Default | Meaning |
| --- | --- | --- |
| `autoplay` | `true` | Starts diagrams on display. A diagram can opt out with `animation.autoplay` |
| `speed` | `1` | Used when the diagram's speed is 1. Only 0.5, 1, and 2 are offered in the settings tab |
| `paperLight` | `light` | The draw.io sheet in a light theme |
| `paperDark` | `dark` | The draw.io sheet in a dark theme |

A diagram's own `animation.speed` is used when it is not 1. Otherwise the setting applies. The `backdrop` of a draw.io drawing is merged with the setting for the current theme, unless the diagram sets `paper` itself.

## Files and their views

| File | Module | What it does |
| --- | --- | --- |
| `editor-pane.ts` | Editor pane | Monaco on one side and a live preview on the other. Monaco loads when the pane opens, and is freed in `destroy` |
| `flowview.ts` | `FlowView` | The `.flow` view. It wraps the editor pane and adds the **Format** and **Toggle preview** actions. A `.drawio.flow` file opens the draw.io editor instead |
| `edit-modal.ts` | Edit window | The **✎ Edit** window. Format, Save, and Close or Discard. Monaco is freed when the window closes |
| `file-dialog.ts` | Add-file dialog | The dialog that adds a diagram file to a note. It has the tabs **Use existing** and **Create new**, and it rejects the characters `\ / : * ? " < > \| # ^ [ ]` |
| `language.ts` | Note support | Diagnostics, hover help, quick fixes, and formatting for the `flowmotion` blocks in a note |
| `drawio-pane.ts` | draw.io pane | Hosts the draw.io editor. Creates a new file from an empty draw.io SVG |
| `drawio-server.ts` | `DrawioServer` | Serves the bundled draw.io folder |
| `monaco-loader.ts` | Loader | Loads `dist/plugin/monaco.js` the first time an editor opens |

## The draw.io server

`DrawioServer` listens on `127.0.0.1`, on a random port. It answers `GET` requests only, and it never serves a file outside the bundled draw.io folder. The plugin stops it on unload.

The draw.io editor is desktop-only, because the server needs the Node.js HTTP module. The manifest sets `isDesktopOnly` to `false`, so the other parts of the plugin still load on mobile. The mobile behaviour has not been tested.

If the draw.io folder is missing, the pane shows the message about `npm run fetch-drawio`. See [Setup and build](Developer-Setup).

## Note support

`language.ts` works on the source of a note. It uses `findBlocks` from `src/schema/blocks.ts` to find the `flowmotion` fences. Then it calls `lintSource` for diagnostics, `docsAt` for hover help, and `completeAt` for suggestions. The **Format** command uses `formatSource`. If there is nothing to change, it shows **nothing to format**.

Quick fixes come from the suggested replacement in each issue. See [Schema and validation](Developer-Schema-and-Validation).

## Building the plugin

The plugin is built by `scripts/build.mjs` into `dist/plugin/main.js`. The Obsidian API, Electron, and the Node modules are external, so they are not bundled. See [Setup and build](Developer-Setup) for the full list of outputs.

## Testing in a vault

Automated tests cover the core, not the plugin. The plugin is tested by hand in a test vault, so check each change in a copy of your vault, as described in [Setup and build](Developer-Setup#installing-into-a-test-vault).

## Related pages

- [Architecture](Developer-Architecture)
- [Schema and validation](Developer-Schema-and-Validation)
