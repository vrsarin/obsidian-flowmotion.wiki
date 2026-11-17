# Getting started

This page explains how to install FlowMotion in your Obsidian vault and confirm that it works.

## What you need

- **Obsidian**, version 1.4.0 or later. Download it from [obsidian.md](https://obsidian.md).
- **Node.js**, a current Node 22 or 24 release. Download it from [nodejs.org](https://nodejs.org). You need it only for the source-build steps below.
- **A vault**, which is the folder that holds your notes.

## Install FlowMotion

> **Warning:** Keep a backup of your vault before you test a new plugin.

1. Download FlowMotion. On the GitHub page, select **Code**, then select **Download ZIP**. Unzip the file.
2. Open a terminal in the FlowMotion folder.
   - On macOS, open **Terminal**. Type `cd` followed by a space. Drag the FlowMotion folder into the window, and press Enter.
   - On Windows, open the FlowMotion folder in File Explorer. Click the address bar, type `cmd`, and press Enter.
3. Build FlowMotion. Type `npm install` and press Enter. When it finishes, type `npm run build` and press Enter.
4. Install FlowMotion in your vault. Type the following command, replacing the path with the path to your vault, and press Enter:

   ```bash
   npm run install-plugin -- "/path/to/your/vault"
   ```

   FlowMotion is copied to the `.obsidian/plugins/flowmotion` folder inside your vault.
5. Turn on FlowMotion in Obsidian.
   1. Open **Settings**, then **Community plugins**.
   2. Turn off **Restricted mode**, if it is on.
   3. Turn on **FlowMotion**.

## Check that it works

1. Create a new note.
2. Paste the following text into the note:

   ````markdown
   ```flowmotion
   flowchart TB
     user((User)) -->|request| gw{Gateway}
     subgraph platform [Platform]
       gw -->|ok| api[API Service]
       api --> db[(Orders DB)]
     end
     %% @duration db 700
   ```
   ````

3. Switch the note to reading view.
4. Select the diagram to start it.

If the diagram moves, FlowMotion is working. If it does not, see [Troubleshooting and FAQ](Troubleshooting-and-FAQ).

## Add optional editors

The draw.io editor and Monaco code editor are optional and off by default. Without them, text, YAML, and storyboard diagrams still work, with plain text editing and live preview.

1. Download `flowmotion-addons.zip` from the [FlowMotion releases](https://github.com/vrsarin/obsidian-flowmotion/releases).
2. Extract its contents into `<vault>/.obsidian/plugins/flowmotion/`.
3. Open **Settings**, then **FlowMotion**.
4. Turn on **draw.io editor**, **Code editor**, or both.
5. Reopen the drawing or editor.

The plugin never downloads these files itself. See [Settings](Settings#optional-add-ons) for the expected folder layout and status messages.

If you build from source, `npm run build` already builds the code-editor file. To include draw.io locally, install Git, run `npm run fetch-drawio`, and run the install command again. You still need to enable each add-on in settings.

> **Note:** Both optional editors require desktop Obsidian. See [draw.io drawings](Drawio-Drawings) for drawing workflows.

## Update FlowMotion

1. Download the newest FlowMotion ZIP file, and unzip it into the FlowMotion folder.
2. Type `npm install` and press Enter, then `npm run build` and press Enter.
3. Type `npm run install-plugin -- "/path/to/your/vault"` and press Enter. The new files replace the old ones.

Your diagrams are not changed by an update.

## Remove FlowMotion

1. Open **Settings**, then **Community plugins**, and turn off **FlowMotion**.
2. In your vault, delete the folder `.obsidian/plugins/flowmotion`.

Removing the plugin does not delete your diagrams. Inline diagrams stay in your notes. Diagram files (`.flow`, `.yaml`, `.json`, and draw.io files) stay in your vault, and they are not shown until you install FlowMotion again.

## Next steps

- [Your first diagram](Your-First-Diagram) shows how to create a diagram from the menu.
- [Writing diagrams](Writing-Diagrams) explains the text format.
