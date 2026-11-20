# Welcome to the FlowMotion Wiki

FlowMotion turns a short text description of a system, a process, or a flow of data into a diagram that moves. Requests travel along the arrows, each step takes its time, and you can see where work waits. FlowMotion works inside [Obsidian](https://obsidian.md) and does not need an internet connection.

## What you can do with FlowMotion

- Draw flowcharts, sequence diagrams, process workflows, state diagrams, mind maps, Gantt charts, and data models.
- Play a diagram to see how work moves from one step to the next.
- Save a diagram in its own file and show it in as many notes as you need.
- Animate drawings made in draw.io.
- Choose the size, the screen mode, and the background of each diagram.

## Where to begin

1. [Getting started](Getting-Started): install FlowMotion and check that it works.
2. [Your first diagram](Your-First-Diagram): create and play a diagram in a note.
3. [Writing diagrams](Writing-Diagrams): learn the text format that FlowMotion reads.

## Authoring reference for people and AI tools

Start with the [FlowMotion authoring reference](Authoring-Reference) for the complete YAML keyword tables, defaults, limits, and execution rules. Use the [authoring cookbook](Authoring-Cookbook) for complete complex examples and validation commands. Give both pages to Claude, Codex, Cursor, Copilot, or another coding tool rather than relying on generic Mermaid syntax.

The reference labels development features explicitly. Match the documentation and schemas to your installed plugin build.

## Current status

FlowMotion is at version 1.0.0. Automated tests cover the drawing engine and selected Obsidian desktop workflows, including loading, SVG rendering, settings, and saved preferences. The desktop suite runs against Obsidian 1.4.5, 1.15.1, and latest. It does not cover every editor workflow. Test FlowMotion in a copy of your vault before relying on it for important notes. See [Known limitations](Known-Limitations) and [Testing and examples](Developer-Testing-and-Examples).
