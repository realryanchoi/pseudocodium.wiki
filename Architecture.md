# Architecture

The codebase is small on purpose. Everything flows one way: text → `ParsedDocument` → Mermaid source → webview.

```mermaid
flowchart TD
    F["<b>.pseudo file</b>"] --> D["FileDirectiveParser.ts<br/>reads @standard directive"]
    D --> R["<b>standard/StandardRegistry.ts</b><br/>loads standards/*.json<br/>(default when no directive)"]
    R -->|keywords| S["DocumentSemanticTokensProvider.ts"]
    R -->|parse| P["parse/Aps145Parser.ts<br/>parse/DefaultParser.ts"]
    P --> PD["ParsedDocument<br/>(parse/ParsedTypes.ts)"]
    PD --> M["<b>render/MermaidGenerator.ts</b>"]
    M --> C["Data Structures<br/>(one rectangle each)"]
    M --> FC["flowchart TD<br/>(one per function)"]
    C --> W["render/FlowchartPanel.ts<br/>webview"]
    FC --> W
    S --> H["semantic highlighting"]
    F --> G["syntaxes/pseudocode.tmLanguage.json"] --> H2["grammar highlighting"]
```

Parsers and generators are plain functions with **no VS Code dependencies**, so nearly everything can be developed and unit-tested without ever launching an Extension Development Host.

## Where to change what

| I want to… | Edit |
|---|---|
| Add a keyword to an existing standard, or write a new one | See [Creating a Standard](Creating-a-Standard) — no code, just JSON |
| Change grammar highlighting (scopes, patterns) | `syntaxes/pseudocode.tmLanguage.json` |
| Change which lines become which node type | `classifyContent()` in `parse/Aps145Parser.ts`, `classifyLine()` in `parse/DefaultParser.ts` |
| Change flowchart **node shapes** | `nodeMarkup()` in `src/render/MermaidGenerator.ts` |
| Change flowchart **edges**, branches, implicit `else` | `emitBlock()` / `emitDecisionEdges()` in `render/MermaidGenerator.ts` |
| Change the **terminal End oval** / `RETURN` routing | `generateFunctionChart()` in `render/MermaidGenerator.ts` |
| Change how `REPEAT` targets resolve | `makeTargetResolver()` in `render/MermaidGenerator.ts` |
| Change the **data-structure rectangles** | `generateStructuresChart()` / `structNode()` in `render/MermaidGenerator.ts` |
| Change how structures are found, parsed, or ordered | `src/parse/Structures.ts` |
| Add a shipped flowchart parser a standard can bind to by name | `src/standard/parsers.ts` |
| Change panel CSS, Mermaid theme, or CSP | `src/render/FlowchartPanel.ts` |
| Add or edit snippets | `snippets.json` |
| Change bracket matching, auto-closing, comments | `language-configuration.json` |
| Register a language, file extension, or command | `package.json` → `contributes` |

## Highlighting layers

Highlighting comes from **two independent layers**. Know which one you are changing:

1. **TextMate grammar** (`syntaxes/pseudocode.tmLanguage.json`) — always active, no settings required, but **cannot be made directive-aware** (VS Code loads grammars statically by scope name). It is therefore deliberately **standard-neutral**: it colours only universal tokens — comments, strings, numbers, and the `@directive` line. It is *not* the place to add per-standard vocabulary; doing so would bleed onto every `.pseudo` file regardless of directive.
2. **Semantic tokens** (`src/DocumentSemanticTokensProvider.ts`) — requires `editor.semanticHighlighting.enabled`. Reads the `@<name>` directive and colours that standard's words, resolved from the **standard files** by `src/standard/StandardRegistry.ts` (plus the `.pseudoconfig` overlay). This is where all per-standard highlighting lives, and the only layer that is directive-scoped. Add a new *word* by editing a `standards/*.json` bucket (see [Creating a Standard](Creating-a-Standard)).

A standard groups its words into the token types listed in `src/tokenTypes.ts` (`keyword`, `type`, `function`, `constant`, `operator`, `decision`). Each maps to a TextMate scope via the `semanticTokenScopes` contribution in `package.json`; adding a new token type means extending both.

The grammar highlights any `@name` directive, and standards are pure data, so a new standard needs no grammar or code edit.

## Flowchart generation rules

`render/MermaidGenerator.ts` turns a `ParsedDocument` into Mermaid source. The unit of work is a `ParsedStep`, whose `type` is one of `declare`, `assign`, `display`, `call`, `return`, `repeat`, `end`, `decision`, `statement` (see `parse/ParsedTypes.ts`).

- **Shapes** live in `nodeMarkup()`. Every step type not explicitly cased there falls through to a plain rectangle, so adding a shape means adding a `case`.
- **Edges** live in `emitBlock()`, which walks a linear run of steps, and `emitDecisionEdges()`, which handles branches and recurses back into `emitBlock()` for nested decisions. Both share an `EmitContext` (the accumulating defs/edges plus the function's single terminal End). `repeat` and `end` emit no fall-through edge; `return` routes to the terminal End instead of the next sibling.
- **Terminal End** — `generateFunctionChart()` gives every function one End oval and emits it only when a path reaches it (`termUsed`), so a function already ending in an explicit `End` step never gets a duplicate.
- **Implicit `else`** — when a decision has exactly one branch, or when every branch terminates (`repeat`/`return`/`end`), an extra edge is drawn to the fall-through node. `inferElseLabel()` picks its label from the branch's leading word (`YES` ↔ `NO`, otherwise `otherwise`).

`escLabel()` guards the Mermaid grammar for node labels: it rewrites APS145 `<varName>` interpolation to `[varName]` so Mermaid's HTML parser doesn't read it as a tag, escapes quotes and stray angle brackets to Mermaid entities, and leaves real comparison operators (`secret < minVal`) readable.

Structure IDs are prefixed (`struct_RecipeInfo`) and the real name is carried by the node's display label, because a structure can legitimately be named after a Mermaid keyword — `class` is a valid struct name in APS145 coursework.

## Adding a shipped flowchart parser

A standard binds to a flowchart parser by name via `flowchart.parser`; the parsers themselves are registered in `src/standard/parsers.ts` (`aps145`, `default`). Most keyword-based dialects should bind `default`, which handles `function`/`if`/`else`/`while`/`for` with `do...end`, braces, or indentation — you rarely need a new one. `parse/Aps145Parser.ts` (numbered steps, lettered branches) is the worked example for a genuinely different structure; add a new shipped parser only when a standard's grammar can't be expressed by the existing ones (or by `flowchart.rules` once that lands — see the [Issues](https://github.com/realryanchoi/pseudocodium/issues) tracker).
