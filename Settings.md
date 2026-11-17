# Settings

FlowMotion has a settings page. To open it, select **Settings**, then **FlowMotion** in the list of plugins.

The settings apply to every diagram in your vault. A diagram can override some of them, as described below.

## Autoplay

**Autoplay** is on by default. When it is on, a diagram starts as soon as it appears in a note.

Turn it off if you want the reader to start each diagram by hand. A single diagram can also turn off autoplay with `%% @autoplay off` or `animation.autoplay: false`. See [Playback and timing](Playback-and-Timing).

## Default speed

**Default speed** sets the speed of diagrams that do not set their own speed. You can choose 0.5×, 1×, or 2×.

A diagram can set its own speed with `%% @speed` (text format) or `animation.speed` (YAML format). The speed control in the playback bar can also change the speed while you watch.

## draw.io background in light mode

**draw.io background in light mode** sets the sheet behind a draw.io drawing when Obsidian uses a light theme. The choices are:

- **White sheet, light colours**. This is the default.
- **Dark sheet, dark colours**.
- **No sheet**.

## draw.io background in dark mode

**draw.io background in dark mode** sets the sheet behind a draw.io drawing when Obsidian uses a dark theme. The choices are the same as above. The default is the dark sheet.

A diagram can override the background from its own toolbar, or with `paper:` in its `src:` block. See [Appearance and backgrounds](Appearance-and-Backgrounds#backgrounds-for-drawio-drawings).

## Playback controls

The **Playback controls** row explains the diagram-level controls; it has no toggle or dropdown. Controls are hidden by default. Select the gear button under a diagram to show them, or set `controls: true` in its block.

## Optional add-ons

Both add-ons default to **off**. Their files are separate from the core plugin release, and FlowMotion never downloads code itself.

1. Download `flowmotion-addons.zip` from the [FlowMotion releases](https://github.com/vrsarin/obsidian-flowmotion/releases).
2. Extract its contents into `<vault>/.obsidian/plugins/flowmotion/`.
3. Check that `drawio/index.html` and `monaco.js` are directly under that plugin folder, not inside another `flowmotion-addons` folder.
4. Open **Settings**, then **FlowMotion**.
5. Turn on the features you want.
6. Reopen the diagram editor or drawing.

The **Add-on files** row includes the download link and plugin-folder path.

### draw.io editor

Turn on **draw.io editor** to create and edit `.drawio.flow` drawings on desktop. When it is off, opening a drawing shows an explanation instead of the editor. Existing drawings are not deleted.

### Code editor

Turn on **Code editor** to use Monaco's syntax highlighting, completion, hover help, and other editor features in `.flow` files and the edit window. It works on desktop.

When it is off or unavailable, a plain text box provides editing and live preview. Note-source diagnostics and suggestions do not require this add-on.

### Status and missing files

Each toggle shows **Status: installed.** or **Status: not installed.** File-check failures show **Status: unknown.** and are logged to the developer console.

Turning on a missing add-on shows a download notice but leaves the toggle on. Installing files does not turn the toggle on automatically. Reopen settings after adding files to refresh the status.

## Saved preferences

Preferences are saved in the plugin's `data.json` and restored when Obsidian restarts. Add-on files and saved preferences are separate: copying an add-on does not change your settings.

## Related pages

- [Playback and timing](Playback-and-Timing)
- [draw.io drawings](Drawio-Drawings)
