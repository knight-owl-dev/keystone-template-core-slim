# Custom Fonts

Bring your own fonts to Keystone by placing `.otf` or `.ttf` files in this directory and registering them in
`fonts-registry.yaml`. Registered fonts work everywhere built-in fonts do — as the document font, in `.font` div/span
overrides, and in shortcuts.

📚 For the full typography guide — built-in families, the `.font` shortcut, sizes, and drop caps — see the manual at
<https://keystone.knight-owl.dev/writing/typography/>.

## Quick Start

1. **Place font files** — copy `.otf` or `.ttf` files into this `fonts/` directory
2. **Register** — add an entry to `fonts-registry.yaml` (see examples below)
3. **Use** — reference the font key in `pandoc.yaml` or `.font` divs

## Registry Format

Each entry maps a key (your chosen name) to font metadata:

```yaml
# @class font
# @attr family : "my-serif" | font-family

my-serif:
  main:
    file: MySerif-Regular.otf
    bold: MySerif-Bold.otf
    italic: MySerif-Italic.otf
    bold_italic: MySerif-BoldItalic.otf
    license:
      - LICENSE.txt
      - GPL.txt
  css: '"My Serif", "Georgia", serif'
```

**Required:** `main.file` and `css` — an entry without either is skipped. `main.license` is expected. The rest — `bold`,
`italic`, `bold_italic`, `small_caps`, `credit`, `sans`, `main.path` — are optional.

### The `license` field

The terms your font travels under, as filenames in this directory:

```yaml
main:
  license:
    - LICENSE.txt
    - GPL.txt
```

Always a list, even for a single file. A dual-licensed font names both texts, and several fonts may name the same file.
Leaving the field out warns; `license: []` says there is nothing to pass on. Why the texts have to travel, and which
formats carry them, is at <https://keystone.knight-owl.dev/errors/missing-font-license/>.

### The `small_caps` field

Only for a font that keeps its small caps in files of their own. Name one for each style that has it:

```yaml
main:
  small_caps:
    regular: MySerifSC-Regular.otf
    italic: MySerifSC-Italic.otf
```

It takes `regular`, `bold`, `italic` and `bold_italic`. PDF only: an e-reader makes small caps itself.

### The `credit` field

Only for a font whose license asks a book to print a credit. Give its wording, a line of Markdown marked with its
language:

```yaml
main:
  credit: "[Set in My Serif by Jane Doe.]{lang=en}"
```

A `font-credits` block in the book's text prints it, and a PDF or EPUB that names the font without one warns. See
<https://keystone.knight-owl.dev/writing/typography/#a-credit-for-the-font>.

### The `css` field

The `css` value is a CSS `font-family` stack. The first quoted name becomes the `@font-face` family name in EPUB;
subsequent values are fallbacks for e-readers that can't load embedded fonts.

```yaml
# Serif with fallbacks
css: '"My Serif", "Georgia", serif'

# Sans-serif with fallbacks
css: '"My Sans", "Helvetica Neue", sans-serif'

# Monospace with fallbacks
css: '"My Mono", "Courier New", monospace'
```

### The annotation

The two comment lines above the first font add your fonts' names to the ones your editor offers. Write them once, below
an empty line, and list every font you register:

```yaml
# @class font
# @attr family : "my-serif" | "my-sans" | font-family
```

A build ignores them. See <https://keystone.knight-owl.dev/writing/typography/#custom-fonts>.

## Common Scenarios

### Serif with all variants

```yaml
my-serif:
  main:
    file: MySerif-Regular.otf
    bold: MySerif-Bold.otf
    italic: MySerif-Italic.otf
    bold_italic: MySerif-BoldItalic.otf
    license:
      - OFL.txt
  css: '"My Serif", "Georgia", serif'
```

### Single-weight display font

```yaml
my-display:
  main:
    file: MyDisplay-Regular.otf
    license:
      - LICENSE.txt
  css: '"My Display", "Georgia", serif'
```

### Serif + sans pair with companion

```yaml
my-serif:
  main:
    file: MySerif-Regular.otf
    bold: MySerif-Bold.otf
    italic: MySerif-Italic.otf
    bold_italic: MySerif-BoldItalic.otf
    license:
      - OFL.txt
  css: '"My Serif", "Georgia", serif'
  sans: my-sans

my-sans:
  main:
    file: MySans-Regular.otf
    bold: MySans-Bold.otf
    license:
      - OFL.txt
  css: '"My Sans", "Helvetica Neue", sans-serif'
```

When `my-serif` is set as the document font, Keystone also sets the sans-serif font to `my-sans` automatically.

## Referencing User Fonts

### Document font

Set `fontfamily` in `pandoc.yaml` to the registry key:

```yaml
fontfamily: my-serif
```

### Inline overrides

Use `.font` divs and spans with `family=`:

```markdown
::: {.font family="my-serif"}
This paragraph renders in My Serif.
:::

A word in [My Serif]{.font family="my-serif"} inline.
```

Or define a shortcut in `shortcuts.yaml`:

```yaml
# @class my-serif-text : font - Text in My Serif.
# @attr family = my-serif
my-serif-text:
  class: font
  interface:
    family:
      bind: class.family
      default: my-serif
    size:
      bind: class.size
    style:
      bind: class.style
```

The `family` default pins the typeface. `size` and `style` have no defaults — absent unless the author provides them
inline (`::: {.my-serif-text size="small" style="italic"}`).

## Validation

Keystone validates font entries at build time:

- **Missing files** — if a declared font file doesn't exist in `fonts/`, the entry is skipped with a warning. Check the
  build output for `WARN: user font` messages.
- **Key collisions** — if a user font key matches a built-in font name, the built-in wins and a warning is emitted.
  Choose a different key.
- **Missing required fields** — entries without `main.file` or `css` are skipped with a warning.
- **Undeclared terms** — a font that declares no license, or declares one Keystone cannot use, warns. See
  <https://keystone.knight-owl.dev/errors/missing-font-license/>.

## File Requirements

- Font files must be OpenType or TrueType (`.otf`/`.ttf`)
- Font and license files may take any name, and may sit in a folder here: list one with its folder
  (`faces/MySerif-Italic.otf`)
