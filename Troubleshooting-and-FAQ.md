# Troubleshooting and FAQ

## Troubleshooting

### The diagram shows "FlowMotion: invalid diagram"

The text has an error. The message lists the problems and the line where each one occurs. Correct the line, and the diagram redraws. A text diagram must begin with a valid header line, such as `flowchart TB`. For the header list, see [Writing diagrams](Writing-Diagrams).

### The note shows "FlowMotion: file not found"

The diagram file was renamed or moved. Open the note in Source mode, and update the `src:` line to the new path. See [Reusing diagrams](Reusing-Diagrams#important-renaming-or-moving-a-diagram-file).

### FlowMotion does not appear in the community plugins list

- Check that the FlowMotion folder is inside `.obsidian/plugins/` in your vault.
- Turn off **Restricted mode** in **Settings**, then **Community plugins**.
- Restart Obsidian.

### The diagram does not start

- Click the diagram to start it.
- Check the **Autoplay** setting under **Settings**, then **FlowMotion**.
- Check whether the diagram sets `%% @autoplay off`. See [Playback and timing](Playback-and-Timing).

### The diagram looks too large or too small

Change the screen mode, or set `height` or `width`. See [Appearance and backgrounds](Appearance-and-Backgrounds).

### The draw.io editor says it is not installed

The copy of FlowMotion you use does not include the draw.io editor. Ask the person who set up FlowMotion to add it. See [draw.io drawings](Drawio-Drawings).

### The installation commands fail

- Check that Node.js is installed. Type `node --version` in the terminal. If the command is not found, install the LTS version from [nodejs.org](https://nodejs.org).
- Check that you are in the FlowMotion folder before you run `npm install`.
- Check that the vault path in `npm run install-plugin` is in quotation marks, and that it is correct.

## Frequently asked questions

### Does FlowMotion need an internet connection?

No. FlowMotion works offline. It does not need an account, and it does not send your diagrams to a cloud service.

### Is FlowMotion a desktop-only plugin?

FlowMotion is not marked as desktop-only. We have not yet tested it on mobile devices, so use it on a desktop for now.

### Can I use FlowMotion in Obsidian's presentations?

Yes, with some limits. See [Presentations](Presentations).

### Where are the diagrams stored?

Inline diagrams are stored inside the note, in the `flowmotion` block. Diagrams in `.flow` and draw.io files are stored in their own files in your vault.

### Can I report a problem or suggest a feature?

Yes. Open an issue on the FlowMotion GitHub page.
