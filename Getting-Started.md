# Getting started

This page explains how to install FlowMotion in your Obsidian vault and confirm that it works.

## What you need

- **Obsidian**, version 1.4.0 or later. Download it from [obsidian.md](https://obsidian.md).
- **Node.js**, LTS version. Download it from [nodejs.org](https://nodejs.org). You need it only to build and install FlowMotion.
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

## Add the draw.io editor (optional)

Skip this step if you do not need draw.io drawings. Without it, FlowMotion still works for text, YAML, and storyboard diagrams.

To use draw.io drawings, add the draw.io editor before you build FlowMotion:

1. Make sure **Git** is installed. Type `git --version` in the terminal to check.
2. In the FlowMotion folder, type `npm run fetch-drawio` and press Enter. This needs an internet connection the first time only.
3. Then type `npm run build` and press Enter, and install FlowMotion again, as described above.

If you see **The draw.io editor is not installed** in a note, this step was not done. See [draw.io drawings](Drawio-Drawings).

> **Note:** draw.io drawings need the desktop version of Obsidian.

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
