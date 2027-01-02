<!--
Keystone's shortcuts and built-in fonts, for your editor. An upgrade replaces
this file. Describe your own shortcuts in shortcuts.yaml, and your own fonts in
fonts/fonts-registry.yaml.
-->

<!--
@type font-family
| "biolinum"
| "dejavu-mono"
| "dejavu-sans"
| "dejavu-serif"
| "eb-garamond"
| "fourier-ornaments"
| "imfell-flowers-1"
| "imfell-flowers-2"
| "latin-modern"
| "latin-modern-math"
| "latin-modern-mono"
| "libertine"
| "noto-mono"
| "noto-symbols"
| "source-code-pro"
| "tex-gyre-adventor"
| "tex-gyre-bonum"
| "tex-gyre-cursor"
| "tex-gyre-heros"
| "tex-gyre-pagella"
| "tex-gyre-schola"
| "tex-gyre-termes"
-->

<!--
@type font-size
| "tiny"
| "scriptsize"
| "footnotesize"
| "small"
| "normalsize"
| "large"
| "Large"
| "LARGE"
| "huge"
| "Huge"
-->

<!--
@element heading
@attr part : container.part - `none` takes a `#` heading out of the part before it.
@attr lang - The text's language, such as `en-GB`.
@attr dir : "ltr" | "rtl" | "auto" - The text's direction.
-->

<!--
Aligns the text inside it.

@class align (div)
@attr style - The alignment.
| "left"
| "center"
| "right"
| "justified"
| "normal" - As the text around it.
@see https://keystone.knight-owl.dev/shortcuts/reference/#align
-->

<!--
A figure with an alignment, and room below its caption.

@class aligned-figure (div)
@attr align : align.style = center - The alignment.
@attr caption-width : figure.caption-width - `full` lets the caption be as wide as the text.
@attr identifier - An id for cross-references; `#id` sets it too.
@attr space-after : vspace.size = none - The space below the figure.
@attr width : figure.width - The image's width: a length, or a whole percentage to 100.
@see https://keystone.knight-owl.dev/shortcuts/reference/#aligned-figure
-->

<!--
Numbers the chapters after it as appendices, or the sections of an article, in a
PDF. Write it as an empty div, or on the first appendix's heading.

@class appendix (div, heading)
@attr numbering = upper-alpha - How appendices are numbered.
| "upper-alpha" - A, B, or the letters of the book's language.
| "lower-alpha" - a, b, likewise.
| "upper-roman" - I, II.
| "lower-roman" - i, ii.
| "arabic" - 1, 2.
@see https://keystone.knight-owl.dev/shortcuts/reference/#appendix
-->

<!--
A callout with a colored border and a tinted background.

@class aside (div)
@attr border : "none" - `none` removes the border.
@attr color - The accent color, as `#rrggbb`, in place of the type's own.
@attr title - A line of Markdown. Left out, it is the type's name in the book's language;
  empty, there is no title.
@attr type = note - The kind of callout, which sets its color and title.
| "tip"
| "warning"
| "note"
| "example"
@see https://keystone.knight-owl.dev/shortcuts/reference/#aside
-->

<!--
Groups what it holds and prints nothing of its own.

@class container (div, span, heading)
@attr part : "none" - `none` takes a `#` heading out of the part before it.
@see https://keystone.knight-owl.dev/shortcuts/reference/#container
-->

<!--
Sets a bullet list as dialogue, each line opening with a dash.

@class dialog (div)
@attr style : "default" | "hanging" - `hanging` indents wrapped lines under the speech.
@see https://keystone.knight-owl.dev/shortcuts/reference/#dialog
-->

<!--
Keeps its content in a DOCX only.

@class docx-only : ifdef
@attr symbol (fixed) = docx
@see https://keystone.knight-owl.dev/shortcuts/reference/#docx-only-epub-only-latex-only-odt-only
-->

<!--
Enlarges the first letter of a chapter or a section. A div finds the letter itself;
a span, as in `[T]{.dropcap}`, says which.

@class dropcap (div, span)
@attr font-family : font.family - A font for the letter alone.
@attr lines : integer(1..10) = 3 - How many lines tall the letter is.
@see https://keystone.knight-owl.dev/shortcuts/reference/#dropcap
-->

<!--
A quotation that opens a chapter: narrow and italic, with an optional source.

@class epigraph (div)
@attr font-family : font.family - The font.
@attr font-size : font.size - The size.
@attr font-style : font.style = italic - The weight and slant; `normal` is upright.
@attr source - Who said it, a line of Markdown. It follows a dash.
@see https://keystone.knight-owl.dev/shortcuts/reference/#epigraph
-->

<!--
Keeps its content in an EPUB only.

@class epub-only : ifdef
@attr symbol (fixed) = epub
@see https://keystone.knight-owl.dev/shortcuts/reference/#docx-only-epub-only-latex-only-odt-only
-->

<!--
An image with a width, and its alt text as the caption.

@class figure (div)
@attr caption-width : "full" - `full` lets the caption be as wide as the text.
@attr width - A length, as `5cm`, or a whole percentage to 100, as `50%`.
@see https://keystone.knight-owl.dev/shortcuts/reference/#figure
-->

<!--
Prints the credit each of the book's fonts asks for, or nothing where none does.

@class font-credits (div, empty)
@see https://keystone.knight-owl.dev/shortcuts/reference/#font-credits
-->

<!--
Sets a font, a size or a style, in any combination.

@class font (div, span)
@attr family : font-family - The font.
@attr size : font-size - The size.
@attr style - The weight and slant.
| "italic"
| "bold"
| "bold-italic"
| "normal" - Upright, in the regular weight.
@see https://keystone.knight-owl.dev/shortcuts/reference/#font
-->

<!--
Keeps its content only when one of the symbols is defined. A build configuration in
`project.conf` defines symbols, and every build defines its format's.

@class ifdef (div, span)
@attr symbol (required) - A symbol, or several with spaces between.
@see https://keystone.knight-owl.dev/shortcuts/reference/#ifdef-ifndef
-->

<!--
Keeps its content only when none of the symbols is defined. The opposite of `ifdef`.

@class ifndef (div, span)
@attr symbol (required) - A symbol, or several with spaces between.
@see https://keystone.knight-owl.dev/shortcuts/reference/#ifdef-ifndef
-->

<!--
Keeps its content in a PDF only.

@class latex-only : ifdef
@attr symbol (fixed) = latex
@see https://keystone.knight-owl.dev/shortcuts/reference/#docx-only-epub-only-latex-only-odt-only
-->

<!--
Highlights text.

@class mark (div, span, heading)
@see https://keystone.knight-owl.dev/shortcuts/reference/#mark
-->

<!--
Sets its content in columns.

@class multicol (div)
@attr cols : integer(2..4) = 2 - How many columns.
@see https://keystone.knight-owl.dev/shortcuts/reference/#multicol
-->

<!--
Sets its paragraphs without a first-line indent.

@class no-indent (div)
@see https://keystone.knight-owl.dev/shortcuts/reference/#no-indent
-->

<!--
Keeps its content in an ODT only.

@class odt-only : ifdef
@attr symbol (fixed) = odt
@see https://keystone.knight-owl.dev/shortcuts/reference/#docx-only-epub-only-latex-only-odt-only
-->

<!--
The source of a quotation, for a shortcut's template. It prints nothing when its text
is left out.

@class optional-source (div, empty)
@attr text - Who said it, a line of Markdown. It follows a dash.
@see https://keystone.knight-owl.dev/shortcuts/reference/#optional-source
-->

<!--
Starts a new page.

@class pagebreak (div, empty)
@see https://keystone.knight-owl.dev/shortcuts/reference/#pagebreak
-->

<!--
Starts a part of the book at a `#` heading, with the chapters after it.

@class part (heading)
@see https://keystone.knight-owl.dev/shortcuts/reference/#part
-->

<!--
A quotation pulled out of the text: centered, large and italic, with optional rules and
an optional source.

@class pullquote (div)
@attr align : align.style = center - The alignment.
@attr font-family : font.family - The font.
@attr font-size : font.size = large - The size.
@attr font-style : font.style = italic - The weight and slant; `normal` is upright.
@attr source - Who said it, a line of Markdown. It follows a dash.
@attr style : rule.style = plain - `ruled` draws a line above and below.
@see https://keystone.knight-owl.dev/shortcuts/reference/#pullquote
-->

<!--
Sets its content in a narrower block, indented on both sides.

@class quote (div)
@see https://keystone.knight-owl.dev/shortcuts/reference/#quote
-->

<!--
A horizontal line that a shortcut's template can turn on.

@class rule (div, empty)
@attr style : "plain" | "ruled" - `ruled` draws the line; `plain`, or nothing, doesn't.
@see https://keystone.knight-owl.dev/shortcuts/reference/#rule
-->

<!--
A break between scenes. Empty, it prints `* * *`; with content, it prints that.

@class scene-break (div)
@see https://keystone.knight-owl.dev/shortcuts/reference/#scene-break
-->

<!--
Gives a running-head mark a value from this point on. A span or a div sets its text and
prints nothing; a heading sets its own text and prints as usual.

@class set (div, span, heading)
@attr mark (required) - A mark declared under `marks:` in `pandoc.yaml`.
@see https://keystone.knight-owl.dev/shortcuts/reference/#set
-->

<!--
Picks the value of a mark that a running head shows, on a page that sets more than one.
It goes in header or footer text, around the marks.

@class show (span)
@attr value (required) - The value to show.
| "first" - The first set on the page.
| "last" - The last set on the page.
| "top" - The one in effect as the page begins.
@see https://keystone.knight-owl.dev/shortcuts/reference/#show
-->

<!--
Where the author's content goes, in a shortcut's template.

@class slot (div, span)
@see https://keystone.knight-owl.dev/shortcuts/reference/#slot
-->

<!--
Sets text in small caps.

@class smallcaps (div, span, heading)
@see https://keystone.knight-owl.dev/shortcuts/reference/#smallcaps
-->

<!--
The source of a quotation, aligned right.

@class source (div, empty)
@attr text (required) - Who said it, a line of Markdown. It follows a dash.
@see https://keystone.knight-owl.dev/shortcuts/reference/#source
-->

<!--
Prints symbols the book's font lacks, as in `[≫]{.sym}`.

@class sym (div, span)
@attr family : font.family = latin-modern-math - The font.
@attr size : font.size - The size.
@see https://keystone.knight-owl.dev/shortcuts/reference/#sym
-->

<!--
The short name for `underline`.

@class ul : underline
@see https://keystone.knight-owl.dev/shortcuts/reference/#underline
-->

<!--
Underlines text.

@class underline (div, span, heading)
@see https://keystone.knight-owl.dev/shortcuts/reference/#underline
-->

<!--
Sets text in capitals. Code, math, notes and web addresses stay as typed.

@class uppercase (div, span, heading)
@see https://keystone.knight-owl.dev/shortcuts/reference/#uppercase
-->

<!--
Adds vertical space.

@class vspace (div, empty)
@attr size (required) - How much space.
| "none"
| "tiny"
| "small"
| "medium"
| "large"
| "huge"
| text - A length, as `1.5em`.
@see https://keystone.knight-owl.dev/shortcuts/reference/#vspace
-->
