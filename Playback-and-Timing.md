# Playback and timing

This page explains how to play, pause, and control a diagram, and how to set the timing of each step.

## Play and pause

- Click the diagram to play or pause it.
- Diagrams start automatically. To change this, turn off **Autoplay** in the FlowMotion settings. The [YAML format](Advanced-YAML-Format) also lets a single diagram opt out.

## Playback controls

Select the **⚙** button under a diagram to show the controls. Select it again to hide them. The controls are hidden by default.

| Control | What it does |
| --- | --- |
| **▶ / ⏸** | Plays or pauses the diagram |
| **⏮** | Steps back to the previous event |
| **⏭** | Steps forward to the next event |
| **⏹** | Returns the diagram to its starting state |
| **↻** | Plays the diagram again from the beginning |
| Timeline | Moves to any point in the animation |
| Speed | Sets the speed to 0.25×, 0.5×, 1×, 2×, or 4× |

To show the controls every time, add `controls: true` to the diagram block. See [Reusing diagrams](Reusing-Diagrams#display-options) for the other display options.

## Timing and playback settings

You control the timing with comments in the diagram. A comment starts with `%%`, so other tools ignore it.

| Comment | Effect |
| --- | --- |
| `%% @duration <node> <ms>` | Sets how long a node takes to process, in milliseconds |
| `%% @fail <node>` | Shows the node in an error state |
| `%% @speed <n>` | Sets the overall playback speed |
| `%% @loop off` | Plays the diagram once instead of repeating it |
| `%% @autoplay off` | Stops the diagram from starting automatically |

Example:

```text
%% @duration db 700
%% @fail payment
%% @speed 0.5
%% @loop off
```

## Default speed

Open **Settings**, then **FlowMotion**, and choose **Default speed**. The default speed applies to every diagram that does not set its own speed.

## How a diagram plays

- Each arrow shows a packet that moves along it.
- Each node processes its input, then passes on its output.
- A node with several inputs waits until all of its inputs arrive.
- Diagrams that repeat start again after they finish. Use `%% @loop off` to stop them after one run.

## Reduced motion

If your computer is set to reduce motion, FlowMotion shows the finished diagram and does not start it on its own. To watch the animation, show the playback controls and select **↻ Replay**.

To change this behaviour, turn off the reduce-motion option in your operating system's accessibility settings.

## Notes

- Feedback loops are drawn, but they animate only once.
- For the screen modes (Fit, Normal, and Full screen), see [Appearance and backgrounds](Appearance-and-Backgrounds).
