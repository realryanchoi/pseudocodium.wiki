# Flowchart Generation

Run **Pseudocodium: Preview Flowchart** from the Command Palette (or click the icon in the editor title bar) with a pseudocode file open. The extension parses the file and renders, in a side panel:

1. **One data-structures section** — one rectangle per structure — if the file declares any.
2. **One flowchart per function**, in source order.

> **Note on APS145 §1** ("one flowchart per solution"): the preview deliberately renders one flowchart *per function* instead, because a function-level view is far more useful while writing and reviewing code. Compose the per-function charts mentally (or read them top-down from `main()`) for the whole-solution picture.

Mermaid.js is bundled with the extension, so the preview works **offline**.

The preview **updates live** as you edit the file (debounced), so you can watch the flowchart change while you type — no need to re-run the command. Re-running it on a different file rebinds the preview to that file.

The flowchart is produced by whichever parser the file's resolved **standard** binds to (see [Pseudocode Standards](Pseudocode-Standards)) — `aps145` or `default` today; falls back to `default` if the standard names none or is unresolvable.

## Function flowcharts

APS145 files (numbered steps, lettered branches, `REPEAT: from Step #N`) render with textbook symbol conventions. Default/C-style files (`function ... do/end`, braces, or indentation) render `if`/`else if`/`else`, `while`, and `for`/`foreach` as decision diamonds with loop-back edges.

| Step type | Mermaid shape | Looks like |
|---|---|---|
| Start / `End` | stadium `([…])` | rounded terminator |
| `CALL` (incl. `ASSIGN: x = CALL: …`) | subroutine `[[…]]` | striped rectangle |
| decision (a `?` question) | rhombus `{…}` | diamond |
| `REPEAT` | dashed edge `-. REPEAT .->` | loop-back arrow |
| `DECLARE`, `ASSIGN`, `DISPLAY`, `RETURN`, other | rectangle `[…]` | process box |

Per APS145 §2.2, every flowchart ends on an **End** oval. If the source already ends in an explicit `End` step, that stadium is the terminator; otherwise the generator synthesizes a single terminal End that each `RETURN` and the final fall-through flow into.

## Data-structure section

Per APS145 §2.2, data-structure *definitions* are grouped into their own dedicated section, **one rectangle per structure**. Each rectangle carries the type name as a bold header above its attribute list, formatted exactly as the textbook writes a definition — `- name`, `- name (type: OtherStructure)`, `- items (Collection of type: X)`, or `- name (free-form note)`.

Definitions are declarations, not control flow, so no arrows connect them; the boxes simply stack, dependency-ordered so a referenced structure appears above the one that uses it.

Given this source:

```
---
Data Structures:
IngredientInfo
- name
- unit (grams, cups, etc.)

RecipeInfo
- ingredients (Collection of type: IngredientInfo)
- name
---
```

the generator emits:

```
flowchart TD
    struct_IngredientInfo["<b>IngredientInfo</b><br/>- name<br/>- unit (grams, cups, etc.)"]
    struct_RecipeInfo["<b>RecipeInfo</b><br/>- ingredients (Collection of type: IngredientInfo)<br/>- name"]
```

Self-referential structures (a linked-list `Node` with `next (type: Node)`) and mutually referential ones (`Employee` ↔ `Department`) are ordinary data structures: the reference lives in the box text, so a cycle is nothing special. Node IDs are prefixed (`struct_RecipeInfo`) so a structure legitimately named after a Mermaid keyword (`class` is a valid struct name in APS145 coursework) can't break the diagram grammar.

> Data structures are an APS145 documentation concept. The `default` parser returns none, so default-dialect files get function flowcharts only.

For the internals — how `ParsedDocument` becomes this Mermaid source, and where to hook in to change a shape or edge rule — see [Architecture](Architecture).
