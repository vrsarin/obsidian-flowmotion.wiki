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
| `drawioEnabled` | `false` | Enables the optional desktop draw.io editor |
| `codeEditor` | `false` | Enables the optional Monaco code editor |

A diagram's own `animation.speed` is used when it is not 1. Otherwise the setting applies. The `backdrop` of a draw.io drawing is merged with the setting for the current theme, unless the diagram sets `paper` itself.

`FlowMotionSettings.getSettingDefinitions()` supplies declarative settings for Obsidian 1.13 and later, including settings search. Older Obsidian versions use `display()` and `drawLegacy()` to render the same definitions through the `Setting` API. Speed is read as text for the dropdown and converted back to a number before saving.

The **Playback controls** row is explanatory text, not a vault-wide toggle. Controls are hidden by default; the diagram's gear button or `controls: true` shows them.

### Optional add-ons

`addons.ts` checks for `drawio/index.html` and `monaco.js` under the plugin directory. Settings show installed/not installed status. Failed checks are logged and show unknown status. Enabling a missing add-on saves the enabled preference and shows a notice with the release-download link.

Async status updates write to `setting.descEl.textContent`. Do not replace these with `setting.setDesc()`: that update triggers repeated declarative re-rendering and can hang the settings window.

The plugin does not fetch add-on code. Users copy files from `flowmotion-addons.zip` into the plugin directory and enable the desired feature. See [Settings](Settings#optional-add-ons).

## Files and their views

| File | Module | What it does |
| --- | --- | --- |
| `editor-pane.ts` | Editor pane | Plain text and a live preview by default; uses Monaco when enabled and installed |
| `flowview.ts` | `FlowView` | The `.flow` view. It wraps the editor pane and adds the **Format** and **Toggle preview** actions. A `.drawio.flow` file opens the draw.io editor instead |
| `edit-modal.ts` | Edit window | The **✎ Edit** window. Format, Save, and Close or Discard. Monaco is freed when the window closes |
| `file-dialog.ts` | Add-file dialog | The dialog that adds a diagram file to a note. It has the tabs **Use existing** and **Create new**, and it rejects the characters `\ / : * ? " < > \| # ^ [ ]` |
| `language.ts` | Note support | Diagnostics, hover help, quick fixes, and formatting for the `flowmotion` blocks in a note |
| `drawio-pane.ts` | draw.io pane | Hosts the draw.io editor. Creates a new file from an empty draw.io SVG |
| `drawio-server.ts` | `DrawioServer` | Serves the installed draw.io add-on folder |
| `monaco-loader.ts` | Loader | Loads the installed `monaco.js` through Node's module loader; releases it when the last editor closes |
| `addons.ts` | Add-on detection | Release-download URL and installed-file checks for both add-ons |

## The draw.io server

`DrawioServer` listens on `127.0.0.1`, on a random port. It answers `GET` requests only, and it never serves a file outside the installed draw.io folder. The plugin stops it on unload.

The draw.io editor is desktop-only, because the server needs the Node.js HTTP module. The manifest sets `isDesktopOnly` to `false`, so the other parts of the plugin still load on mobile. The mobile behaviour has not been tested.

If draw.io is disabled, opening a drawing explains how to turn it on. If its files are missing, the pane shows a release-download link. Creating a new draw.io file also requires the toggle to be on.

## Code-editor loading and fallback

Monaco is an optional desktop CommonJS add-on, not part of the core plugin release files. Its CSS is embedded in `monaco.js`. The loader acquires it on demand, reference-counts open editors, and removes its CSS, widgets, and module-cache entry when the last editor closes.

When the toggle is off, the add-on is absent, or the device cannot run it, `EditorPane` uses a plain text box with the same source and live preview. Missing enabled add-ons show an explanatory message. Monaco-specific syntax help and formatting require the add-on. Language support inside a note's `flowmotion` block remains available independently.

## Note support

`language.ts` works on the source of a note. It uses `findBlocks` from `src/schema/blocks.ts` to find the `flowmotion` fences. Then it calls `lintSource` for diagnostics, `docsAt` for hover help, and `completeAt` for suggestions. The **Format** command uses `formatSource`. If there is nothing to change, it shows **nothing to format**.

Quick fixes come from the suggested replacement in each issue. See [Schema and validation](Developer-Schema-and-Validation).

## Building the plugin

The plugin is built by `scripts/build.mjs` into `dist/plugin/main.js`. The Obsidian API, Electron, and the Node modules are external, so they are not bundled. See [Setup and build](Developer-Setup) for the full list of outputs.

## Testing in a vault

Unit tests cover plugin lifecycle and settings with a stub Obsidian API. Desktop E2E tests cover plugin loading, SVG rendering, settings controls, add-on notices, and persistence across restarts. See [Testing and examples](Developer-Testing-and-Examples).

The E2E helper handles both inline Settings and newer separate Settings windows. Obsidian API calls run in the main window; UI queries run in the settings window. Continue checking untested editor and drawing workflows in a [test vault](Developer-Setup#installing-into-a-test-vault).

## Related pages

- [Architecture](Developer-Architecture)
- [Schema and validation](Developer-Schema-and-Validation)
