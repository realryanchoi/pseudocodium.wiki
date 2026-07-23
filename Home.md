# Pseudocodium

Pseudocodium is a VS Code / VSCodium extension for writing and visualizing pseudocode: semantic highlighting, snippets, and a live, offline Mermaid flowchart preview generated straight from your `.pseudo` file.

This wiki is the deep-dive reference. For the pitch — what pseudocode and flowcharts are, why this extension exists, and a quick tour of the core features — see the **[README](https://github.com/realryanchoi/pseudocodium#readme)**.

## Pages

- **[Getting Started](Getting-Started)** — install the extension, write your first file, run the flowchart preview
- **[Language Reference](Language-Reference)** — the default dialect's keywords and constructs, and every snippet trigger
- **[Flowchart Generation](Flowchart-Generation)** — how the preview turns pseudocode into diagrams: node shapes, data-structure sections, APS145 conventions
- **[Pseudocode Standards](Pseudocode-Standards)** — using the built-in standards (`@aps145`, `@default`, `@generic`), how they resolve, custom keywords, recolouring
- **[Creating a Standard](Creating-a-Standard)** — write your own dialect as a JSON file: full schema, worked examples, `extends`
- **[Architecture](Architecture)** — how a `.pseudo` file becomes highlighting and a diagram, and where to hook in to extend the extension itself
- **[Development](Development)** — building from source, running tests, project layout, known limitations

## Elsewhere

- [CHANGELOG.md](https://github.com/realryanchoi/pseudocodium/blob/main/CHANGELOG.md) — release history
- [Issues](https://github.com/realryanchoi/pseudocodium/issues) and the [Projects board](https://github.com/realryanchoi/pseudocodium/projects) — what's planned
- [Open VSX listing](https://open-vsx.org/extension/realryanchoi/pseudocodium)
