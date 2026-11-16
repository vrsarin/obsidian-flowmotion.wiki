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

## Related pages

- [Playback and timing](Playback-and-Timing)
- [draw.io drawings](Drawio-Drawings)
