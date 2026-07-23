# Development

## Project layout

| Path | What it is |
|---|---|
| `src/extension.ts` | Activation: loads standards, registers the semantic-tokens provider and the Preview Flowchart command |
| `standards/*.json` | **Bundled standards.** Built-in `aps145`/`default`/`generic` in the user-authorable standard format |
| `src/standard/StandardRegistry.ts` | Loads + resolves standards (bundled → global → workspace), `extends`, overlay |
| `src/standard/parsers.ts` | Shipped flowchart parsers, selectable by a standard's `flowchart.parser` name |
| `src/standard/Standard.ts` | The `Standard` type and flowchart-rule vocabulary |
| `src/DocumentSemanticTokensProvider.ts` | Semantic keyword highlighting |
| `src/tokenize.ts` | Pure tokenisation logic (`cleanText`, `buildCommentStates`, `extractTokens`) — no VS Code APIs |
| `src/Config.ts`, `src/FileDirectiveParser.ts` | `.pseudoconfig` loading and `@<name>` directive parsing |
| `src/parse/Aps145Parser.ts`, `src/parse/DefaultParser.ts` | Text → `ParsedDocument` (plain functions, no VS Code APIs) |
| `src/parse/ParsedTypes.ts` | Shared parse-model types the renderers consume |
| `src/parse/Structures.ts` | Data-structure collection, attribute parsing, dependency ordering |
| `src/render/MermaidGenerator.ts` | `ParsedDocument` → Mermaid source (flowcharts + data-structure rectangles) |
| `src/render/PseudocodeGenerator.ts` | `ParsedDocument` → canonical APS145 pseudocode text |
| `src/render/FlowchartPanel.ts` | The webview panel that renders the diagrams |
| `syntaxes/pseudocode.tmLanguage.json` | The single TextMate grammar (highlighting without semantic tokens) |
| `test/` | Unit tests (Node's built-in runner — no extra dependencies) |

See [Architecture](Architecture) for how these pieces fit together and where to make a given kind of change.

## Build & test

```bash
npm install     # once
npm run compile # type-check + build to out/
npm test        # run the unit tests
npm run watch   # rebuild on change
```

Press <kbd>F5</kbd> to launch an Extension Development Host with the extension loaded.

## Known limitations

- Single-quoted strings are treated as plain text, both by the grammar and before *custom* keyword matching (`cleanText` only handles `"..."`). This is deliberate: treating every `'` as a string delimiter would break on apostrophes in prose-style pseudocode (e.g. `Is the user's input valid?`), which APS145 decision questions and `DISPLAY` text are full of. Use double quotes for string literals.
- `do`/`end` blocks are not auto-closed — this previously misfired inside identifiers like `doSomething`. Use the `*do` snippets (`ifdo`, `functiondo`, …) to scaffold them. Bracket matching and auto-indentation for `do`/`end` still work.
- `flowchart.rules` (data-driven flowchart parsing without binding to a shipped parser) is defined in the standard schema but not yet consumed by any parser — see [Creating a Standard](Creating-a-Standard#field-reference) and [TODO.md](https://github.com/realryanchoi/pseudocodium/blob/main/TODO.md).

## Roadmap & contributing

Planned work, priorities, and the maintainer-only release steps (Visual Studio Marketplace publishing) live in **[TODO.md](https://github.com/realryanchoi/pseudocodium/blob/main/TODO.md)** — a single prioritized list, with a "Cut" section recording what was deliberately left out.
