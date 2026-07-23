# Creating a Standard

A standard file is JSON. The filename is just a fallback — the directive it answers to is the `"name"` field inside it. Save it as either:

- `~/.pseudocodium/standards/<name>.json` — available in every workspace, or
- `<workspace>/.pseudocodium/standards/<name>.json` — this project only.

Here's a minimal standard for a course that writes `BEGIN`/`FINISH`, `SHOW`, and `ASK`:

```jsonc
// ~/.pseudocodium/standards/mystandard.json  →  @mystandard
{
    "name": "mystandard",
    "description": "My course's pseudocode conventions",
    "highlight": {
        "keyword": ["BEGIN", "FINISH", "SHOW", "ASK"]
    },
    "flowchart": { "parser": "default" }
}
```

Then:

```
@mystandard

BEGIN
    ASK name
    SHOW "Hello, " + name
FINISH
```

Run **Pseudocodium: Reload Standards**, and `BEGIN`/`FINISH`/`SHOW`/`ASK` highlight as keywords on any file starting with `@mystandard`.

See [Pseudocode Standards](Pseudocode-Standards) for the resolution order (bundled → global → workspace) and the built-in standards this can sit alongside or override.

## Field reference

| Field | Type | Meaning |
|---|---|---|
| `name` | string | The directive it answers to (`"mystandard"` → `@mystandard`). Matched case-insensitively. Falls back to the filename stem if omitted. |
| `description` | string | One-line human-readable description (shown nowhere yet but good documentation). |
| `extends` | string \| null | Optional: inherit another **currently-loaded** standard's `highlight` words (unioned) and `flowchart` (used only if this standard sets none). See [Extending a standard](#extending-a-standard) below. |
| `highlight` | object | Semantic-highlight words grouped by token type. See [Token types](#token-types) below. |
| `flowchart` | object | How the standard produces flowcharts. Omit entirely for a highlighting-only standard (no Preview Flowchart output). |
| `flowchart.parser` | string | Bind to a shipped parser by name: `"aps145"` or `"default"`. This is the only way to select a flowchart parser today. |

> **`flowchart.rules`** (data-driven, regex-based flowchart rules without binding to a shipped parser) is part of the forward-looking schema, but the parser that consumes it hasn't shipped yet — a standard can carry a `rules` block, but only `flowchart.parser` actually produces a flowchart today. Track progress in [TODO.md](https://github.com/realryanchoi/pseudocodium/blob/main/TODO.md).

Malformed or unreadable standard files are skipped silently (loading never throws) — if your new standard doesn't seem to apply, check the JSON is valid and that `flowchart.parser` (if present) is spelled `"aps145"` or `"default"`.

## Token types

Group `highlight` words by these semantic token types; each is independently recolourable (see [Pseudocode Standards](Pseudocode-Standards#customising-keyword-colours)) and directive-scoped (an `@aps145` file's words never colour an `@default` file):

| Token type | Typical use |
|---|---|
| `keyword` | statement / control-flow keywords (`DECLARE`, `IF`, `RETURN`, …) |
| `type` | type / collection annotations (`Collection of type`, `Type`) |
| `function` | builtin or call names |
| `constant` | language constants (`NOW`, `TRUE`, `FALSE`, `NULL`, …) |
| `operator` | logical / relational operators (`AND`, `OR`, `NOT`, `in`) |
| `decision` | decision-question starters (`Is`, `Does`, `Should`, …) |

An unknown token type is ignored (with no crash) rather than highlighted, so a typo'd bucket name just silently produces no colouring for those words.

## Extending a standard

`extends` lets a new standard start from another one **that is still separately present in the registry** — it deep-merges: the child's `highlight` words are unioned onto the parent's (per token type), and the child's `flowchart` wins if it sets one, otherwise the parent's is used. For example, a course that mostly wants `@default` plus a couple of extra keywords:

```jsonc
// .pseudocodium/standards/mycourse.json  →  @mycourse
{
    "name": "mycourse",
    "description": "Default C-style, plus a couple of course-specific keywords",
    "extends": "default",
    "highlight": {
        "keyword": ["ALGORITHM", "END ALGORITHM"]
    }
}
```

`@mycourse` files now highlight everything `@default` does, plus `ALGORITHM`/`END ALGORITHM`, and render flowcharts with the `default` parser (inherited, since `mycourse` sets no `flowchart` of its own).

> **Retuning a built-in in place** (keeping the `@aps145` directive itself, say): a global/workspace file also named `aps145` doesn't layer on top of the bundled one — it fully **replaces** it in the registry before `extends` is even considered, so `"extends": "aps145"` on a file also named `aps145` has no effect (it would just resolve to itself). To retune a built-in, copy the relevant bundled file from `standards/` as your starting point and edit it directly under the same name — or extend it under a **different** name as in `mycourse` above.

## Where the parsers come from

Shipped flowchart parsers are registered by name in `src/standard/parsers.ts` (`aps145`, `default`). Most keyword-based dialects should bind `default`, which handles `function`/`if`/`else`/`while`/`for` with `do...end`, braces, or indentation — you rarely need a new one. If your dialect's structure genuinely can't be expressed by either shipped parser (or by `flowchart.rules`, once that lands), see [Architecture](Architecture#adding-a-shipped-flowchart-parser) for how to add one.
