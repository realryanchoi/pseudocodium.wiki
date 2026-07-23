# Pseudocode Standards

A **standard** is a named pseudocode dialect: the keywords it highlights and the flowchart parser it uses. It's the thing a `@directive` selects. Standards are **not compiled into the extension** — every one of them, including the three built-ins, is a JSON file on disk. Want to write your own instead of using a built-in? See [Creating a Standard](Creating-a-Standard).

Every `.pseudo` file uses the single `.pseudo` extension; a `@<name>` directive on the **first line** picks which standard applies:

```
@aps145

---
Description/Purpose:
 Example using APS145 syntax
...
```

Rules for the directive:
- Alone on the line, no leading whitespace, within the first 5 lines.
- If it appears more than once, the last one wins.
- An unknown name is silently ignored (file falls back to the neutral base — see below).
- Matched case-insensitively.

**Prerequisite for keyword colouring:** `editor.semanticHighlighting.enabled` must be `true` (VS Code's default). Structural highlighting (comments, strings, numbers, the `@directive` line itself) always works via the bundled TextMate grammar, with no setting required.

## Built-in standards

| Directive | Parser | Keywords include |
|---|---|---|
| `@aps145` | APS145 (numbered steps, lettered branches) | Statements: `DECLARE`, `INITIALIZE`, `ASSIGN`, `DISPLAY`, `CALL`, `RETURN`, `REPEAT`, `END`, `CONSTANT`. Decision starters: `Is`, `Are`, `Was`, `Were`, `Do`, `Does`, `Did`, `Has`, `Have`, `Had`, `Should`, `Shall`, `Can`, `Could`, `Will`, `Would`, `May`, `Might`, `Must`, `What`, `Which`, `Who`, `Where`, `When`, `Why`, `How`, `Keep`, `Continue`. Built-ins: `NOW`, `EMPTY`, `COLLECTION`, `TRUE`, `FALSE`, `NULL` |
| `@default` | C-style (`do…end`, braces, indentation) | `IF`, `THEN`, `ELSE`, `WHILE`, `FOR`, `FOREACH`, `FUNCTION`, `PROCEDURE`, `RETURN`, `CLASS`, `TRUE`, `FALSE`, `NULL`, `AND`, `OR`, `NOT`, `INPUT`, `OUTPUT`, and more |
| `@generic` | C-style | A minimal language-agnostic set: `IF`, `ELSE`, `END`, `WHILE`, `FOR`, `FOREACH`, `RETURN`, `FUNCTION`, `INPUT`, `OUTPUT`, `AND`, `OR`, `NOT`, `TRUE`, `FALSE`, `NULL` |

With **no directive**, a file gets only the neutral TextMate base (comments/strings/numbers) plus any legacy `.pseudoconfig` custom keywords — no opinionated per-standard colouring, by design.

They ship as ordinary standard files at `standards/aps145.json`, `standards/default.json`, `standards/generic.json` in the repo — open one as a reference while writing your own.

## How standards resolve

For a `@name` directive, Pseudocodium looks for a `<name>.json` standard across three layers, **lowest to highest priority** — a later layer's file with the same standard `name` **fully replaces** an earlier one (it is not merged in automatically; `extends`, covered in [Creating a Standard](Creating-a-Standard), is how you pull pieces back in):

1. **Bundled** — ships with the extension (`standards/*.json` in this repo).
2. **Global** — `~/.pseudocodium/standards/*.json`, applies to every workspace you open.
3. **Workspace** — `<workspace>/.pseudocodium/standards/*.json`, applies to that project only, auto-discovered.

After editing, adding, or removing a standard file, run **Pseudocodium: Reload Standards** from the Command Palette — no window reload needed.

## Custom keywords (the simple, legacy path)

For just adding a handful of extra keywords across *every* file — no directive, no flowchart, no token-type buckets — `.pseudoconfig` remains the lighter-weight option:

```json
{
    "custom": {
        "keyword": ["myKeyword", "my_other_keyword", "keyword2"]
    }
}
```

| Location | Path | Purpose |
|---|---|---|
| Global | `~/.pseudoconfig` (Unix/macOS) or `C:\Users\{username}\.pseudoconfig` (Windows) | Applies to every pseudocode file you open |
| Workspace | `.pseudoconfig` in the workspace root | Shared project-specific keywords; auto-discovered |

These are modelled internally as a single always-applied `custom` overlay standard, merged on top of whatever standard a file's directive resolves to (or the neutral base, if none). Global and workspace sources merge together, later winning on conflict. Also picked up by **Pseudocodium: Reload Standards**.

## Customising keyword colours

All highlighting is recolourable with standard editor settings — no config file needed.

**Semantic tokens** carry all per-standard vocabulary, recolourable per token type:

```json
{
    "editor.semanticTokenColorCustomizations": {
        "rules": {
            "keyword":  { "foreground": "#C586C0", "bold": true },
            "decision": { "foreground": "#569CD6" },
            "constant": { "foreground": "#4FC1FF" },
            "type":     { "foreground": "#4EC9B0" },
            "operator": { "foreground": "#D4D4D4" }
        }
    }
}
```

**Grammar (TextMate) scopes** cover only the standard-neutral base — comments, strings, numbers, and the `@directive` line — and are recoloured per scope:

```json
{
    "editor.tokenColorCustomizations": {
        "textMateRules": [
            {
                "scope": "keyword.control.pseudocode",
                "settings": { "foreground": "#FF79C6", "fontStyle": "bold" }
            }
        ]
    }
}
```

| Scope | What it colours |
|---|---|
| `comment.line.double-slash.pseudocode` | `//` line comments |
| `comment.block.pseudocode` | `/* … */` block comments |
| `string.quoted.double.pseudocode` | Double-quoted strings |
| `constant.numeric.integer.pseudocode`, `constant.numeric.float.pseudocode` | Numbers |
| `keyword.other.directive.pseudocode` | The `@<name>` directive line |

Everything else — keywords, decision starters, constants, type annotations — is coloured by the **semantic** layer above (the grammar is standard-neutral by design and cannot be made directive-aware; see [Architecture](Architecture)). Use **Developer: Inspect Editor Tokens and Scopes** to find the scope or semantic type under the cursor.
