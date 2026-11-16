# Setup and build

This page explains how to set up a development copy of FlowMotion, build it, and install it in a test vault.

## Requirements

- **Node.js**, LTS version, with `npm`.
- **Git**, for the draw.io editor step only.
- **Obsidian**, version 1.4.0 or later, with a test vault. Do not test in your main vault.

## Dependencies

| Package | Version | Used for |
| --- | --- | --- |
| `elkjs` | ^0.9.3 | Graph layout (runs in the same thread, no web worker) |
| `yaml` | ^2.5.0 | Parsing YAML definitions |
| `esbuild` | ^0.24.0 | Bundling the plugin, the runtime, and the schema |
| `monaco-editor` | ^0.52.2 | The code editor for `.flow` files and the edit window |
| `obsidian` | latest | Type definitions for the Obsidian API |
| `typescript` | ^5.6.0 | Type checking |
| `vitest` | ^2.1.0 | Tests |
| `tsx` | ^4.19.0 | Running TypeScript scripts (examples, export) |

> **Note:** The `obsidian` package is set to `latest`. A new release of that package can change the types and break the build. Pin it to a version before a release.

## Commands

Run these commands from the repository root, in this order the first time.

| Command | What it does |
| --- | --- |
| `npm install` | Installs the dependencies |
| `npm run fetch-drawio` | Copies the draw.io editor into `dist/plugin/drawio`. Needs Git and network access, once. Use `npm run fetch-drawio -- --update` to refresh it |
| `npm run build` | Runs `build-schema`, `build`, and `build-monaco` |
| `npm test` | Runs the test suite (`vitest run`) |
| `npm run typecheck` | Runs `tsc --noEmit` |
| `npm run examples` | Writes the example exports to `out/` |
| `npm run install-plugin -- "<vault path>"` | Copies `dist/plugin` into `<vault>/.obsidian/plugins/flowmotion` |

The quotation marks around the vault path are required when the path contains spaces.

## What the build produces

| Output | Made by | Contents |
| --- | --- | --- |
| `schema/diagram.schema.json` | `build-schema.mjs` | The JSON Schema for YAML diagrams |
| `schema/storyboard.schema.json` | `build-schema.mjs` | The JSON Schema for storyboards |
| `dist/plugin/main.js` | `build.mjs` | The plugin, as CommonJS for the browser target. Obsidian and Electron are external |
| `dist/flowmotion-runtime.js` | `build.mjs` | The runtime as an IIFE, with the global name `FlowMotion`. It exports `mountModel` |
| `dist/plugin/manifest.json`, `styles.css` | `build.mjs` | Copied from the repository root |
| `dist/plugin/monaco.js` | `build-monaco.mjs` | The Monaco editor, loaded only while an editor is open |
| `dist/plugin/drawio/` | `fetch-drawio.mjs` | The draw.io editor (Apache-2.0, from `jgraph/drawio`), with only the files the embedded editor loads |

The source of the draw.io editor is the clone in `.cache/drawio`. Keep the cache. Running the fetch again without `--update` reuses it.

## Installing into a test vault

1. Run `npm run build`.
2. Run `npm run install-plugin -- "/path/to/test-vault"`.
3. In Obsidian, open **Settings**, then **Community plugins**, and turn on **FlowMotion**.
4. After each change, run the build and the install again, then check the change in the test vault.

## Before you open a pull request

1. `npm run typecheck` passes.
2. `npm test` passes.
3. `npm run build` finishes without errors.
4. If you changed the schema, run `npm run schema` and commit the regenerated JSON files.
5. If you changed the output of the renderer, run `npm run examples` and check the files in `out/`.

## Related pages

- [Architecture](Developer-Architecture)
- [Testing and examples](Developer-Testing-and-Examples)
