# draw.io drawings

FlowMotion can animate drawings made in [draw.io](https://www.drawio.com). FlowMotion reads the shapes, the arrows, and their positions in your drawing. It then plays the drawing with the same movement as a FlowMotion diagram. The drawing itself does not change.

## Supported files

- `*.drawio.flow`
- `*.drawio.svg`

Use these file names so that FlowMotion recognises the drawing.

## Create a draw.io file

1. Run the command **New draw.io diagram (.drawio.flow file)** from the command palette. Or right-click a folder and select **New draw.io diagram**.
2. Draw your diagram in the editor that opens inside Obsidian.
3. Save the file. The drawing animates in every note where you show it.

## Show a draw.io file in a note

Use the same `src:` block as any other diagram file:

````markdown
```flowmotion
src: ./architecture.drawio.flow
height: 60vh
```
````

For the options you can add, see [Reusing diagrams](Reusing-Diagrams#display-options).

## Choose the background

The drawing sits on a background sheet. You can choose the sheet in the settings, in the diagram's toolbar, or in the block. The options are light, dark, follow the Obsidian theme, or a custom colour. See [Appearance and backgrounds](Appearance-and-Backgrounds#backgrounds-for-drawio-drawings).

## If the draw.io editor does not open

If you see the message **The draw.io editor is not installed**, the copy of FlowMotion you use does not include the editor. Ask the person who set up FlowMotion to run the draw.io setup step, then rebuild and reinstall the plugin.

If you see **Could not start the local draw.io server**, the built-in draw.io helper did not start. See [Troubleshooting and FAQ](Troubleshooting-and-FAQ) for what to check.
