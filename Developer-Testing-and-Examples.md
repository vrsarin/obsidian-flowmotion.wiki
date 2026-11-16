# Testing and examples

FlowMotion uses Vitest for its tests, and a set of example files for checking the output by eye. This page explains what each test file covers, and how to add a test.

## Running the tests

```text
npm test
```

This runs `vitest run` once and exits. At the time of writing, the suite has 123 tests in 8 files, and all of them pass.

Run the type checker as well. It is a separate step, and the tests do not check types:

```text
npm run typecheck
```

## Test files

| File | What it covers |
| --- | --- |
| `test/core.test.ts` | The YAML parser (examples, malformed input, unknown references, cycles, limits) and the scheduler (order, determinism, parallel branches, branch selection) |
| `test/text.test.ts` | The text format: Mermaid flowchart and sequence syntax, PlantUML, `%% @` directives, line numbers in errors, and the linter |
| `test/kinds.test.ts` | Activity, state, class, ER, and mind map diagrams, and the static rendering of every kind |
| `test/static.test.ts` | Text and YAML features: shapes, line styles, nested subgraphs, `classDef` and `style` precedence, unsafe colours, and layout |
| `test/story.test.ts` | The hindsight storyboard: beats, captions, rows, the static and animated output, and the header and footer options |
| `test/schema.test.ts` | The editor lint (misspelled keys, enum values, references, YAML syntax, storyboards) and completion |
| `test/render.test.ts` | Layout without overlap, packets inside the view box, id namespacing for several diagrams, escaping, and declarative animation for SVG export |
| `test/drawio.test.ts` | Importing draw.io files (plain, compressed, and SVG), the editor glue, and the overlay on a draw.io SVG |

The draw.io tests use two fixtures in `test/fixtures/`: `devops.drawio` (an `mxfile` document) and `devops-saved.drawio.svg` (the same drawing saved as an SVG).

## What is not tested

- The Obsidian plugin is not covered by the tests. It needs Obsidian to run. Check plugin changes in a test vault. See [Setup and build](Developer-Setup#installing-into-a-test-vault).
- The look of the output is not checked by the tests. Check it with the example files, below.
- Mobile use is not tested.

## Example files

The `examples/` folder holds sample inputs:

| Files | Kind |
| --- | --- |
| `retain.yaml`, `retain-poc.yaml`, `recall.yaml`, `reflect.yaml` | YAML diagrams |
| `hindsight-retain.yaml` | Storyboard |
| `retain.mmd`, `architecture.mmd`, `aws.mmd`, `c4.mmd`, `class.mmd`, `er.mmd`, `gantt.mmd`, `mindmap.mmd`, `shapes.mmd`, `state.mmd` | Text format (Mermaid style) |
| `activity.puml`, `component.puml`, `gantt.puml` | Text format (PlantUML style) |

The YAML and storyboard examples are rendered by `npm run examples`. See [Exporting diagrams](Exporting-Diagrams). The text examples are not part of that script. Render them with `scripts/render-one.ts`.

## Adding a test

1. Find the file for the area you changed, from the table above.
2. Add a test that fails before your change and passes after it.
3. Run `npm test`.
4. If the test needs a new input, put the input in `test/fixtures/`, not in the test itself.

A test for a new diagram kind goes in `test/kinds.test.ts`. A test for a new field goes in `test/schema.test.ts`, and in the test file for the parser that reads it.

## Checking a change by eye

1. Run `npm run build`.
2. Run `npm run examples`.
3. Open `out/preview.html` in a browser, and play each diagram.
4. Compare the result with the output from before your change, if you have it.

## Related pages

- [Setup and build](Developer-Setup)
- [Exporting diagrams](Exporting-Diagrams)
