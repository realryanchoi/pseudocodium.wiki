# Language Reference

This page covers the `@default` dialect's keywords and constructs, and every snippet trigger. For the `@aps145` keyword set (and `@generic`), see [Pseudocode Standards](Pseudocode-Standards).

## Syntax highlighting — `@default` keywords

Synonyms below are separated by spaces — any of them highlights.

**Keywords**

```
output print      e.g.  output "Hello World"
input
if
else
try
catch except
import
while loop
for
foreach
return
set               e.g.  set x = 1
switch
case
break
continue
do
end
```

**Operators** — `and &&` · `or ||` · `not !` · `in`

**Access modifiers** — `static` · `public` · `private`

## Constructs

```
# If / else
if x > 10 do
    print "big"
else
    print "small"
end

# Loops
while i < 10 do
    set i = i + 1
end

foreach item in items do
    print item
end

# Switch
switch (grade) do
    case "A":
        print "excellent"
        break
end

# Try / catch
try do
    set result = risky()
end catch (err) do
    print err
end

# Functions & procedures
function say(x) do
    print x
end

say("Hello World")

# Classes
class A do
    constructor() do
        print "Hi"
    end
end

class B extends A do
    constructor() do
        print "Hi"
    end
end

# Structs
struct Point do
    x
    y
end

# Template strings
set user = "John"
print "Hello, ${user}!"
```

## Snippets

Type a trigger and press <kbd>Tab</kbd>. Every snippet has an uppercase variant prefixed with `u` (`uif`, `ufor`, `ufunction`, …) that emits `IF`, `FOR`, `FUNCTION`. Snippets without the `do` suffix use brace style; `▮` marks where the cursor lands.

```
 TRIGGER          EXPANDS TO
 ───────────      ───────────────────────────────
 if          ⇥    if (condition) {
                      ▮
                  }

 ifdo        ⇥    if (condition) do
                      ▮
                  end

 ifelsedo    ⇥    if (condition) do
                      ▮
                  end else do

                  end

 whiledo     ⇥    while (condition) do
                      ▮
                  end

 functiondo  ⇥    function func(param) do
                      ▮
                  end

 classdo     ⇥    class className do
                      constructor(param) do
                          ▮
                      end
                  end

 switchdo    ⇥    switch(key) do
                      case "value":
                          ▮
                          break
                  end
```

| Snippet | Description |
|---|---|
| `if` / `ifdo` | If statement (brace / `do...end`) |
| `ifelse` / `ifelsedo` | If-else statement |
| `for` / `fordo` | For loop |
| `foreach` / `foreachdo` | Foreach loop |
| `while` / `whiledo` | While loop |
| `loop` / `loopdo` | Loop statement |
| `try` / `trydo` | Try-catch block |
| `switch` / `switchdo` | Switch statement |
| `function` / `functiondo` | Function definition |
| `procedure` / `proceduredo` | Procedure definition |
| `class` / `classdo` | Class definition |
| `classextends` / `classextendsdo` | Class with inheritance |
| `struct` / `structdo` | Struct definition |

### APS145 snippets

```
 TRIGGER          EXPANDS TO
 ───────────      ───────────────────────────────
 apsif       ⇥    Is condition?
                     A. YES (technical expression):
                        1. ▮

 apsifelse   ⇥    Is condition?
                     A. YES:
                        1. ▮
                     B. NO:
                        1.

 apsdoloop   ⇥    ... mandatory iteration, checked after the body
```

| Snippet | Description |
|---|---|
| `apsmain` | Skeleton for the `main()` entry function (doc block + DECLARE + End) |
| `apsfunc` | Full APS145 function documentation block template |
| `apsdocblock` | Textbook documentation separator with Description/Argument(s)/Return Value |
| `apsdeclare` | Bare `DECLARE:` variable block (textbook standard) |
| `apsinitialize` | `INITIALIZE: var = value` statement |
| `apsif` | Optional selection (one-sided IF) — single YES branch |
| `apsifelse` | Alternative selection — YES / NO branches |
| `apswhich` | Multiple alternative selection — `What`/`Which` with three labelled cases |
| `apsdecision` | Generic decision with any standard starter (Is/Does/Has/Should/…) |
| `apsloop` | Optional iteration (check first — zero or more loops) |
| `apsdoloop` | Mandatory iteration (check after — at least one loop) |
| `apsrepeat` | `REPEAT: from Step #N` (or nested `#N.A.M`) loop-back statement |
| `apsassign` | `ASSIGN: var = value` statement |
| `apsdisplay` | `DISPLAY:` output block |
| `apscall` | `CALL: FunctionName(args)` — return value ignored |
| `apscallreturn` | `ASSIGN: result = CALL: FunctionName(args)` — capture explicit return |
| `apscollection` | `EMPTY (Collection of type: TypeName)` declaration |
| `apsstruct` | `EMPTY (type: StructureName)` declaration |
| `apsreturn` | `RETURN expression` (explicit return) |

## Known limitations

- Single-quoted strings are treated as plain text, both by the grammar and before *custom* keyword matching (`cleanText` only handles `"..."`). This is deliberate: treating every `'` as a string delimiter would break on apostrophes in prose-style pseudocode (e.g. `Is the user's input valid?`), which APS145 decision questions and `DISPLAY` text are full of. Use double quotes for string literals.
- `do`/`end` blocks are not auto-closed — this previously misfired inside identifiers like `doSomething`. Use the `*do` snippets (`ifdo`, `functiondo`, …) to scaffold them. Bracket matching and auto-indentation for `do`/`end` still work.
