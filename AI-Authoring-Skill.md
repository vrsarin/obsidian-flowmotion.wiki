# FlowMotion AI authoring skill

Use this skill to turn a process description into a FlowMotion diagram or update an existing `.flow` file. The skill tells your AI assistant which schema to use and what to verify. It is not an Obsidian add-on.

## Copy the skill and schemas

1. Create a folder named `flowmotion-authoring` in the skill location your assistant supports. For a VS Code workspace, use `.github/skills/flowmotion-authoring/`.
2. Save the [skill text below](#skill-text) as `SKILL.md` in that folder. Copy the text inside the code block, including both `---` lines, but not the outer backticks.
3. Create a `references` folder next to `SKILL.md`.
4. Save the two raw JSON files below in `references`. These links target FlowMotion **1.0.5**. For a different plugin build, get both schemas from that build's tag or commit instead.

| Required file | Use it for |
| --- | --- |
| [`diagram.schema.json`](https://raw.githubusercontent.com/vrsarin/obsidian-flowmotion/refs/tags/1.0.5/schema/diagram.schema.json) | Event diagrams with nodes, flows, and dependencies |
| [`storyboard.schema.json`](https://raw.githubusercontent.com/vrsarin/obsidian-flowmotion/refs/tags/1.0.5/schema/storyboard.schema.json) | Storyboards with scenes, beats, and captions |

```text
flowmotion-authoring/
  SKILL.md
  references/
    diagram.schema.json
    storyboard.schema.json
```

For examples and playback rules, give your assistant the [Authoring reference](Authoring-Reference) and [Authoring cookbook](Authoring-Cookbook). The wiki may describe newer features. Check examples against the schemas and runtime for your version before using them.

## Try it

Ask your assistant:

> Use the FlowMotion authoring skill for version 1.0.5. Create a two-scene storyboard called Project Kickoff. Show a decision going from the project lead to the sponsor, then show the sponsor's approval going back to the lead. Add a caption for each beat and tell me what you validated.

If your assistant does not load skills, paste the skill text into the conversation and attach both schema files. In either case, check which files the assistant read before relying on its output.

Save the generated definition as a `.flow` file and open it in FlowMotion. Check that the diagram renders and that playback matches the request. If you have a matching source checkout, use the [cookbook validation procedure](Authoring-Cookbook#validate-a-generated-file) to check the definition before previewing it.

## Skill text

```markdown
---
name: flowmotion-authoring
description: Create, edit, or review FlowMotion diagrams and storyboards in .flow files or Obsidian flowmotion blocks. Use the supplied FlowMotion schemas and report which validation checks ran.
---

# FlowMotion authoring

1. Identify the target FlowMotion version. Ask for clarification if the build and supplied schemas might not match. Do not mix schemas from different versions.
2. Choose a format. Read `references/storyboard.schema.json` for narrated scenes and beats. Read `references/diagram.schema.json` for nodes, flows, and dependency-driven execution. If the matching schema is missing, ask for it before drafting a YAML or JSON definition.
3. Use the schema to check required fields, allowed values, and nesting. Use the matching authoring reference to check behavior the schema cannot express. For Mermaid or PlantUML, consult FlowMotion's supported text syntax instead; the two JSON schemas do not describe that syntax. State any unsupported requests and offer a supported alternative.
4. Write a complete definition. Use stable IDs and reference those IDs rather than display labels. When editing, preserve existing IDs, references, and unrelated behavior. Do not mix grammars or invent keys.
5. Match the output to the destination. For a standalone `.flow` file, omit Markdown fences. For an inline Obsidian diagram, use a `flowmotion` fence. For a file embed, keep `src` and documented display options in the block and the diagram definition in the referenced file.
6. Validate the standalone definition. For YAML or JSON, check it against the matching JSON Schema if a validator is available. If a matching FlowMotion checkout is available, run `lintSource` and `buildModel` as described in the Authoring cookbook. Resolve errors and report any remaining warnings. For an embed, validate the referenced diagram separately.
7. Report the format, target version, assumptions, and checks actually performed. Reading a schema is not running a validator. Schema validation does not verify references or playback on its own. If you could not preview the result, ask the user to check the diagram and playback in Obsidian.
```
