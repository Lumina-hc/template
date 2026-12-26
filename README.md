# template

A tiny brace-template renderer for [LuminaLang](https://github.com/Lumina-hc/LuminaLang).
Templates are plain strings; values come from a `map`.

## Install

```bash
pho add template
```

## Usage

```lum
use io::println
use template::render, placeholders, missing

fn main() i32 {
    let vars: map = map_new()
    vars["name"] = "Lumina"
    vars["ver"] = "1.4.0"
    println(render("hello {name} v{ver}", vars))
    println(render("{{name}} stays literal, {name} does not", vars))
    let keys: []string = placeholders("a {x} b {y} {x}")
    println(keys[0])
    println(keys[1])
    back 0
}
```

```
hello Lumina v1.4.0
{name} stays literal, Lumina does not
x
y
```

## Syntax

- `{key}` is replaced with `vars[key]`. Keys may contain letters, digits, `_`,
  `-` and `.`.
- `{{` renders a literal `{`, and `}}` renders a literal `}`. So `{{{name}}}`
  renders `{Lumina}` for `name = "Lumina"`.
- A `{` that does not start a valid placeholder (no key, a space in the key, an
  unclosed brace) is copied through unchanged.

## API

| Function | Result |
| -------- | ------ |
| `render(text, vars) string` | replaces known placeholders; unknown ones stay as `{key}` |
| `render_empty(text, vars) string` | like `render`, but unknown placeholders become `""` |
| `placeholders(text) string[]` | unique placeholder keys in first-appearance order |
| `missing(text, vars) string[]` | placeholder keys not present in `vars` |

## License

Apache-2.0
