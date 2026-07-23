# Getting Started

## Install

Install **Pseudocodium** from [Open VSX](https://open-vsx.org/extension/realryanchoi/pseudocodium) (used by VSCodium and most non-Microsoft VS Code builds) or the Visual Studio Marketplace (VS Code proper).

## Your first file

Create a file ending in `.pseudo`. Every dialect shares this one extension — a `@<name>` directive on the first line picks which one applies:

```
@default

function grade(score) do
    if score >= 90 do
        return "A"
    else
        return "B or lower"
    end
end
```

No directive → the `@default` (generic C-style) dialect. See [Pseudocode Standards](Pseudocode-Standards) for the other built-ins (`@aps145`, `@generic`) and how to write your own.

**Prerequisite for keyword colouring:** `editor.semanticHighlighting.enabled` must be `true` (this is VS Code's default — nothing to change unless you've turned it off). Comments, strings, numbers, and the `@directive` line itself always highlight regardless of this setting.

## Snippets

Type a trigger and press <kbd>Tab</kbd> — `ifdo`, `whiledo`, `functiondo`, `classdo`, and more. See [Language Reference](Language-Reference) for the full table, including the APS145-specific snippets (`apsif`, `apsdeclare`, `apsdocblock`, …).

## Preview the flowchart

With a `.pseudo` file open, run **Pseudocodium: Preview Flowchart** from the Command Palette (<kbd>Ctrl/Cmd+Shift+P</kbd>), or click the flowchart icon in the editor title bar. A side panel opens showing:

- one flowchart per function, in source order
- a data-structures section, if the file declares any (APS145-style definitions)

Keep editing — the preview **updates live** (debounced) as you type, no re-running the command. Rendering is fully offline; Mermaid.js ships with the extension. See [Flowchart Generation](Flowchart-Generation) for what each shape means and how APS145's textbook conventions map onto it.

## Next steps

- Writing pseudocode for a specific course or house style? See [Pseudocode Standards](Pseudocode-Standards).
- Your course's notation isn't one of the built-ins? See [Creating a Standard](Creating-a-Standard) — it's a JSON file, no forking required.
- Want to change how the extension itself behaves? See [Architecture](Architecture) and [Development](Development).
